# deployment

- Create a Deployment to **rollout** a ReplicaSet.
- Declare the **new state** of the Pods
- **Rollback** to an earlier Deployment revision 
- **Scale up** the Deployment to facilitate more load.

## Deployment notes

Deployments provide declarative rollout and rollback management for stateless workloads. Use readiness probes to control when updated Pods receive traffic, define resource requests and limits, and use an appropriate rollout strategy for the application. Check rollout progress with `kubectl rollout status deployment/<name>` and review history before rolling back. For stateful workloads, evaluate StatefulSets or other controllers rather than assuming a Deployment is always appropriate.
