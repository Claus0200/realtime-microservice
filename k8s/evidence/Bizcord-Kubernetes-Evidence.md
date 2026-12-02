# Bizcord Kubernetes lab evidence

**Test date:** 2 December 2026  
**Environment:** Docker Desktop on Windows, context `docker-desktop`  
**Application namespace:** `default`

A request to the Bizcord RealtimeCommunication API returned HTTP 202. The consumer then logged the ping message. The following results trace that request from the Kubernetes Service to the application and document the dashboard and broker used in the lab.

## Task 1 — Headlamp and read-only access

The cluster had one Ready node, `desktop-control-plane`, running Kubernetes `v1.36.1`. Helm reported Headlamp `0.46.0` as deployed in `kube-system` at revision 1. Its Deployment had one Ready and available replica.

I checked the dashboard account directly by running `kubectl -n default get pods --as=system:serviceaccount:default:headlamp-reader` and tested its permissions with `kubectl auth can-i`.

| Reader operation | Observed result |
|---|---|
| List Pods in `default` | Listed `rabbitmq-server-0` and `realtime-communication-658466747f-fnmj9`, both `1/1 Running` |
| List Pods across all namespaces | `no` |
| Read Secrets in `default` | `no` |
| Create Deployments in `default` | `no` |

Headlamp accepted the reader login. Its Pods page reported that the account could not list Pods “at the cluster scope.” The successful namespaced command and the denied cluster-wide check reproduce the distinction seen in the dashboard. Viewing individual Pod details in the browser remains unconfirmed.

## Task 2 — RabbitMQ broker and storage

| Resource | Observed result |
|---|---|
| Operator Deployment in `rabbitmq-system` | `rabbitmq-cluster-operator` had 1/1 Ready and one available replica |
| RabbitmqCluster in `default` | `rabbitmq` reported `ALLREPLICASREADY=True` and `RECONCILESUCCESS=True` |
| StatefulSet and Pod | `rabbitmq-server` had 1/1 Ready. Pod `rabbitmq-server-0` was Running with zero restarts |
| Broker Service | `rabbitmq` had ClusterIP `10.96.147.31` and exposed TCP ports `5672`, `15672` and `15692` |
| Persistent volume claim | `persistence-rabbitmq-server-0` was Bound with 10 GiB, access mode `RWO`, and the default StorageClass `standard` |

The lab Deployment uses the Service name `rabbitmq` to reach AMQP on port `5672` in the same namespace. It reads the username and password from the operator-generated `rabbitmq-default-user` Secret. The application test below verifies broker communication. The Service listing confirms that management port `15672` was exposed. A management UI login was not recorded.

## Task 3 — RealtimeCommunication deployment and message delivery

The `realtime-communication` Deployment ran image `bizcord-realtime:lab1` with one Ready and available replica. Its Pod ran on `desktop-control-plane` with zero restarts.

| Routing evidence | Value |
|---|---|
| Service address | `10.96.69.47:80` (ClusterIP) |
| Deployment selector | `app=realtime-communication` |
| Pod returned by that label selector | `realtime-communication-658466747f-fnmj9`, IP `10.244.0.11` |
| EndpointSlice for the Service | `realtime-communication-bws6z`, endpoint `10.244.0.11:8080` |

The Deployment maintained the application Pod. The matching IP in the EndpointSlice shows that the Service had the running Pod as its backend, with Service port 80 mapped to application port 8080.

### End-to-end test

With the Service port-forwarded to `localhost:8082`, I checked readiness, sent a ping and searched the consumer log from the start of the test.

| Step | Observed result |
|---|---|
| 1. GET `http://localhost:8082/health/ready` | `RabbitMQ connected` |
| 2. POST `http://localhost:8082/api/messages/ping` | `HTTP 202` |
| 3. Read the application log for `Received PingMessage` | The consumer logged the message text shown below |

```text
2026-12-02T11:30:02.909243664Z       Received PingMessage: PingMessage { Text = Hello from Bizcord }
```

The HTTP response confirms the API accepted the ping. The consumer log provides separate evidence that the published message reached the Bizcord handler through RabbitMQ.
