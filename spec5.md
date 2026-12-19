# registry, build 5: images without an outside registry

Status: scope, interfaces and final test are fixed, 2026-12-19. Details follow from `LESSONS4.md`.

An add-on for [`Registry`](https://github.com/kermanich/design/blob/main/base-resources/registry.md), so that a machine can start its programs when every registry on the internet is down.

## 1. Scope

**In:** classes `dev`, `standard` and `external`; our front; the copier; three holder nodes per image; the signed installation bundle; export and import without a network.
**Out:** signatures and scans by policy, clean-up, cloud registries, sharing between many nodes in pieces.

**No clean-up means the store only grows.** That is deliberate: a wrong delete is worse than a full disk in a first version. `status` shows the size.

## 2. Parts

| Part | Runs as | Job |
|---|---|---|
| Distribution 3.1 | `Service`, two copies, on a `Bucket` | stores |
| Front (Rust) | beside each copy | checks identity, refuses deletes and re-pushed tags, adds the referrers API |
| Copier | `Job` per image | copies by digest, then reads everything back |
| Holders | in the node agent | three nodes keep the original compressed blobs of every needed image |

## 3. From a file to a running copy

1. The formatter turns a tag into a digest before the commit. A bare tag fails the plan.
2. After the merge the copier runs. The rollout's first step waits for it.
3. The core names three holders and puts the list into the assignment.
4. A node asks the holders, then the registry, and checks the digest itself in every case.

*Needed* means: running, the last stable version of each workload, every scheduled `Job`, and every step of a rollout in progress. Needed images are never removed from a holder.

## 4. The installation bundle

One signed archive in OCI layout: core, node, OpenBao, Envoy, Ceph, Distribution, Postgres. Every store machine keeps it. `setup` works from this file alone. **No system image is ever fetched from the registry in order to start the registry.**

## 5. Final test

1. Three VMs without any internet access are installed from the bundle, and the shop from build 1 runs.
2. Registry and bucket are switched off. A machine dies, and its copies start elsewhere from holders.
3. A push is confirmed, then the power fails. The image is complete or the push was not confirmed.
4. A changed byte in a blob is noticed by the node and fetched from elsewhere.
5. Two copies of the registry take 100 pushes at the same time without losing a tag.

## 6. Prior art to read before coding

Distribution 3.1's storage driver for S3 and its upload protocol; Spegel, for finding blobs on neighbours. Record file and commit here.

## 7. Order of work and cut list

One agent, hours 2–7, after the proxy of [`bucket`](https://github.com/kermanich/bucket/blob/main/spec5.md) works. **Cut first:** referrers, `external`, export and import. **Never cut:** the bundle, reading back after copying, test 2.

Size: 3,000–4,000 lines including tests *(estimate)*.
