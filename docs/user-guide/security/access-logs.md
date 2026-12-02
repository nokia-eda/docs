# Access logs

/// Caution
This page covers access logs for Nokia EDA API requests.
Nokia EDA can also be operated via the Kubernetes API. Kubernetes access logging should be considered when securing a Nokia EDA deployment.
///

EDA services write an access log record for each OAuth authorized request. This includes requests via the EDA UI, REST API, AskEDA actions performed on behalf of the user, and edactl requests executed from EDASH.

Access logs capture the identity associated with an authorized call; they do not include the full API request payload or secrets from the token.

/// admonition | Note
    type: subtle-note

Access logs are not recorded for gRPC requests authorized with an [internal TLS certificate](./certificate-management.md#internal). This includes internal system communication, and `edactl` requests executed from the `eda-toolbox` pod.
///

Access log messages are written to the service `stdout` or `stderr` streams, like other Nokia EDA microservice logs. The existing Fluent Bit / Fluentd stack collects and aggregates them. For related information, see:

- Forward logs externally: [Platform logging](../administration/log-forwarding.md#syslog-forwarding).
- Inspect logs in the cluster: `lnav`in [Command line tools](../command-line-tools.md#lnav)


## Access log fields

Each access log entry includes the following data. Values are taken from the OAuth access token, where applicable.

**Common fields**

| Field | Description |
| --- | --- |
| `user` | UUID of the user or service account.  |
| `session_id` | Session identifier associated with the OAuth access token. |
| `azp` | Authorized party: the Keycloak client ID that issued or authorized the token. |
| `timestamp` | Time of the request. |
| `request_id` | Unique identifier for the API request. |
| `correlation_id` | Identifier for correlating multiple requests triggered by the same user action.<br>For example: Requests to the AskEDA AI chat will logged by the API server, and actions performed by AskEDA will be logged by the backend services using the same `correlation_id` |
| `source_ip` | The source IP address of the request |

**gRPC specific fields**

| Field | Description |
| --- | --- |
| `grpc_method` | gRPC method requested |

**REST API specific fields**

| Field | Description |
| --- | --- |
| `http_method` | HTTP method requested |
| `http_path` | HTTP path requested |
| `query` | HTTP query request parameters |
| `http_headers` | HTTP request headers. Excluding `Authorization` and `Cookie` headers. |
| `http_status` | HTTP response status code |
| `request_size` | HTTP request size, in bytes |
| `response_size` | HTTP response size, in bytes |


## Example log messages

API Server (eda-api pod)
```json
{"level":"info","ts":"2026-11-26T13:19:38.392738056Z","logger":"access","msg":"","logNum":5462,"GoID":147822,"timestamp":"2026-11-26T13:19:38.366565309Z","request_id":"cb66c22f-0573-48d9-ae28-78de27d3a1e2","correlation_id":"cb66c22f-0573-48d9-ae28-78de27d3a1e2","source_ip":"10.244.0.0","http_method":"POST","http_path":"/core/chat/v1","query":"eventclient=32f5453b-2e90-4e2f-9f91-be9991979517&stream=EDA+Chatbot-8f615611-0385-43ee-aa16-a3730c09bfd1-WebSocketListener-4b18687f-aeea-4cc2-b19e-d84162d76075","user":"f2a75035-56a5-4ba0-be9b-53e1351259be","azp":"auth","session_id":"EHlzo-MloCMfIbNJSeq2Svky","http_status":200,"duration":0.026138724,"errors":[],"request_size":0,"response_size":116,"http_user_agent":"Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/158.0.0.0 Safari/537.36","http_headers":{"Accept":["*/*"],"Accept-Encoding":["gzip, deflate, br, zstd"],"Accept-Language":["en-GB,en-US;q=0.9,en;q=0.8"],"Access-Control-Allow-Origin":["*"],"Content-Length":["2"],"Content-Type":["application/json;charset=UTF-8"],"Origin":["https://eda.example.com:9443"],"Priority":["u=1, i"],"Referer":["https://eda.example.com:9443/"],"Sec-Ch-Ua":["\"Chromium\";v=\"158\", \"Not.A/Brand\";v=\"24\", \"Google Chrome\";v=\"158\""],"Sec-Ch-Ua-Mobile":["?0"],"Sec-Ch-Ua-Platform":["\"macOS\""],"Sec-Fetch-Dest":["empty"],"Sec-Fetch-Mode":["cors"],"Sec-Fetch-Site":["same-origin"],"User-Agent":["Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/158.0.0.0 Safari/537.36"],"X-Request-Id":["cb66c22f-0573-48d9-ae28-78de27d3a1e2"]}} 
```

Workflow Engine (eda-fe pod)
```json
{"level":"info","ts":"2026-11-26T13:19:43.232323455Z","logger":"access","msg":"","logNum":7,"GoID":34039,"timestamp":"2026-11-26T13:19:43.20762444Z","duration":0.024621582,"grpc_method":"/eda.proto.wf_transaction.WFTransactionIf/RunWorkflow","grpc_code":"OK","request_id":"cb66c22f-0573-48d9-ae28-78de27d3a1e2-1-3","correlation_id":"cb66c22f-0573-48d9-ae28-78de27d3a1e2","user":"f2a75035-56a5-4ba0-be9b-53e1351259be","azp":"ai-chat","session_id":"EHlzo-MloCMfIbNJSeq2Svky","source_ip":"10.244.0.153:41782"} 
```

State Aggregator (eda-sa pod)
```json
{"level":"info","ts":"2026-11-25T15:06:03.122836445Z","logger":"access","msg":"","timestamp":"2026-11-25T15:06:02.867036445Z","duration":0.2558,"grpc_method":"/eda.proto.state_aggregator.StateAggregatorIf/QueryOneShot","grpc_code":"OK","request_id":"edactl-ffe3b297-bca3-49da-a7bf-269e93f4b983-2","correlation_id":"edactl-ffe3b297-bca3-49da-a7bf-269e93f4b983","user":"f2a75035-56a5-4ba0-be9b-53e1351259be","azp":"auth","session_id":"SvtSsSp74FWBHppOL-cFFNJt","source_ip":"10.244.0.26:49018"}
```
