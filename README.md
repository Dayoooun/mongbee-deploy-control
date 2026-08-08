# Mongbee deployment control

This directory is the auditable source for the separate public repository `Dayoooun/mongbee-deploy-control`.
It contains deployment control metadata only. The private `Dayoooun/mongbee-harness` source and every credential remain private.
No secret value is committed here.

## Why this repository is public

GitHub Free supports Environment required reviewers and deployment protection rules only for public repositories.
The private source repository therefore has no production credentials or Cloudflare mutation authority. The public control repository owns separate approval and post-authorization secret jobs, while a repository-scoped GitHub App reads only the independently reviewed private commit.

## One-time setup

1. Create `Dayoooun/mongbee-deploy-control` as **public** and push only this README and `.github/workflows/deploy.yml` to `main`.
2. Protect `main`: require a pull request and one approval, dismiss stale approvals, require approval of the last push and conversation resolution, block force-push/deletion, require linear history, and enforce the rule for administrators.
3. Invite `monkeybgmsound2-del` as a read-only collaborator. After that person accepts, create Environment `gateway-production-approval` with:
   - required reviewer `monkeybgmsound2-del` (numeric GitHub ID `226065440`);
   - `prevent_self_review: true`;
   - deployment restricted to protected branches;
   - no administrator bypass.
4. Create Environment `gateway-production-secrets` with protected-branch-only deployment and no bypass. It has no reviewer because `needs: authorize` is its admission boundary.
5. Create a dedicated GitHub App installed only on `Dayoooun/mongbee-harness` with read-only Contents and Pull requests permissions. Store its ID and private key only in `gateway-production-approval` as `MONGBEE_SOURCE_APP_ID` and `MONGBEE_SOURCE_APP_PRIVATE_KEY`. Store the same read-only source credentials in the post-authorization Environment only when its exact checkout requires them.
6. Store the complete deployment credential object only as `MONGBEE_GATEWAY_DEPLOYMENT_SECRETS_JSON` in `gateway-production-secrets`. Do not create Cloudflare, provider, gateway-service, or signing secrets in `Dayoooun/mongbee-harness`.
7. Set public control variables `MONGBEE_OPERATOR_IDS`, `CLOUDFLARE_ACCOUNT_ID`, `MONGBEE_ROUTE_CONTRACT_PUBLIC_KEY`, and `MONGBEE_GATEWAY_PRODUCTION_READY`. The operator IDs are the comma-separated numeric IDs allowed to review source; the accepted reviewer must be distinct from the dispatcher and commit author/committer.
8. Keep private-repository Actions for credential-free CI and policy checks only. After the control workflow is live, rotate and remove every existing private-repository production credential; never copy them back into that repository.
9. Protect both `deploy-grant-*` and `deploy-nonce-*` tags against update/deletion with no bypass actors. Capture the branch protection, tag ruleset, Actions allowlist, collaborator, and both Environment API responses before provisioning any production secret.

Example approval Environment policy payload for the GitHub API:

```json
{
  "wait_timer": 0,
  "prevent_self_review": true,
  "reviewers": [{ "type": "User", "id": 226065440 }],
  "deployment_branch_policy": {
    "protected_branches": true,
    "custom_branch_policies": false
  }
}
```

## Deploy

1. Review a private pull request whose head tree is exactly the intended deployment tree and approve that exact head commit.
2. Merge it, confirm its merge commit is current private `master`, and generate a fresh nonce such as `openssl rand -hex 32`.
3. Dispatch `Deploy Mongbee gateway` with that exact `source_sha`, the explicit `bootstrap` value, and the fresh `approval_nonce`.
4. The run name and secret-free `prepare` summary expose the SHA, bootstrap value, nonce, request time, and canonical input digest. The Cloudflare account is bound from a control variable without being printed. The reviewer separately inspects the private PR, author/committer, and exact reviewed head through GitHub before approving.
5. A different required reviewer validates those values and approves `gateway-production-approval`.
6. `authorize` rejects requests outside 60 minutes, atomically consumes both `deploy-nonce-<nonce-digest>` and `deploy-grant-<request-digest>`, and proves that the source repository remains private and active, the SHA is current private `master`, comes from exactly one merged-to-master PR, has a latest material `APPROVED` review on the exact reviewed head tree by an authorized numeric operator, and that reviewer is distinct from dispatcher and mapped commit author/committer.
7. Only successful authorization admits `deploy` to `gateway-production-secrets`. It rechecks current private `master`, checks out and re-verifies the exact SHA/tree, installs locked dependencies, verifies those files stayed clean, masks every bundled credential value, runs the private deployment entrypoint, emits only a coarse failure phase, and deletes temporary credential/log/status files even on failure.

A rerun or reused nonce fails because its protected tag already exists. A retry requires a new nonce and a fresh independent approval. Deleting grant or nonce tags is forbidden operationally and by tag governance; retain them as the deployment audit ledger.

## Threat boundary

**PREVENTABLE:** a non-admin source contributor cannot rewrite the public control workflow, approve their own dispatch, deploy a direct push without a matching reviewed merged PR, replay a consumed digest, or access post-authorization secrets. **IMPOSSIBLE at the code layer:** the `Dayoooun` platform owner can change repository policies, delete evidence, or replace administrators. That owner-level risk is detection-only and requires MFA, a second operator's independent policy snapshot, GitHub audit alerts, and administrator-role separation. Checks executed from the approved private tree are quality gates; only the public control workflow's authorization checks form the non-bypassable deployment security boundary.
