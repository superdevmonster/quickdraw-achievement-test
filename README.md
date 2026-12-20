# GitHub collaboration practice

A small public repository for practicing GitHub issues, pull requests, and shared documentation changes.

Changes are made in branches and reviewed before they are merged.

## Deployment verification practice

This learning checklist builds on [IB-Dev227’s deployment checklist draft](https://github.com/IB-Dev227/quickdraw-practice/pull/2). Adapt it to a real service before use.

1. Confirm the target version and deployment environment.
2. Check that the rollout finished and the expected instances are healthy.
3. Review service logs, error rates, and alerts.
4. Test one important user workflow from start to finish.
5. If a check fails, pause the rollout and follow the service’s rollback procedure.
6. Record the checks, results, and any follow-up issue.

## Post-deployment monitoring

Agree on an observation window and an owner before rollout. During that window:

- Compare error rate, latency, and resource saturation with the pre-deployment baseline.
- Confirm health checks and alerts stay green, and follow the rollback plan if a threshold is breached.
- Record the deployed version, observation window, results, and any follow-up actions.

- Keep the rollback owner reachable until the observation window ends.
