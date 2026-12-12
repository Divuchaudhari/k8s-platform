# GitOps drift detection and self-heal demo

| Test | Manual change | Result |
|---|---|---|
| 1 | Scaled payments-api to 5 replicas | Reverted to Git value automatically |
| 2 | Changed image to nginx:1.26 | Reverted to nginx:1.27 |
| 3 | Deleted the Service | Recreated automatically |
| 4 | Self-heal off, scaled to 5 | Application showed OutOfSync, no revert |
| 5 | Self-heal back on | Returned to Synced |

Takeaway: production changes go through Git. Manual changes are reverted.