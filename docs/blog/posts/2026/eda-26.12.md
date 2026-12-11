---
date: 2026-12-11
authors:
    - bwallis
tags:
    - release
---

# EDA 26.12

The wheel turns, and we are back with another major EDA release. The EDA product team are pleased to announce the release of **EDA 26.12.1** :rocket::rocket::rocket:!

Another on time release, with more features than you can shake a stick at. By the numbers we're introducing {==212 new generally available features==} into EDA, being our largest release to date! This is supplemented with an additional 29 alpha/beta features for you to play around with before use in production. Note this is our Long Term Supported release for 2026, meaning no more maintenance releases for 26.8.

This release was all about delivering on a promise - or at least starting to ;) - with a massive focus on multi vendor support. This includes Arista going GA, and your first peek at Cumulus support in EDA. Cumulus will graduate to GA in 27.4, alongside support for JunOS EVO - we will go from supporting two OS's to supporting five in the span of a few months. All with common abstractions to reduce complexity in operations.

<!-- more -->

## Multi-vendor

Let's start with the headline act. Back in 26.4 we dipped a toe in the water with limited availability support for **Arista EOS** - in 26.12 we've cannonballed into the deep end. Arista is now generally available, with app coverage growing to what you'd expect from a production deployment:

- **Day 0** - bootstrap (init configs), ZTP, and TLS certificate install/rotation.
- **Underlay** - interfaces, BGP, routing policies, and fabrics, including unnumbered IPv6 BGP-based fabrics.
- **Overlay** - L2 EVPN (`BridgeDomain`, `BridgeInterface`, `VLAN`), L3 EVPN (`Router`, `RoutedInterface`, `IRB`), and of course `VirtualNetwork`.
- **Management** - AAA node users and groups, NTP clients, and DNS clients.
- **Day 2** - component state, reboots, and OS upgrades via gNOI.

And then there's the new kid on the block - **NVIDIA Cumulus Linux** (5.16.5). Don't let the "first peek" label fool you, the coverage here is already broad. ZTP over IPv4 OOB, bootstrap, TLS certificates, interfaces, fabrics with an eBGP underlay and eBGP overlay, BGP and static routes, routing policies, L2 and L3 EVPN (with `VirtualNetwork` support), NTP, DNS, syslog, sFlow, node users, configlets, components, reboots, and upgrades are all there for you to kick the tires on. Cumulus also plays nicely with the [network topology workflow](../../../user-guide/network-topology.md), and with [NetBox](../../../apps/netbox.md)-driven topologies - define your Cumulus fabric in NetBox, and let EDA do the rest.

Not every NOS speaks gNMI for configuration the way SR Linux and SR OS do, so under the hood we've built new **push/pull provider** infrastructure to manage devices that do things a little differently - with Cumulus being its first consumer, and state still streamed via gNMI. This is a big part of how we get from two OSes to five without asking every vendor to pretend to be SR Linux.

We aren't standing still on our own OS's of course, SR Linux 26.10.1 and SR OS 26.10.1 are now supported, with their own set of app enhancements.

## EDASH

Quick question - how many terminal windows do you have open right now? Be honest.

Meet [**EDASH**](../../../user-guide/edash.md) (or EDA shell) - an interactive shell that lives right inside the EDA UI. Click the icon in the title bar and you're dropped into a terminal with `edactl`, `kubectl`, `yq`, `curl`, `vim`, `tmux` and friends at your fingertips, along with the ability to SSH straight to your EDA-managed nodes. Open multiple tabs, dock it, undock it, fullscreen it - it's your shell.

The important part is *who* EDASH thinks you are. Unlike the toolbox pod, EDASH has no access to internal certificates - `edactl` is automatically configured with the OAuth token from your UI session, so every request is authenticated and authorized as you, with your roles. Access to EDASH itself is gated by the `edash/connect` access item, so administrators stay in control of who gets a shell in the first place.

## Security

Speaking of who you are - this release packs a hefty set of security and identity features.

