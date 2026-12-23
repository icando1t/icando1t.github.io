---
title: "Kubernetes Gateway API in Practice: Shared Gateways and Cross-Namespace Routes"
description: "Learn how GatewayClass, Gateway, and HTTPRoute separate platform and application ownership, attach routes across namespaces, and diagnose routing failures during an EKS migration."
pubDate: "2026-11-30T12:01:02Z"
updatedDate: "2026-12-24"
heroImage: "../../assets/kubernetes-gateway-api-in-practice-cover.png"
heroImageAlt: "The platform namespace owns the shared Gateway; the application namespace attaches its HTTPRoute using parentRefs and the Gateway allowedRoutes policy."
tags: ["kubernetes", "aws", "networking", "devops"]
devtoId: 5151696
---

How can a platform team operate a shared Kubernetes entry point while application teams control their own routing? Kubernetes Gateway API separates the listener and infrastructure configuration from application-specific routes, giving each team a clear set of resources to own.

**Quick answer:** The platform team manages the Gateway and `allowedRoutes`. The application team creates an HTTPRoute with a `parentRefs` namespace, Gateway name, and `sectionName`. Verify `Accepted=True`, `ResolvedRefs=True`, and the actual application response. [Jump to the configuration](#attach-the-production-dashboard).

On Amazon EKS, we used that model to attach a production dashboard to a new Envoy Gateway entry point. This article turns that migration into a practical guide to GatewayClass, Gateway, HTTPRoute, cross-namespace attachment policy, and end-to-end testing when a route fails to serve traffic. [Gateway API overview](https://gateway-api.sigs.k8s.io/docs/concepts/api-overview/)

**Contents**

- [How the resources fit together](#how-the-resources-fit-together)
- [Attach the production dashboard](#attach-the-production-dashboard)
- [Give the listener a clear attachment policy](#give-the-listener-a-clear-attachment-policy)
- [Verify reconciliation and send a real request](#verify-reconciliation-and-send-a-real-request)
- [Troubleshoot from the client toward the backend](#troubleshoot-from-the-client-toward-the-backend)
- [Operate a shared Gateway across deployments](#operate-a-shared-gateway-across-deployments)
- [Key takeaways](#key-takeaways)

## How the resources fit together

![GatewayClass selects Envoy Gateway; the shared Gateway accepts an HTTPRoute in the production namespace, and Envoy forwards client requests to the dashboard Service.](../../assets/kubernetes-gateway-api-in-practice-1.png)

A cluster-scoped `GatewayClass` identifies the controller that implements the API through its `spec.controllerName`. A namespaced `Gateway` selects a class with `spec.gatewayClassName`. It defines listeners with names, ports, protocols, and optional hostnames. An HTTPS listener can terminate TLS using a certificate from a referenced Secret. An `HTTPRoute` names a parent, optionally selects one listener, and describes how the HTTP requests arriving there reach application backends. A route can narrow its match by hostname, path, method, headers, or query parameters. [Gateway API overview](https://gateway-api.sigs.k8s.io/docs/concepts/api-overview/) · [HTTPRoute reference](https://gateway-api.sigs.k8s.io/reference/api-types/httproute/)

In the EKS migration, the external traffic path ran from clients to an AWS Network Load Balancer, then over TCP to Envoy. Envoy terminated TLS and evaluated the HTTP routes. The dashboard route sent matching requests to a Kubernetes Service, whose backing endpoints served the application. The controller and the proxy played different roles. The controller reconciled the Kubernetes objects and translated their desired state into configuration. Envoy handled live requests. This distinction gives operators two sources of evidence when something breaks: resource status for reconciliation and traffic tests for the client-to-application path. [Envoy Gateway API support](https://gateway.envoyproxy.io/latest/concepts/gatewayapi-support/) · [Kubernetes Service documentation](https://kubernetes.io/docs/concepts/services-networking/service/)

The platform team managed the shared Gateway and its listener policy. The application team managed the dashboard route in its own namespace. That division makes listener names part of a platform contract. Applications can bind to a stable name such as `https` while the platform team manages the listener and its certificate. Changing the name affects every route that selects it, even when the replacement listener uses the same network port. [Cross-namespace routing guide](https://gateway-api.sigs.k8s.io/guides/user-guides/multiple-ns/) · [HTTPRoute parent references](https://gateway-api.sigs.k8s.io/reference/api-types/httproute/)

## Attach the production dashboard

In the migration, the platform team created `default/eg-nlb`. The application team attached an `HTTPRoute` named `dashboard` from the `prod` namespace to the Gateway’s `https` listener. The public hostname and Service details are shown below. The route uses the existing hostname as an anonymized example. Use a hostname you control when applying the pattern elsewhere.

```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: dashboard
  namespace: prod
spec:
  parentRefs:
    - name: eg-nlb
      namespace: default
      sectionName: https
  hostnames:
    - dashboard.example.com
  rules:
    - backendRefs:
        - name: dashboard
          port: 80
```

The parent namespace matters because the route and the Gateway live in different namespaces. The `sectionName` sets the attachment scope to the named listener. The route declares one hostname and provides no explicit path match, so its rule uses the default prefix match of `/`. That gives this rule a broad match within its hostname. When adding another route for the same hostname, inspect the effective path ownership and API precedence rules before assuming which backend wins. [HTTPRoute reference](https://gateway-api.sigs.k8s.io/reference/api-types/httproute/) · [Gateway API specification](https://gateway-api.sigs.k8s.io/reference/api-spec/1.5/spec/)

A backend reference to a Service uses the Service port. Here the application Service exposes port `80`. The Service could map that port to an entirely different pod port with `targetPort`. Inspect `spec.ports[].port` on `prod/dashboard` when wiring the route, then inspect the same port’s `targetPort` when checking whether the application listens where Kubernetes expects it to. A correct Service reference and a working application listener are separate checks. [Kubernetes Service documentation](https://kubernetes.io/docs/concepts/services-networking/service/) · [Gateway API specification](https://gateway-api.sigs.k8s.io/reference/api-spec/1.5/spec/)

## Give the listener a clear attachment policy

Route attachment requires both sides to agree. The route asks to attach through `parentRefs`. The listener decides which route kinds and namespaces it permits through `allowedRoutes`. The default namespace policy is `Same`, so a route in `prod` needs a listener policy that admits it to a Gateway in `default`. The example below illustrates a namespace selector a platform team could use. The selector label and Secret name are illustrative configuration. The migration facts are the Gateway, listener, route, and Service shown above. [Cross-namespace routing guide](https://gateway-api.sigs.k8s.io/guides/user-guides/multiple-ns/)

```yaml
# Excerpt from Gateway.spec
listeners:
  - name: https
    hostname: dashboard.example.com
    port: 443
    protocol: HTTPS
    tls:
      mode: Terminate
      certificateRefs:
        - name: dashboard-tls
    allowedRoutes:
      kinds:
        - kind: HTTPRoute
      namespaces:
        from: Selector
        selector:
          matchLabels:
            gateway-access: public-web
```

This narrowly scoped example requires the matching label on the Namespace object for `prod`, a suitable certificate in `default/dashboard-tls`, and a working GatewayClass on the full Gateway. The listener hostname and route hostname must intersect for attachment. For a Gateway serving multiple applications, plan whether hostnames will have dedicated listeners or share one with a broader hostname policy. Namespace authorization answers who may attach a route. Hostname and path ownership still need an explicit team agreement or enforcement through admission policy. Allowing application teams to manage their own routes also means deciding who can apply the namespace label that grants attachment. [Gateway API security](https://gateway-api.sigs.k8s.io/docs/concepts/security/) · [Cross-namespace routing guide](https://gateway-api.sigs.k8s.io/guides/user-guides/multiple-ns/)

A `ReferenceGrant` is a separate permission mechanism. For example, if a route points to a Service in a different namespace, the Service’s namespace must explicitly permit that reference. In this dashboard route the Service is in the same namespace as the route, so the listener’s attachment policy is the relevant cross-namespace permission. Treat references to externally owned Services or TLS Secrets as separate dependencies and review the grants in their destination namespaces. [ReferenceGrant reference](https://gateway-api.sigs.k8s.io/reference/api-types/referencegrant/)

## Verify reconciliation and send a real request

First, check the GatewayClass, Gateway, route, and Service in the target cluster. Confirm that the selected class is accepted and the Gateway reports `Programmed=True`. On the Gateway, inspect the `https` listener’s conditions as well as the top-level conditions. A healthy Gateway can have a listener with a certificate or route attachment problem, and an overall readiness check can hide the detail you need. [Gateway API troubleshooting and status](https://gateway-api.sigs.k8s.io/docs/concepts/troubleshooting/)

```bash
kubectl get gatewayclass
kubectl -n default get gateway eg-nlb -o yaml
kubectl -n prod get httproute dashboard -o yaml
kubectl -n prod get service dashboard -o yaml
```

In the route output, find the entry in `status.parents` corresponding to `default/eg-nlb` and its `https` listener. Check that both `Accepted` and `ResolvedRefs` are `True`, and that each condition’s `observedGeneration` matches `metadata.generation`. An accepted parent entry for another listener or an older generation gives you evidence about a different configuration. A missing parent entry can indicate that the parent reference points outside the controller’s scope, so check the reference spelling, namespace, class, and controller before spending time on the application. [Gateway API troubleshooting and status](https://gateway-api.sigs.k8s.io/docs/concepts/troubleshooting/)

Second, make a request to the hostname from the same network vantage point as the intended client. If DNS still points to the previous load balancer, the illustrative command below directs the TCP connection to the new NLB while keeping the public hostname for TLS SNI, certificate validation, and application routing. Choose an application path with a known response. Check the status and headers against that expectation, then repeat through the public hostname without an override once DNS has moved. [curl option reference](https://curl.se/docs/manpage.html#--connect-to)

```bash
curl --silent --show-error --dump-header - --output /dev/null \
  --connect-to "dashboard.example.com:443:${NEW_NLB_HOSTNAME}:443" \
  https://dashboard.example.com/graph/login
```

## Troubleshoot from the client toward the backend

A connection timeout calls for checking the load balancer listener, target health, and network reachability. A TLS error moves the investigation to the certificate presented for the hostname and the HTTPS listener’s certificate reference. When TLS works and an HTTP response comes back, use Envoy access logs and application logs to determine which component produced it. A `404` can come from a proxy that found no route or from an application that received a path it cannot serve. The status code alone leaves both possibilities open. [AWS NLB troubleshooting](https://docs.aws.amazon.com/elasticloadbalancing/latest/network/load-balancer-troubleshooting.html) · [Gateway API troubleshooting and status](https://gateway-api.sigs.k8s.io/docs/concepts/troubleshooting/)

During the broader EKS cutover, one hostname resolved to the new NLB and returned `404` after listener consolidation. Its route had not been attached to the expected listener. Checking the route’s parent and listener binding resolved the problem. Use that sequence for a similar failure. Compare the request hostname and path with the route, then compare `parentRefs.sectionName` with the live Gateway listener name and inspect that exact parent entry in status. If the request made it to the application, correlate the observed upstream path and response in application logs before changing the route.

When the route is accepted but the proxy cannot reach a backend, inspect the Service selector, Service port, pod readiness, and EndpointSlices. For example, `kubectl -n prod get endpointslice -l kubernetes.io/service-name=dashboard -o yaml` shows the endpoints associated with the Service. Compare their readiness and port with the workload configuration. An existing Service can resolve successfully as a reference while having no ready endpoints for live traffic. [Kubernetes EndpointSlice documentation](https://kubernetes.io/docs/concepts/services-networking/endpoint-slices/)

## Operate a shared Gateway across deployments

Give each team permissions that match the resources it owns. A platform role can manage Gateways and listener configuration for the shared entry point. Application roles can manage HTTPRoutes in their own namespaces. Keep write access to GatewayClass resources and namespace labels with the platform administrators responsible for the corresponding policy. When a route change needs a new namespace or hostname, review that request against the shared listener policy before merging. This makes it possible to approve a narrow expansion of access without giving an application permission to edit the Gateway itself. [Gateway API security](https://gateway-api.sigs.k8s.io/docs/concepts/security/)

Apply that same ownership model to alerts. A failure to program the Gateway is likely to affect several applications and belongs with the operators of the entry point. An application route failure can be investigated first by the team that knows its expected host, paths, and responses. Include the namespace, route, parent, listener, and hostname in the handoff so both teams can inspect the same configuration generation.

Keep listener changes in the platform deployment and route changes with their owning applications. Before consolidating or renaming a listener, list every route referencing it, including routes from other namespaces. Stage the replacement and verify each intended parent before removing the old listener. For a load balancer migration, keep the old entry point available while validating traffic on the new one. Use a small set of known application requests and compare the results per hostname after each DNS batch.

A production review should cover three independently observable outcomes. The route’s current generation attaches to the intended listener and resolves references. The new entry point completes TLS for the public hostname. A request reaches the intended application and receives the expected response. Keeping these checks distinct makes it possible for the platform and application teams to locate a failure before changing the listener, route, or workload.

## Key takeaways

- Treat the Gateway listener name and attachment policy as an explicit contract between platform and application teams.
- Review `allowedRoutes` namespace policy and cross-namespace `ReferenceGrant` dependencies separately.
- Verify the current route generation, TLS, and the expected application response before moving traffic.
