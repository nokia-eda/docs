# Certificate management

-{{ js_script("/javascripts/viewer-static.min.js") }}-

Nokia Event-Driven Automation (EDA) integrates with [Cert-Manager](https://cert-manager.io/) to provide Kubernetes-native certificate lifecycle management, including generation, signing, rotation, and distribution.
During installation, a local PKI is bootstrapped using Cert-Manager Issuer and Certificate resources, with configurable options to adapt certificate authorities and trust distribution to the various trust domains used by Nokia EDA.

> This document assumes users are familiar with fundamental [Cert-Manager](https://cert-manager.io/docs/) concepts, including [Issuers][cm-issuer-concept-doc], [Certificates](https://cert-manager.io/docs/concepts/certificate/), [CertificateRequests](https://cert-manager.io/docs/concepts/certificaterequest/), [Bundles](https://cert-manager.io/docs/projects/trust-manager/), and the [CSI Driver](https://cert-manager.io/docs/usage/csi/). If you are new to these topics, please refer to the Cert-Manager documentation at the provided links before proceeding.

[cm-issuer-concept-doc]: https://cert-manager.io/docs/concepts/issuer/
[cm-ca-issuer-doc]: https://cert-manager.io/docs/configuration/ca/

## Issuers

Cert-Manager handles certificate signing through a resource called [`Issuer`][cm-issuer-concept-doc].

Nokia EDA uses the following Cert-Manager issuers:

- **Root issuer**: This is a [SelfSigned Issuer](https://cert-manager.io/docs/configuration/selfsigned/) used to bootstrap the remaining Nokia EDA `CA` Issuers.
- **API issuer**: A [CA Issuer][cm-ca-issuer-doc] that signs the Nokia EDA API server certificate exposed to northbound clients.
- **Node issuer**:  A [CA Issuer][cm-ca-issuer-doc] that signs certificates installed on network nodes after discovery (depending on `NodeSecurityProfile` settings).
- **Internal issuer**: A [CA Issuer][cm-ca-issuer-doc] that signs certificates used for inter-pod communication, including the in-cluster TLS served by the Nokia EDA API and Keycloak pods.
- **Webhook issuer**: A [CA Issuer][cm-ca-issuer-doc] that signs certificates for Mutating/Validating webhooks used by controller-based apps.
- **Bootstrap issuer**: A [CA Issuer][cm-ca-issuer-doc] that signs the bootstrap certificate for SR OS nodes. These certificates are downloaded during ZTP and later replaced by certificates signed by the Node issuer using gNOI CertificateManagement.
- **Integration issuer**: A [CA Issuer][cm-ca-issuer-doc] (with an associated intermediate issuer `eda-integration-intermediate-issuer`) that signs certificates for Nokia EDA's external integration components, such as the log-output Fluent Bit collector used to forward logs to external systems.

To be able to sign certificates, each issuer requires its own CA certificate and private key which are generated during Nokia EDA installation using a Cert-Manager `Certificate` custom resource. The `Certificate` for an issuer is signed by the Nokia EDA root issuer (a `selfSigned` Cert-Manager issuer).

-{{ diagram(path='diagrams/eda-tls-issuers.drawio', title='', page=0, zoom=1.1) }}-

The signed Issuer CA certificate and the corresponding private key are stored in a Kubernetes Secret which is referenced by the Issuer resource.

```yaml title="Example: EDA API CA certificate and Issuer resources"
---
apiVersion: cert-manager.io/v1
kind: Certificate
metadata:
  name: eda-api-ca
  namespace: eda-system
spec:
  commonName: eda-api-ca
  duration: 2160h
  isCA: true
  issuerRef:
    group: cert-manager.io
    kind: Issuer
    name: eda-root-ca-issuer #(1)!
  privateKey:
    algorithm: ECDSA
    rotationPolicy: Always
    size: 256
  renewBefore: 1440h
  secretName: eda-api-ca #(2)!
  secretTemplate: #(3)!
    labels:
      eda.nokia.com/ca: api
  subject:
    organizationalUnits:
    - NI
    organizations:
    - Nokia
  usages:
  - digital signature
  - cert sign
  - key encipherment
  - server auth
  - client auth
---
apiVersion: cert-manager.io/v1
kind: Issuer
metadata:
  name: eda-api-issuer
  namespace: eda-system
spec:
  ca:
    secretName: eda-api-ca #(4)!
```

1. The EDA API CA Certificate is signed by the Nokia EDA Root Issuer (`selfSigned`)
2. Kubernetes Secret name where the resulting certificate, private key and the certificate authority are stored
3. The secretTemplate allows labeling the Secret for easy trust distribution.
4. The Issuer references the generated secret.

## Trust domains

Nokia EDA is composed of multiple trust domains:

- **Northbound**: Includes Nokia EDA API and Keycloak pods.
- **Southbound**: Includes the managed nodes and the Nokia EDA pods interfacing with said nodes.
- **Internal**: Includes Nokia EDA pods involved in internal inter-pod communication as well as communication with the kubernetes API server.
- **External**: Includes Nokia EDA pods involved in communication to external services.

### Northbound

The API issuer signs the certificate served by the **Nokia EDA API pod** to northbound clients. It has a fixed name[^1], `eda-api-issuer`, is of type `CA`, and is backed by a secret called `eda-api-ca`.

-{{ diagram(path='diagrams/eda-tls-issuers.drawio', title='Northbound trust domain', page=1, zoom=1.0) }}-

> See the [Bring your own API Certificate](#bring-your-own-api-certificate) section for options for modifying this Issuer.

#### Certificate generation and distribution

Nokia EDA API certificates are generated and distributed to the API pod using [Cert-Manager CSI driver](https://cert-manager.io/docs/usage/csi-driver/) - a daemon set that facilitates the generation, signing and mounting of TLS certificate keypair to Kubernetes pods.

Using the CSI driver for certificate distribution offers several advantages:

- **Automatic renewal**: Certificates are automatically renewed before expiration without pod restarts.
- **Ephemeral storage**: Private keys exist only in the pod's memory and are never persisted to disk.
- **Dynamic configuration**: Certificate parameters are defined declaratively in the pod spec.
- **Simplified operations**: No need to manually create or manage Certificate resources.

The API pod has a Kubernetes volume of type `csi` with `csi.cert-manager.io` attributes to request a certificate from the `eda-api-issuer`:

```yaml title="Snippet from the pod spec showing Cert-Manager CSI driver volume for API certificates"
spec:
  volumes:
  - name: eda-api-issuer
    csi:
      driver: csi.cert-manager.io
      readOnly: true
      volumeAttributes:
        csi.cert-manager.io/dns-names: ${EDA_API_HOSTNAME},eda-api.${POD_NAMESPACE}.svc,eda-api.${POD_NAMESPACE}.svc.cluster.local
        csi.cert-manager.io/duration: 720h0m0s
        csi.cert-manager.io/ip-sans: ${EDA_IPV4_ADDR},${EDA_IPV6_ADDR} #(1)!
        csi.cert-manager.io/issuer-name: eda-api-issuer
        csi.cert-manager.io/key-algorithm: ECDSA
        csi.cert-manager.io/renew-before: 240h0m0s
```

1. The variables seen here are for illustration purposes. Actual values are rendered during installation.

The CSI driver volume attributes configure certificate generation with the following parameters:

| Attribute | Description |
|-----------|-------------|
| `dns-names` | DNS Subject Alternative Names (SANs) to include in the certificate. These cover all service names and their fully qualified variants. |
| `duration` | Certificate validity period (30 days in this example). Sourced from `spec.api.certDuration` of the `EngineConfig` resource. |
| `ip-sans` | IP addresses to include as SANs, allowing direct IP-based access. |
| `issuer-name` | The Cert-Manager Issuer used to sign the certificate. |
| `key-algorithm` | Cryptographic algorithm for key generation (ECDSA provides strong security with smaller keys). |
| `renew-before` | Time before expiration when Cert-Manager automatically renews the certificate (10 days in this example). Sourced from `spec.api.certRenewBefore` of the `EngineConfig` resource. |

> See [CSI driver docs](https://cert-manager.io/docs/usage/csi-driver/#supported-volume-attributes) for all supported volume attributes.

##### Tuning the API certificate duration

The lifetime of the certificate signed by `eda-api-issuer` and the time at which Cert-Manager renews it are configurable via the cluster-wide `EngineConfig` resource (`engine-config` in the Nokia EDA base namespace):

```yaml title="Snippet from EngineConfig spec"
apiVersion: core.eda.nokia.com/v1
kind: EngineConfig
metadata:
  name: engine-config
  namespace: eda-system
spec:
  api:
    certDuration: 720h     #(1)!
    certRenewBefore: 240h  #(2)!
```

1. Validity of the API server certificate. Defaults to `720h` (30 days). Invalid or non-positive values fall back to the default.
2. How long before expiry Cert-Manager renews the certificate. Defaults to `240h` (10 days). If left empty, invalid, or set to a value greater than or equal to `certDuration`, it falls back to `certDuration / 3`.

To inspect the current values:

```bash
kubectl get engineconfig engine-config -n eda-system \
  -o jsonpath='{.spec.api.certDuration}{"\t"}{.spec.api.certRenewBefore}{"\n"}'
```

Changes to these fields are picked up the next time the API pod is reconciled (for example, after `edactl platform stop && edactl platform start`); they update the `csi.cert-manager.io/duration` and `csi.cert-manager.io/renew-before` volume attributes on the API pod.

#### Bring your own API certificate

Nokia EDA API certificates can be customized to integrate with your organization's PKI infrastructure. There are two approaches: modify the API issuer to chain Nokia EDA certificates to your CA, or provide pre-generated certificates directly.

##### Option 1: Modify the API issuer

This approach integrates Nokia EDA into your organization's trust domain by modifying the default `eda-api-issuer` to chain to your enterprise CA. The CSI driver continues to handle certificate generation and automatic renewal, but certificates are now signed by your CA hierarchy.
/// tab | EDA API User CA Issuer
-{{ diagram(path='diagrams/eda-tls-issuers.drawio', title='EDA API User CA Issuer', page=3, zoom=1.0) }}-
///
/// tab | EDA API Vault Issuer
-{{ diagram(path='diagrams/eda-tls-issuers.drawio', title='EDA API Vault Issuer', page=4, zoom=1.0) }}-
///

> You can use any Cert-Manager Issuer type. Refer to the Cert-Manager documentation to choose and configure the issuer that best fits your needs.

The procedure to modify the API issuer to use your own (intermediate) CA includes the following steps:

/// html | div.steps

1. **Create a secret with your CA credentials**

    Create a Kubernetes Secret containing your intermediate CA certificate and private key:

    ```yaml
    apiVersion: v1
    kind: Secret
    metadata:
      labels:
        eda.nokia.com/ca: api      
      name: enterprise-api-ca
      namespace: eda-system
    type: kubernetes.io/tls
    data:
      tls.crt: <base64-encoded-intermediate-ca-certificate(s)> # The whole intermediate chain must be included in tls.crt.
      tls.key: <base64-encoded-intermediate-ca-private-key>
      ca.crt: <base64-encoded-root-ca-certificate>
    ```

    > Note that the rotation of the intermediate CA certificate(s) and key is the user's responsibility.

2. **Update a Cert-Manager Issuer**

    Update the `eda-api-issuer` `.spec.ca.secretName` to point to the newly created secret:

    ```yaml
    apiVersion: cert-manager.io/v1
    kind: Issuer
    metadata:
      name: eda-api-issuer
      namespace: eda-system
    spec:
      ca:
        secretName: enterprise-api-ca
    ```

    Alternatively, if your organization uses a different issuer type (such as Vault, Venafi, or an ACME server), configure the issuer accordingly:

    ```yaml
    # Example: HashiCorp Vault issuer (or the community-driven fork OpenBao)
    apiVersion: cert-manager.io/v1
    kind: Issuer
    metadata:
      name: eda-api-issuer
      namespace: eda-system
    spec:
      vault:
        server: https://vault.example.com
        path: pki_int/sign/eda-api
        auth:
          kubernetes:
            role: eda-issuer
            mountPath: /v1/auth/kubernetes
    ```

3. **Restart the platform**

    If the issuer has been modified after the initial Nokia EDA installation, restart the platform to ensure that the API pod requests a new certificate signed by your CA:

    ```bash
    edactl platform stop
    edactl platform start
    ```

///

**When to use this approach:**

- You want automatic certificate renewal managed by Cert-Manager
- Your organization has a centralized PKI and requires all certificates to chain to a corporate root CA
- You need to comply with security policies that mandate enterprise CA signing

##### Option 2: Provide your own certificates

This approach bypasses Cert-Manager entirely for the API certificates. You supply via a Kubernetes secret the pre-generated certificates that Nokia EDA serves directly. Nokia EDA will mount them to the right pods.

-{{ diagram(path='diagrams/eda-tls-issuers.drawio', title='API User Certificates', page=2, zoom=1.5) }}-

The procedure to provide your own API certificates includes the following steps:

/// html | div.steps

1. **Create a secret with certificate material**

    Create a secret called `eda-api-user-certs` in the Nokia EDA base namespace (default: `eda-system`). It must be labeled with `eda.nokia.com/ca: api`

    ```yaml
    apiVersion: v1
    kind: Secret
    metadata:
      labels:
        eda.nokia.com/ca: api
      name: eda-api-user-certs
      namespace: eda-system
    type: kubernetes.io/tls
    data:
      tls.crt: <base64-encoded-certificate>
      tls.key: <base64-encoded-private-key>
      ca.crt: <base64-encoded-ca-certificate> # <-- required
    ```

2. **Restart the platform**

    If the migration from the self-signed certificates to user-provided ones happened after the initial Nokia EDA installation, restart the platform for the changes to take effect:

    ```bash
    edactl platform stop
    edactl platform start
    ```

///

/// warning | Custom certificates considerations

1. Users are responsible for monitoring certificate expiration and rotating certificates before they expire.

2. All required SANs (DNS names and IP addresses) must be present in the certificate:

    - **DNS Names:**

        ```
        ${EDA_API_HOSTNAME}
        eda-api.${EDA_BASE_NAMESPACE}.svc
        eda-api.${EDA_BASE_NAMESPACE}.svc.cluster.local
        ```

    - **IP addresses:** Nokia EDA IPv4 and/or IPv6 addresses, if IP access is allowed.
///

**When to use this approach:**

- Your organization has strict certificate issuance processes that cannot integrate with Cert-Manager
- You need certificates issued by an external CA that doesn't have a Cert-Manager integration
- You want complete control over the certificate lifecycle

#### Distributing trust

Clients that connect to the servers that use certificates signed by the Nokia EDA API issuer must trust the Nokia EDA API CA certificate. The distribution of this CA certificate is handled using Cert-Manager's [**TrustManager Bundle**](https://cert-manager.io/docs/trust/trust-manager/#usage).

The Nokia EDA API CA certificate is needed by a handful of pods, including the API server itself, Toolbox, Cert Checker, and the CX controller.
Nokia EDA API CA is distributed using `eda-api-trust-bundle` Bundle resource:

```yaml
apiVersion: trust.cert-manager.io/v1alpha1
kind: Bundle
metadata:
  labels:
    eda.nokia.com/backup: "true"
  name: eda-api-trust-bundle
spec:
  sources:
  - secret: #(1)!
      key: ca.crt
      selector:
        matchLabels:
          eda.nokia.com/ca: api
  - configMap: #(2)!
      key: shadow-trust-bundle.pem
      selector:
        matchLabels:
          eda.nokia.com/shadow-ca: api
  target: # (3)!
    configMap:
      key: trust-bundle.pem
    namespaceSelector:
      matchLabels:
        kubernetes.io/metadata.name: eda-system
```

1. This bundle distributes `ca.crt` certificates from any secret with label `eda.nokia.com/ca: api` in `eda-system` namespace.
2. This bundle distributes `shadow-trust-bundle.pem` certificates from any secret with label `eda.nokia.com/shadow-ca: api` in `eda-system` namespace.
3. The resulting set of certificates collected from `sources` is written to a configMap called `eda-api-trust-bundle` under key `trust-bundle.pem` in `eda-system` namespace.

The TrustManager bundle collects the current API CA certificate (`ca.crt`) and previously used (up to two) CA certificates stored under the `shadow-trust-bundle.pem` key in ConfigMaps labeled with `eda.nokia.com/shadow-ca: api`. It then consolidates these certificates into a single trust bundle, which is written to a ConfigMap named `eda-api-trust-bundle` within Nokia EDA's base namespace. Any system or component that needs to trust the Nokia EDA API should import this trust bundle.

To retrieve the current trust bundle, use:

```shell
kubectl get -n eda-system cm eda-api-trust-bundle -o jsonpath='{.data.trust-bundle\.pem}'
```

<div class="embed-result">
```{.text .no-copy .no-select}
-----BEGIN CERTIFICATE-----
MIIBxDCCAWqgAwIBAgIRAKXQ1oWky+lKgqiFMxBQdNYwCgYIKoZIzj0EAwIwMjEO
MAwGA1UEChMFTm9raWExCzAJBgNVBAsTAk5JMRMwEQYDVQQDEwplZGEtYXBpLWNh
....
-----END CERTIFICATE-----
```
</div>

### Southbound

The Nokia EDA southbound interface connects Nokia EDA to managed network nodes. Nokia EDA can manage the installation and rotation of node certificates used during the onboarding process (if required) and by the gRPC servers that Nokia EDA communicates with.

-{{ diagram(path='diagrams/eda-tls-issuers.drawio', title='EDA Node Certificate lifecycle', page=5, zoom=1.0) }}-

#### NodeSecurityProfile

The `NodeSecurityProfile` Custom Resource defines how TLS certificates are managed for network nodes in Nokia EDA. It specifies critical parameters such as which certificate issuer to use, how to select the nodes the profile applies to, and the details of the certificate signing requests (CSR), including validity, key algorithm, and organization information.  
By creating and configuring different `NodeSecurityProfile` resources, you can control whether Nokia EDA automatically manages node certificates or if certificates are handled outside Nokia EDA. The profile directly impacts node onboarding security and operational model.

Nokia EDA supports multiple TLS management modes, each selected and configured through the `NodeSecurityProfile` Custom Resource:

| Mode | Description |
|------|-------------|
| **Managed TLS** | Node certificates are generated and rotated by Nokia EDA. |
| **Unmanaged TLS** | Node certificates are installed out-of-band. Users must provide a trust bundle for Nokia EDA services communicating with nodes to verify the certificates. |
| **Unmanaged TLS (without verify)** | Node certificates are installed out-of-band. Nokia EDA skips server certificate verification. |
| **Insecure** | Communication with nodes uses plaintext. Selected by omitting the `tls` field on the `NodeSecurityProfile`. Not recommended beyond preliminary tests, labs, or troubleshooting. |

The recommended mode is **Managed TLS**.

```yaml
apiVersion: core.eda.nokia.com/v1
kind: NodeSecurityProfile
metadata:
  labels:
    eda.nokia.com/bootstrap: "true"
  name: managed-tls
  namespace: eda-system
spec:
  nodeSelector:
  - eda.nokia.com/security-profile=managed
  tls:
    issuerRef: eda-node-issuer
    csrParams:
      certificateValidity: 2160h
      city: Sunnyvale
      country: US
      csrSuite: CSRSUITE_X509_KEY_TYPE_RSA_2048_SIGNATURE_ALGORITHM_SHA_2_256
      org: NI
      orgUnit: EDA
      state: California
```

This profile applies to nodes with the label `eda.nokia.com/security-profile: managed`. Depending on the platform, Nokia EDA uses either gNSI Certz (SR Linux) or gNOI CertificateManagement (SR OS) gRPC services to manage node certificates.

Nokia EDA creates a TLS profile called `EDA` on each node, either during ZTP or upon discovery. Nokia EDA leverages the node's ability to generate CSRs locally, ensuring that private keys never leave the device.

#### Bootstrapping

The process of setting up initial configuration on the network nodes to enable secure and trusted communication with Nokia EDA is called bootstrapping. This process is performed by the EDA Bootstrap Server (`eda-bsvr`) component and involves installing TLS profiles and configuring gRPC servers on the nodes to perform initial discovery and subsequent management.

##### SR Linux

SR Linux supports [gNSI Certz](https://github.com/openconfig/gnsi/tree/main/certz) for certificate management. During ZTP, the node downloads an initial configuration containing two gRPC servers:

**discovery**: Uses the SR Linux default TLS profile (managed by gNSI Certz).

```bash
--{ + running }--[ system grpc-server discovery ]--
A:user@leaf-1# info
    admin-state enable
    rate-limit 65535
    session-limit 1024
    metadata-authentication true
    default-tls-profile true # (4)!
    network-instance mgmt # (1)!
    port 50052 # (3)!
    services [ # (2)!
        gnmi
        gnoi
        gnsi
    ]
    gnmi {
        commit-save false
    }
```

1. The server is bound to the mgmt network instance.
2. gNMI and gNSI gRPC services must be enabled.
3. The discovery gRPC server port number is hardcoded.
4. Use the device default TLS Profile.

**mgmt**: References a TLS profile called `EDA`, this profile is dynamic (created and managed by gNSI Certz)

```bash
--{ + running }--[ system grpc-server mgmt ]--
A:user@leaf-1# info
    admin-state enable
    rate-limit 65535
    session-limit 1024
    metadata-authentication true
    tls-profile EDA # (4)!
    network-instance mgmt # (1)!
    port 57400 # (3)!
    services [ # (2)!
        gnmi
        gnoi
        gnsi
    ]
    gnmi {
        commit-save false
    }
```

1. The server is bound to the mgmt network instance.
2. gNMI and gNSI gRPC services must be enabled.
3. The mgmt gRPC server port is configurable in the NodeProfile resource.
4. Use the rotated `EDA` TLS Profile.

When the node boots after ZTP, Nokia EDA's bootstrap server discovers it through continuous gNMI capabilities requests on port 50052 toward TopoNodes that haven't been discovered yet. Upon receiving a response, the bootstrap server:

1. Sends a gNSI Certz `AddProfile` RPC to create the `EDA` TLS profile.
2. Initiates a gNSI Certz `Rotate` RPC to generate, sign, and install the node's certificate.

During the Rotate streaming RPC:

1. The bootstrap server requests the node to generate a Certificate Signing Request (CSR) based on parameters from the node's `NodeSecurityProfile`.
2. The node generates a private key and CSR locally, then sends only the CSR back to the bootstrap server.
3. The bootstrap server creates a Cert-Manager `CertificateRequest` CR with the CSR and specifies the issuer from the `NodeSecurityProfile` as the signing issuer.
4. Cert-Manager signs the CSR and stores the resulting certificate in the CertificateRequest `.status.certificate`.
5. The bootstrap server uploads the signed certificate to the node using a gNSI Certz `CertificatesUpload` RPC within the same Rotate stream.

The bootstrap server continuously monitors certificate status using TLS handshakes and gNMI capabilities on both the bootstrap gRPC server port (to detect re-ZTP events) and the main Nokia EDA management gRPC server (default port 57400).

##### SR OS

SR OS supports the [gNOI CertificateManagement service](https://github.com/openconfig/gnoi/blob/main/cert/cert.proto). During ZTP, the node downloads an initial configuration with a single gRPC server (SROS supports only one gRPC server) that references a TLS server profile called `bootstrap`.
This profile uses a certificate and private key pair (called bootstrap) that was downloaded during ZTP.

The bootstrap keypair is generated per TopoNode, signed by the `eda-bootstrap-issuer`, and uploaded to Nokia EDA's artifact server. When the node boots, its gRPC server comes up with the bootstrap keypair.

The bootstrap server detects newly booted nodes through continuous gNMI capabilities requests to the node's IP address on port 57400. It performs a TLS handshake to retrieve the certificate and verifies that it was signed by the `eda-bootstrap-issuer`: This indicates a newly ZTP'd SR OS node.

The bootstrap server then:

1. Installs a certificate profile called `EDA` using gNOI CertificateManagement.
2. Switches the gRPC server's TLS profile reference to use the new `EDA` profile via gNMI Set RPC with [commit confirmed extension](https://github.com/openconfig/reference/blob/master/rpc/gnmi/gnmi-commit-confirmed.md).

#### Certificate Rotation

Bootstrap server maintains a continuous loop that monitors and rotates the nodes' certificates. The certificates are rotated when their lifetime reaches the `RotationThreshold` (50% of the total certificate validity).

If a node certificate rotation fails, the bootstrap server generates a `NodeCertificateRotationThresholdReached` alarm:

- **Major** severity: When rotation fails at the `RotationThreshold`.
- **Critical** severity: When the certificate lifetime reaches the `CriticalFailedRotationThreshold` (70% of total validity).

The alarm is cleared once the certificate is successfully rotated.

If this alarm is generated, check the status of Nokia EDA cert-manager, related CertificateRequest custom resources, and bootstrap server logs, and ensure the node is reachable so that its certificate key pair can be rotated.

#### Bring your own node issuer

You can replace the default `eda-node-issuer` with a custom Cert-Manager Issuer that integrates with your organization's PKI. This allows node certificates to be signed by your enterprise CA while Nokia EDA continues to handle automatic certificate generation and rotation.

Unlike the API issuer (which is a single issuer for all API certificates), node issuers are referenced per `NodeSecurityProfile`. This enables different groups of nodes to use different issuers based on their security requirements or organizational boundaries.

-{{ diagram(path='diagrams/eda-tls-issuers.drawio', title='EDA Node Certificate lifecycle', page=6, zoom=1.0) }}-

/// html | div.steps

1. Create a Cert-Manager Issuer backed by your enterprise CA. You can use any issuer type supported by Cert-Manager (CA, Vault, Venafi, and so forth).

    ```yaml title="Example: CA Issuer with enterprise intermediate CA"
    apiVersion: v1
    kind: Secret
    metadata:
      name: enterprise-node-ca
      namespace: eda-system
    type: kubernetes.io/tls
    data:
      tls.crt: <base64-encoded-intermediate-ca-certificate>
      tls.key: <base64-encoded-intermediate-ca-private-key>
      ca.crt: <base64-encoded-ca-certificate>
    ---
    apiVersion: cert-manager.io/v1
    kind: Issuer
    metadata:
      name: enterprise-node-issuer
      namespace: eda-system
    spec:
      ca:
        secretName: enterprise-node-ca
    ```

    ```yaml title="Example: HashiCorp Vault Issuer"
    apiVersion: cert-manager.io/v1
    kind: Issuer
    metadata:
      name: vault-node-issuer
      namespace: eda-system
    spec:
      vault:
        server: https://vault.example.com
        path: pki_int/sign/network-nodes
        auth:
          kubernetes:
            role: eda-node-issuer
            mountPath: /v1/auth/kubernetes
    ```

2. Create a `NodeSecurityProfile` that references your custom issuer in the `issuerRef` field.

    ```yaml
    apiVersion: core.eda.nokia.com/v1
    kind: NodeSecurityProfile
    metadata:
      name: enterprise-managed-tls
      namespace: eda-system
    spec:
      nodeSelector:
      - eda.nokia.com/security-profile=enterprise
      tls:
        csrParams:
          certificateValidity: 2160h
          city: Frankfurt
          country: DE
          csrSuite: CSRSUITE_X509_KEY_TYPE_RSA_2048_SIGNATURE_ALGORITHM_SHA_2_256
          org: ACME Corp
          orgUnit: Network Operations
          state: Hesse
        issuerRef: enterprise-node-issuer  # Reference your custom issuer
    ```

3. Apply the appropriate label to nodes that should use this security profile.

    ```bash
    kubectl label toponodes.core.eda.nokia.com <node-name> \
                  eda.nokia.com/security-profile=enterprise
    ```

    Make sure to remove any conflicting labels that might influence the NodeSecurityProfile.
///

##### Using multiple Issuers for different node groups

You can create multiple `NodeSecurityProfile` resources with different issuers to segment your network by trust domain. For example:

| Profile | Node Selector | Issuer |
|---------|---------------|--------|
| `us-west-tls` | `eda.nokia.com/security-profile=us-west` | `us-west-issuer` |
| `eu-west-tls` | `eda.nokia.com/security-profile=eu-west` | `eu-west-issuer` |
| `ap-east-tls` | `eda.nokia.com/security-profile=ap-east` | `ap-east-issuer` |

Each node can only be associated with one `NodeSecurityProfile` at a time. If multiple profiles match a node's labels, the first profile (sorted by name) is used.

#### Distributing trust

For Nokia EDA services to establish secure connections with managed nodes, the appropriate trust bundles must be distributed to the pods that communicate directly with the nodes.
Only a subset of Nokia EDA pods interface directly with network nodes: **NPP**, **FE**, **PE**, **ToolBox**.

##### Automatic trust distribution (Managed TLS)

When using Managed TLS with the default `eda-node-issuer` or a custom issuer created in the `eda-system` namespace, Nokia EDA automatically distributes the CA trust bundle to the relevant pods using TrustManager Bundles.

The node CA certificate is aggregated into a trust bundle and mounted into pods that need to verify node certificates:

```yaml
apiVersion: trust.cert-manager.io/v1alpha1
kind: Bundle
metadata:
  labels:
    eda.nokia.com/backup: "true"
  name: eda-node-trust-bundle
spec:
  sources:
  - secret:
      key: ca.crt
      selector:
        matchLabels:
          eda.nokia.com/ca: node
  - configMap:
      key: ca.crt
      selector:
        matchLabels:
          eda.nokia.com/ca: node
  - configMap:
      key: shadow-trust-bundle.pem
      selector:
        matchLabels:
          eda.nokia.com/shadow-ca: node
  target:
    configMap:
      key: trust-bundle.pem
    namespaceSelector:
      matchLabels:
        kubernetes.io/metadata.name: eda-system
```

##### Custom issuer trust distribution

When using a custom issuer, ensure your CA certificate is included in the node trust bundle. Label your CA secret appropriately:

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: enterprise-node-ca
  namespace: eda-system
  labels:
    eda.nokia.com/ca: node  # Required for automatic trust distribution
type: kubernetes.io/tls
data:
  tls.crt: <base64-encoded-ca-certificate>
  tls.key: <base64-encoded-ca-private-key>
  ca.crt: <base64-encoded-root-ca-chain>  # Include full chain if needed
```

The `eda.nokia.com/ca: node` label ensures the TrustManager Bundle automatically includes your CA in the trust bundle distributed to Nokia EDA pods.

##### Unmanaged TLS trust distribution

When using Unmanaged TLS mode (certificates installed out-of-band), you must manually provide the trust bundle for node certificate verification. Create a ConfigMap or Secret containing your CA certificates and reference it in the `NodeSecurityProfile` under `spec.tls.trustBundle`:

```yaml
apiVersion: core.eda.nokia.com/v1
kind: NodeSecurityProfile
metadata:
  labels:
    eda.nokia.com/bootstrap: "true"
  name: unmanaged-tls
  namespace: eda-system
spec:
  nodeSelector:
  - eda.nokia.com/security-profile=unmanaged
  tls:
    trustBundle: eda-node-unmanaged # must include a trust bundle under the key `ca.crt`
```

The referenced ConfigMap must be labeled with `eda.nokia.com/ca: node` so that the trust bundle is distributed to Nokia EDA pods.

### Internal

Internal Nokia EDA communication encompasses all traffic between Nokia EDA pods, as well as with the Kubernetes API.

#### Nokia EDA pods

This traffic uses mTLS (Mutual TLS), with both client and server certificates signed by the `eda-internal-issuer`. Internal certificates are generated and distributed using the Cert-Manager CSI driver, while trust bundles are distributed using `eda-internal-trust-bundle` [**TrustManager Bundle**](https://cert-manager.io/docs/trust/trust-manager/#usage) Custom Resource.

To ensure that internal pods can continue communicating during issuer rotation, the previous internal CAs are preserved in a ConfigMap populated by a TrustManager Bundle:

```yaml
apiVersion: trust.cert-manager.io/v1alpha1
kind: Bundle
metadata:
  labels:
    eda.nokia.com/backup: "true"
  name: eda-internal-trust-bundle
spec:
  sources:
  - secret:
      key: ca.crt
      selector:
        matchLabels:
          eda.nokia.com/ca: internal
  - configMap:
      key: shadow-trust-bundle.pem
      selector:
        matchLabels:
          eda.nokia.com/shadow-ca: internal
  - configMap: #(1)!
      key: ca.crt
      selector:
        matchLabels:
          eda.nokia.com/ca: cx-internal
  target:
    configMap:
      key: trust-bundle.pem
    namespaceSelector:
      matchLabels:
        kubernetes.io/metadata.name: eda-system
```

1. Additional source that pulls in CA certificates published by Nokia EDA's CX (vCluster) integration so that pods in the base namespace also trust workloads running inside CX vClusters.

This Bundle aggregates the current internal CA certificate (`ca.crt`) along with any previous CAs stored under the key `shadow-trust-bundle.pem` in ConfigMaps labeled `eda.nokia.com/shadow-ca: internal`, and any `cx-internal` CA certificates contributed by the CX integration. The combined trust bundle is written to a ConfigMap called `eda-internal-trust-bundle` in Nokia EDA's base namespace, which all internal pods mount to access the internal CA trust bundle.

##### Tuning the internal certificate duration

The lifetime of the certificates signed by `eda-internal-issuer` and the time at which Cert-Manager renews them are configurable via the same `EngineConfig` resource:

```yaml title="Snippet from EngineConfig spec"
apiVersion: core.eda.nokia.com/v1
kind: EngineConfig
metadata:
  name: engine-config
  namespace: eda-system
spec:
  internalCertDuration: 720h      #(1)!
  internalCertRenewBefore: 240h   #(2)!
```

1. Validity of every internal pod certificate. Defaults to `720h` (30 days). Invalid or non-positive values fall back to the default.
2. How long before expiry Cert-Manager renews each internal certificate. Defaults to `240h` (10 days). If left empty, invalid, or set to a value greater than or equal to `internalCertDuration`, it falls back to `internalCertDuration / 3`.

These values flow into the `csi.cert-manager.io/duration` and `csi.cert-manager.io/renew-before` volume attributes on every pod that mounts an `eda-internal-issuer` CSI volume (API, Keycloak, CE, Toolbox, NPP, FE, PE, and so on). To inspect the current values:

```bash
kubectl get engineconfig engine-config -n eda-system \
  -o jsonpath='{.spec.internalCertDuration}{"\t"}{.spec.internalCertRenewBefore}{"\n"}'
```

#### Kubernetes webhooks

The webhook issuer is used by controller-based applications that need to create Validating or Mutating webhooks.

The issuer signs webhook certificates for the application pods using the Cert-Manager CSI driver:

```yaml
spec:
  volumes:
  - name: webhook-certs
    csi:
      driver: csi.cert-manager.io
      readOnly: true
      volumeAttributes:
        csi.cert-manager.io/dns-names: eda-nats-exporter-webhook-service.${POD_NAMESPACE}.svc
        csi.cert-manager.io/issuer-name: eda-webhook-issuer
```

Kubernetes webhooks require mTLS connections, meaning the Kubernetes API server must trust certificates signed by the webhook issuer. The webhook issuer's CA certificate is injected into webhook configurations using the Cert-Manager annotation `cert-manager.io/inject-ca-from`, which automatically populates the `caBundle` field:

```yaml
apiVersion: admissionregistration.k8s.io/v1
kind: MutatingWebhookConfiguration
metadata:
  name: eda-nats-exporter-mutating-webhook-configuration
  annotations:
    cert-manager.io/inject-ca-from: "eda-system/eda-webhook-ca" #(1)!
webhooks:
   ...
---
apiVersion: admissionregistration.k8s.io/v1
kind: ValidatingWebhookConfiguration
metadata:
  name: eda-nats-exporter-validating-webhook-configuration
  annotations:
    cert-manager.io/inject-ca-from: "eda-system/eda-webhook-ca" #(2)!
webhooks:
  ...
```

1. This annotation injects the CA ca.crt value in the `clientConfig` section of the Webhook. CA [Injector docs](https://cert-manager.io/docs/concepts/ca-injector/)
2. This annotation injects the CA ca.crt value in the `clientConfig` section of the Webhook. CA [Injector docs](https://cert-manager.io/docs/concepts/ca-injector/)

### External

External communication encompasses traffic initiated by EDA pods towards an external[^2] service. The following EDA pods use the external trust bundle:

- EDA Store & App Installer workflow: Used for connections to app catalogs and registries
- Artifact Server: Used for fetching artifacts from remote servers
- Config Engine: Used for connecting to remote Git servers
- AI Engine: Used for HTTPS connections to configured LLM provider endpoints (Ask EDA)
- Keycloak: Used for LDAPS and STARTTLS connections to federation directory servers
- Cloud Connect plugins & client providers: Used for connections to the external system.

External trust bundles are distributed using `eda-external-trust-bundle` [**TrustManager Bundle**](https://cert-manager.io/docs/trust/trust-manager/#usage).

```yaml
apiVersion: trust.cert-manager.io/v1alpha1
kind: Bundle
metadata:
  labels:
    eda.nokia.com/backup: "true"
  name: eda-external-trust-bundle
spec:
  sources:
  - useDefaultCAs: true
  - secret:
      key: ca.crt
      selector:
        matchLabels:
          eda.nokia.com/ca: external
  - configMap:
      key: ca.crt
      selector:
        matchLabels:
          eda.nokia.com/ca: external
  target:
    configMap:
      key: trust-bundle.pem
    namespaceSelector:
      matchLabels:
        kubernetes.io/metadata.name: eda-system
```

The bundle includes the default root certificate bundle derived from Debian's ca-certificates package.

#### Adding certificates to the bundle

To extend the external trust bundle with your own certificate authority (CA), create a configmap with the label `eda.nokia.com/ca: external`. Example:

```yaml
apiVersion: v1
kind: ConfigMap                                                                                                                                     
metadata:
  labels:
    eda.nokia.com/ca: external
  name: acme-corp-ca
  namespace: eda-system
data:
  ca.crt: |-
    -----BEGIN CERTIFICATE-----
    MIIDoTCCAomgAwIBAgIUKCbP4f3qA+ahhPrCTVF60jxc35UwDQYJKoZIhvcNAQEL
    BQAwYDELMAkGA1UEBhMCVVMxEzARBgNVBAgMCkNhbGlmb3JuaWExEjAQBgNVBAcM
    CVN1bm55dmFsZTESMBAGA1UECgwJQWNtZSBDb3JwMRQwEgYDVQQDDAtleGFtcGxl
    LmNvbTAeFw0yNjA4MTIxNjUwMjdaFw0yNzA4MTIxNjUwMjdaMGAxCzAJBgNVBAYT
    AlVTMRMwEQYDVQQIDApDYWxpZm9ybmlhMRIwEAYDVQQHDAlTdW5ueXZhbGUxEjAQ
    BgNVBAoMCUFjbWUgQ29ycDEUMBIGA1UEAwwLZXhhbXBsZS5jb20wggEiMA0GCSqG
    SIb3DQEBAQUAA4IBDwAwggEKAoIBAQCFoI8Gv6Kt22dFqAyREza9EszrPQhioiU2
    0eoO4wDvaoSF5wC0gKmG8TliUJzVBowdbwCBkqL685yl63Emh1U8yKioPYhkn/2+
    0++PHW4GEiLMqRo6TFaruN9ZVmolOm6fM0ZM0FTniwJrZ+0yQDcJcVBXKc8woURw
    Cbbf88+zH7eyiEkNsqEnl+4J6OwH/7ebDlSs51LTezlC6Nvj8vWSa6tXXlkRsJ26
    SzrJJHOwY79HE4jWuMXmfqJDL4Cmra13RrFP5kaznW3580t3Gs+MxKm4HE141ofy
    YUK5pDFvoYWsY+sj4OVxox+OfOo849pFeLMgDed2PQWTEj9KClVzAgMBAAGjUzBR
    MB0GA1UdDgQWBBSIKWDDMytElnkx73TtqEmBUiSyUjAfBgNVHSMEGDAWgBSIKWDD
    MytElnkx73TtqEmBUiSyUjAPBgNVHRMBAf8EBTADAQH/MA0GCSqGSIb3DQEBCwUA
    A4IBAQBYmvk50Od2Nj2n1SI49OwuXbwC1CaZy/70n+ezjwYVOOZCgM2Z77ldWeiz
    RVaj3kUMINLETFn1my6HstMvry1chRLnPWSLB/BHr0gZa0VeUu99A5vT4WGToDkW
    rokhfPlRIHNlqftziTrSb59DSWu1MkWXnnoQgN3UuigLSuD37vsf2pzpE/vzBM04
    y3+L8b3c6d6zWRpiCHkLF0XgDM0IbR1HaeCa5as2Ng6GMkF7pY3FsDIMDxC0mmu9
    5YD7aMccP/I7kwTuNEqLSexRUTgzPv/kg8JVLQh4fD4yf19foSX2rt/iE3qEUUTL
    a6YSgAL+QfX++A8vB2oQEQ7AtoWP
    -----END CERTIFICATE-----
```

[^1]: By default, Nokia EDA system components are installed in the `eda-system` namespace.
[^2]: "External" refers to any a non-EDA service. It may include services deployed within the same Kubernetes cluster.
