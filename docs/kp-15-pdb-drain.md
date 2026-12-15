\# KP-15: Pod Disruption Budget and node drain



\## What I did

1\. `kubectl get pdb -n team-a-prod` showed 1 allowed disruption (3 replicas).

2\. Drained a worker: `kubectl drain k8s-platform-worker2 --ignore-daemonsets --delete-emptydir-data`

3\. The 3 payments-api pods kept running on other nodes.

4\. Put the node back: `kubectl uncordon k8s-platform-worker2`



\## Failure case

1 replica + PDB `minAvailable: 1` made the drain get stuck.

Fix: scaled to 2 replicas, and the drain then succeeded.



\## Lessons

\- A PDB protects against planned disruptions, not crashes.

\- Run 2 or more replicas for production services.

