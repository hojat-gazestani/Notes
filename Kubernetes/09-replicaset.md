# replicaset

- creating and deleting Pods as needed to reach the **desired** number
- makes sure that Pods get **self-healed**
- easily **scaled up or down** by simply updating the `.spec.replicas` field

## Operational notes

A ReplicaSet maintains the requested number of matching Pod replicas, but application rollouts are usually managed through a Deployment. Use labels and selectors carefully: a selector that matches unrelated Pods can cause unexpected ownership or scaling behavior. Monitor desired, current, and ready replica counts when diagnosing availability.
