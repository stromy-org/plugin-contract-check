# plugin-contract-check (source)

This directory is the source of the **public** repository `stromy-org/plugin-contract-check`
(ORG-PLAN-413 B3P). It holds only the plugin entitlement verifier and the public key list. It has no
content, contacts or campaign material. It must be public because a public plugin repo cannot call a
private reusable workflow or read a private secret.

| File | Role |
|---|---|
| `verify_entitlements.py` | the verifier (standard library plus `ssh-keygen`) |
| `verify_pr_revision.py` | checks the live PR head and base against the event and checked-out trees, before and after verification |
| `allowed_signers` | the pinned public keys; empty until activation |
| `.github/workflows/required-entitlements.yml` | the org required workflow: an organization ruleset runs it from this repo at a pinned release tag on every plugin PR; it calls the reusable workflow at a reviewed full SHA (ORG-PLAN-817) |
| `.github/workflows/entitlement-contract.yml` | the reusable workflow, pinned by full commit SHA |
| `caller/entitlement-contract.yml` | the legacy plugin-local caller on `pull_request_target`, retired plugin by plugin after the required workflow is enforced |
| `.github/workflows/repair-entitlement-check.yml` | reusable repair workflow, executed with only the calling plugin's Actions-write token |
| `caller/repair-entitlement-check.yml` | scheduled plugin-local caller installed by the parent writer |
| `repair_current_head.py` | reruns one cancelled or timed-out verifier run already bound to an open PR's current head |
| tests | `scripts/tests/test_public_plugin_entitlements.py` in stromy-org: a throwaway keypair, every paired negative control |

## How a PR is judged

1. The private parent signs `entitlements.json` (SSH signature, namespace `stromy-entitlements`) and
   opens a PR in each public plugin with it and `entitlements.json.sig`.
2. A plugin PR runs `required-entitlements.yml` from this repository, at the ruleset's pinned ref, so the PR cannot
   edit the workflow that judges it. (A legacy local caller runs on `pull_request_target`, so GitHub executes the
   **base** branch's copy.) The PR head is checked out as untrusted data.
3. The workflow reads the live PR and refuses a moved head, moved base, closed PR or checkout mismatch.
   It repeats this proof after verification, so a verdict from an older PR revision cannot pass.
4. The verifier checks: both files exist and the repo matches; the signature verifies under a pinned key;
   `seq` did not go down and `generated_at` is at most 45 days old; every server in `.agents/mcp.json` is entitled;
   the entitlements and signature change only together with a higher `seq`. From this revision it no longer
   refuses a PR that edits the local caller (ORG-PLAN-817): the org required workflow runs from this repo, so
   a plugin PR cannot change the source of its own verdict. Older revisions, still pinned by local callers,
   keep that refusal until those callers are retired.
5. Anything missing, unreadable or unavailable is `failure`. Zero checks executed is `failure`.

The org required workflow reports the context `required-entitlements / verify`. The legacy local caller reports
`entitlement-contract / verify`; the strict status rule moves to the new context before the callers are retired
(ORG-PLAN-817).

## Key rotation (add the new key, then remove the old)

1. Generate the new keypair. Add its public key to `allowed_signers` as an extra line and merge. Bump each
   plugin caller's pinned SHA (an operator change). With the required workflow, the pin is one new release of
   this repository: move `required-entitlements.yml` to the new commit, tag it, and change the ruleset's ref.
2. Switch `ENTITLEMENTS_SIGNING_KEY` in stromy-org to the new key and re-run the writer so every plugin is re-signed.
3. Only after every plugin verifies under the new key, remove the old line. A compromise runs the same
   sequence with step 3 done at once. Removing a key from this repo alone does not revoke it for a plugin:
   each caller pins an immutable verifier commit, so the caller pins must move to the removal commit.

Activation (create this repo, mint the key, require the check on the public-plugin rulesets) is an operator
gate: ORG-PLAN-413 B3PA.