- **Multi-factor authentication** - flip the [**Enforce OTP**](../../../user-guide/security/user-management.md#enabling-otp-from-the-eda-ui) toggle in the password policy, and users will be asked to set up a time-based one-time password (TOTP) using their authenticator app of choice at next sign-in.
- **Single sign-on** - EDA now supports [SSO with OIDC brokering](../../../user-guide/security/single-sign-on.md), with worked examples for Microsoft Entra ID and external Keycloak, including mapping IdP claims onto EDA user groups. One less password to forget.
- **gRPC RBAC** - continuing the brain surgery from 26.8, role-based access control is now enforced on gRPC endpoints, and every OAuth-authorized request (UI, REST API, AskEDA acting on your behalf, and `edactl` from EDASH) writes an [access log](../../../user-guide/security/access-logs.md) record.
- **Trust bundles everywhere** - bring your own CA trust bundle for Keycloak, git servers, the AI engine, and the VMware, NSX, and Nutanix plugins.
- **Hardened pods** - EDA pods now run as non-root, unprivileged, with privilege escalation disallowed and read-only root filesystems wherever possible. We've also automated vulnerability and web application scanning into our release process, so you don't have to take our word for it.

And for those of you who walk away from your desk with the UI open - the idle logout time is now customizable.

## ChatOps and AI

Not everyone wants to log into another UI to find out something is on fire, so this release brings EDA to where you already are.

The new [**Slack app**](../../../apps/slack.eda.nokia.com/index.md) gives you an EDA bot, `/eda` slash commands, and interactive notifications. Ask for the health of your fabric, run natural language queries, or define your own slash commands backed by resources, all without leaving your channel. Alarms and events can be pushed to Slack as interactive messages, so you can act on them right where the conversation is happening.

For those who live in tickets, the new [**Jira app**](../../../apps/jira.eda.nokia.com/index.md) creates Jira Cloud issues from EDA alarms and state queries, and keeps each issue in step with whatever opened it - severity changes bump the priority, duplicate comments are suppressed, and nobody has to copy-paste alarm text ever again.

On the AI front, AskEDA can now answer questions using EDA documentation, and the [MCP server](../../../user-guide/mcp-server.md) has been updated to support the 2026-07-28 MCP spec, along with new observability so you can see what your agents are getting up to.

## Scale

We like to say EDA is fast. We also like to prove it - this release has been scale tested to **3000 nodes** in a multi-DC topology, with matching scale enhancements in CX so your digital twin can keep up with production. To make sure the UI doesn't fall over when presented with that many things, we've made a raft of improvements to handling large numbers of resources and large diffs, and reworked the app catalog structure to cope with more apps and versions.

## Apps

On the apps front, there's (once again) almost too much to list. VRRP is now available across both IRB and routed interfaces, BGP gains add-path and labeled unicast (and iBGP multipath for SR OS), and SR Linux now supports L3 active/active multi-homing. DC-GW fans can stitch EVPN-VXLAN to EVPN-MPLS (or EVPN-VXLAN to EVPN-VXLAN) on 7250 IXR-based SR Linux platforms, and VRFs can now have their own import/export policies. IRBs gain DHCP relay addresses and can attach to the default network instance, routers and bridge domains can be deployed without any interfaces, and `BridgeDomain` will now raise an alarm when it spots a duplicate MAC.

AI fabrics get QoS enhancements, BFD, optimized BGP timers for faster convergence, and an improved dashboard. Micro segmentation now supports centralized IRBs, and the management, AAA, and logging apps let you configure source and listening addresses - including reaching RADIUS/TACACS+ servers via a VPRN/IP-VRF.

Obviously this only covers a subset of a subset - please read the release notes.

## And many more...

- [Pipelines](../../../user-guide/pipelines.md) keep getting better - transactions can now be [rolled back](../../../user-guide/pipelines.md#rollback-behavior) when pre/post commit phases fail (with configurable behavior), running and pending pipelines can be gracefully [canceled](../../../user-guide/pipelines.md#canceling-pipeline-runs), transaction jobs are natively supported, and the UI shows you a job dependency graph.
- Transactions API v4 has landed, alongside a new unbundled transaction status, diffs of transaction basket items, and an option to replace priors when importing a basket.
- [TPI](../../../apps/tpi.eda.nokia.com/index.md) lets you perform bulk operations on EDA resources via spreadsheets, for those of you who think in Excel.
- The [ClientEngine](../../../user-guide/client-engine.md) gains a network client provider (with LLDP), plus client providers for VMware, Nutanix, OpenStack, and OpenShift.
- Dashboards get filters v2, compact line and bar chart dashlets, and full table search across datagrids.
- Topologies support multiple node, link, and endpoint types, custom icons in groupings, and highlighting of upstream/downstream connections.
- EQL syntax highlighting, relative timestamps, bulk export of resources, CR and NodeConfig diffs, and path autocomplete for configlets.
- `edabuilder` gains client engine extensions, standalone signing, a docs build command, resource scaffolding, and a command to copy published apps between registries/catalogs. Quay is now supported as an app image registry too.
- EDA now uses the Kubernetes Gateway API instead of NGINX Ingress, can be deployed on VMware vSphere 9, and shows Kubernetes status in the cluster dashboard.
- Metrics can now be remote written to VictoriaMetrics, and the OTLP exporter publishes its own metrics.

As always don't be shy to provide your feedback on any of the above, or anything else that tickles your fancy.

## Resources

Now for follow-up resources.

- [Release notes](https://documentation.nokia.com/eda/rn-navigator/) are now available for 26.12.1.
- The doc set at [docs.eda.dev](https://docs.eda.dev/) has been updated.
- A new set of 26.12 images has been pushed to the GitHub container registry, freely available for anyone who wants to get a taste of automation nirvana, with [Try EDA](../../../getting-started/try-eda.md) being updated to use them.
- I'll add a shameless plug for Discord again - you can join us via the invite link at [eda.dev/discord](https://eda.dev/discord) - please share this link with your friends, family, pets, and even people you don't like - it's open to anyone.
    - If you're a customer of EDA please reach out to get an appropriate role.

Lastly, while I have your attention I'll use this as a convenient interface to give a heads up that EDA 27.4 is planned to be delivered a month early, near the end of March, rather than at the end of April.

Enough reading - head on over to [docs.eda.dev](https://docs.eda.dev) to get started.

<small markdown>with :heart: from the EDA product team</small>
