---
title: "How Envoy Gateway Provisions an AWS Network Load Balancer on EKS"
description: "Trace the two-controller reconciliation chain from a Gateway to a public AWS NLB, choose an IP target configuration, and verify readiness across Kubernetes and AWS."
pubDate: "2026-11-30T14:36:54Z"
updatedDate: "2026-12-24"
heroImage: "../../assets/how-envoy-gateway-provisions-aws-network-load-balancer-cover.png"
heroImageAlt: "Envoy Gateway reconciles Gateway API resources into a LoadBalancer Service, then AWS Load Balancer Controller provisions the public NLB."
tags: ["kubernetes", "aws", "networking", "devops"]
devtoId: 5152565
---

What actually creates an AWS Network Load Balancer when you deploy a Kubernetes Gateway on EKS? Two controllers reconcile different parts of the desired state. Envoy Gateway creates the proxy workload and its LoadBalancer Service, then AWS Load Balancer Controller provisions the NLB and registers targets.

**Quick answer:** Set `envoyService.type: LoadBalancer`, `loadBalancerClass: service.k8s.aws/nlb`, and the AWS NLB scheme and target-type annotations in EnvoyProxy. Envoy Gateway creates the Service, and AWS Load Balancer Controller creates and registers the NLB targets. Check all three layers before DNS cutover. [Jump to the configuration](#illustrative-implementation).

This article follows that chain through an EKS migration that put an NLB in front of Envoy. It explains the target type decision, shows the configuration, and walks through how to diagnose failures from the Gateway to the AWS targets and the application. The migration details appear in the case study; the deployment and diagnostic examples illustrate the same pattern with example hostnames.

**Contents**

- [Two controllers and one request path](#two-controllers-and-one-request-path)
- [Choosing the target type](#choosing-the-target-type)
- [EKS migration case study](#eks-migration-case-study)
- [Illustrative implementation](#illustrative-implementation)
- [Troubleshooting by the last working layer](#troubleshooting-by-the-last-working-layer)
- [Operating across Availability Zones](#operating-across-availability-zones)
- [Key takeaways](#key-takeaways)

## Two controllers and one request path

![Envoy Gateway creates a LoadBalancer Service, which AWS Load Balancer Controller reconciles into a public NLB; clients connect through the NLB to Envoy Pods.](../../assets/how-envoy-gateway-provisions-aws-network-load-balancer-1.png)

The Kubernetes Gateway API describes the desired listeners and the routes that connect those listeners to application Services. Envoy Gateway watches Gateway API resources that belong to its GatewayClass. It configures Envoy and manages the Kubernetes resources needed to run and expose the proxy. Its generated LoadBalancer Service is the handoff between the Kubernetes routing configuration and AWS infrastructure.

AWS Load Balancer Controller watches that Service when it selects the controller's NLB class. It handles the AWS side of the handoff, including the load balancer, listeners, target groups, and target registration. It publishes the resulting load balancer address through the Service status. From that point, the runtime path begins at public DNS, reaches an NLB listener, then continues to an Envoy target and the Service backend selected by Envoy. The controller processes reconcile the desired configuration while the NLB and Envoy handle live traffic. [EnvoyProxy customization](https://gateway.envoyproxy.io/docs/tasks/operations/customize-envoyproxy/) · [AWS Load Balancer Controller NLB guide](https://kubernetes-sigs.github.io/aws-load-balancer-controller/latest/guide/service/nlb/)

At the edge, the NLB forwards TCP connections to Envoy in this design. The client's TLS handshake therefore reaches Envoy, which selects a certificate using the listener configuration and the requested server name. Envoy can then match HTTP hostnames and paths or handle gRPC routing. A TLS listener on the NLB would move TLS termination to a different point in the request path. Treat the AWS listener protocol as part of the architecture and inspect it explicitly after provisioning.

The three AWS load balancer families offer different ownership models for this workload. An Application Load Balancer can make application-layer routing decisions using its own rules, which is useful when AWS should own those decisions. A Classic Load Balancer is the older family and was part of the legacy EKS entry point in this project. The Network Load Balancer gives the new design a managed TCP entry point while Gateway API objects describe the application routing policy in Kubernetes. That choice also establishes where you should look for evidence about a failed request. AWS provides connection and target health information, and Envoy provides request and upstream information. [Elastic Load Balancing product documentation](https://docs.aws.amazon.com/elasticloadbalancing/latest/userguide/what-is-load-balancing.html)

## Choosing the target type

![IP and instance target modes compared, showing the different Kubernetes and AWS traffic paths](../../assets/how-envoy-gateway-provisions-aws-network-load-balancer-2.png)

With IP targets, AWS registers the Envoy Pod addresses as targets. The addresses must be reachable from the NLB through the cluster's networking setup. During a rollout, Pod addresses change, so controller reconciliation and AWS registration health affect how quickly new proxies receive traffic. Inspect the target group alongside the Pods during a replacement. A cluster may report ready Pods while the NLB is still checking the newly registered addresses.

Instance targets register worker nodes and send traffic through a Service NodePort. Kubernetes then forwards the traffic to a selected Pod according to the Service's traffic policy. That mode introduces node-level dependencies and can be appropriate where the AWS load balancer cannot directly reach Pod IPs. With either mode, check the installed controller's networking requirements and decide what the application needs to know about the original client address. Client IP preservation depends on the target group and configuration. If the architecture uses Proxy Protocol, both ends must agree about it before any TLS handshake can succeed. [AWS Load Balancer Controller Service annotations](https://kubernetes-sigs.github.io/aws-load-balancer-controller/latest/guide/service/annotations/)

## EKS migration case study

The new Gateway referenced an EnvoyProxy resource through `spec.infrastructure.parametersRef`. Its Envoy Service selected `service.k8s.aws/nlb` and requested an internet-facing load balancer with IP targets. The NLB forwarded TCP to Envoy, where TLS termination and application routing took place.

The proxy configuration used three Envoy replicas and a PodDisruptionBudget with `minAvailable: 2`. Node affinity controlled which nodes could host Envoy. The source records the scheduling controls and the replica count. Zone coverage is an operational property to verify from Pod placement and AWS target health. This matters when cross-zone load balancing is disabled, because an enabled zone needs usable targets of its own.

## Illustrative implementation

Start with Gateway API resources, an accepted Envoy Gateway class, and an installed AWS Load Balancer Controller with its documented IAM and subnet prerequisites. Confirm that the installed EnvoyProxy resource exposes the fields below. This example provisions public infrastructure when reconciled by the controllers, so apply it in a designated test environment with the intended VPC and security controls.

Create the EnvoyProxy configuration in the Gateway's namespace. The example reproduces the observed NLB settings and shows how the current EnvoyProxy API can express replicas and the disruption budget. The configuration object name is illustrative. [Envoy Gateway extension API](https://gateway.envoyproxy.io/docs/api/extension_types/) · [AWS Load Balancer Controller Service annotations](https://kubernetes-sigs.github.io/aws-load-balancer-controller/latest/guide/service/annotations/)

```yaml
apiVersion: gateway.envoyproxy.io/v1alpha1
kind: EnvoyProxy
metadata:
  name: public-nlb
  namespace: default
spec:
  provider:
    type: Kubernetes
    kubernetes:
      envoyDeployment:
        replicas: 3
      envoyPDB:
        minAvailable: 2
      envoyService:
        type: LoadBalancer
        loadBalancerClass: service.k8s.aws/nlb
        annotations:
          service.beta.kubernetes.io/aws-load-balancer-nlb-target-type: ip
          service.beta.kubernetes.io/aws-load-balancer-scheme: internet-facing
```

Then merge this excerpt into the spec of a Gateway using your Envoy Gateway class. Supply the listeners and any TLS Secret references separately. Run a server-side dry run against the target cluster to check that its installed schemas accept the configuration. Keep the configuration in the source used to deploy the Gateway so reconciliation can reproduce it. [EnvoyProxy customization](https://gateway.envoyproxy.io/docs/tasks/operations/customize-envoyproxy/)

```yaml
spec:
  infrastructure:
    parametersRef:
      group: gateway.envoyproxy.io
      kind: EnvoyProxy
      name: public-nlb
```

After applying, locate the Envoy Service by correlating the Gateway and its generated resources. Set the shell variables to their actual names and use the AWS CLI with the region and account that own the NLB.

```bash
kubectl -n default describe gateway eg-nlb
kubectl -n "$PROXY_NAMESPACE" get service "$PROXY_SERVICE" -o yaml

aws elbv2 describe-listeners --load-balancer-arn "$NLB_ARN"
aws elbv2 describe-target-groups --load-balancer-arn "$NLB_ARN"
aws elbv2 describe-target-health --target-group-arn "$TARGET_GROUP_ARN"
```

Confirm that the Service has the intended load balancer class and an external hostname. Inspect the Gateway's current `Programmed` condition and its listener status. Repeat the target health query for each relevant listener's target group. Before making DNS changes, send a request through the new load balancer using the intended application hostname, TLS server name, and request path. That test crosses the cloud networking and routing boundaries in one operation.

## Troubleshooting by the last working layer

If the Service is missing, begin with Envoy Gateway. Check the referenced class and configuration, watch for Gateway events, and verify that the controller has permission to create the proxy resources. If the Service exists but has no load balancer address, inspect its events and the AWS controller's reconciliation logs. A class mismatch, an IAM failure, a subnet discovery issue, or an AWS quota can all prevent address publication. Confirm the event or reconciliation error before changing the Service spec.

If the address exists but targets are unhealthy, look at the AWS reason codes for each target and compare the registered IP and port with the expected proxy endpoints. Check security group rules and any network ACLs on the health check path. A TCP check proves that a target accepts a connection. An HTTP or HTTPS check adds a response requirement. AWS documents that such checks use a Host header based on the load balancer node IP and listener port, so a check that depends on a public virtual hostname can fail even when a manual request with the correct hostname works. Choose a health endpoint whose contract matches the check. [AWS NLB target health checks](https://docs.aws.amazon.com/elasticloadbalancing/latest/network/target-group-health-checks.html)

If TCP connects but TLS fails, inspect the TCP-versus-TLS listener setting and the certificate presented for the requested server name. If TLS succeeds and the response is a proxy 404, inspect the route's parent status, listener attachment, hostname overlap, and path match. A 503 calls for checking application Service endpoints, upstream protocol settings, and Envoy logs. In both cases, confirm which component generated the response using a request identifier or correlated logs.

During a rollout, build a short timeline from the Pod readiness transition, target registration, and the first successful request on each replacement. If the interval between Pod readiness and AWS health is routinely significant, inspect whether the AWS controller's Pod readiness gates suit your target mode and namespace. Readiness gates can delay a Deployment's progress until a replacement registers as healthy, which is especially valuable when a rollout briefly leaves a zone with limited capacity. Confirm the documented prerequisites before relying on them. [AWS Load Balancer Controller Pod readiness gates](https://kubernetes-sigs.github.io/aws-load-balancer-controller/latest/deploy/pod_readiness_gate/)

## Operating across Availability Zones

Count ready proxies and healthy registrations by zone before treating the edge as resilient. Node affinity constrains eligibility. Topology spread or anti-affinity can influence distribution among eligible nodes. A strict placement rule can also leave a replacement pending when the cluster has no suitable capacity, so validate placement after a node drain and examine the proxy's scheduling events if replicas stall. A PodDisruptionBudget applies to voluntary evictions using the eviction API. Test Deployment rollout settings and capacity loss separately. [Kubernetes disruptions](https://kubernetes.io/docs/concepts/workloads/pods/disruptions/) · [Kubernetes topology spread constraints](https://kubernetes.io/docs/concepts/scheduling-eviction/topology-spread-constraints/)

Cross-zone forwarding lets a load balancer node send connections to targets in other enabled zones. AWS allows target group settings to override the load balancer setting. Decide which behavior fits your tolerance for zonal dependency and capacity imbalance, then inspect the effective configuration for every target group. Monitor healthy target counts by zone, new and active flows, Envoy request errors, and application latency during proxy replacement. An overall healthy target count can hide the loss of a zone. [AWS NLB cross-zone load balancing](https://docs.aws.amazon.com/elasticloadbalancing/latest/network/edit-load-balancer-attributes.html#cross-zone-load-balancing)

The useful production readiness check spans three systems. Kubernetes should show a programmed Gateway and ready proxy endpoints, AWS should show healthy targets in the intended zones, and an external client should complete a representative authenticated request. Keeping those checks distinct makes the next incident easier to localize and reveals whether a change to either controller has affected the live path.

## Key takeaways

- Inspect the generated Service to establish which controller owns NLB reconciliation.
- Choose the target type and listener protocol according to the desired network and TLS path.
- Check Gateway conditions, target health by Availability Zone, and an external application request before DNS cutover.
