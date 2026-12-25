# Reviewing submissions

This page describes how community members can review a result submission before CNCF staff merge it. It follows the split discussed in [issue #90](https://github.com/cncf/k8s-ai-conformance/issues/90) and is a proposal for the maintainers to adjust.

## Purpose and scope

Community review is advisory. Per the 2026-04-21 comment in #90, new result submissions (for example a new `v1.37/<product>` directory) are merged by CNCF staff, because staff have to confirm membership and contact the submitter if it is missing. Changes to the schema, such as the `docs/AIConformance-X.Y.yaml` files or a new Kubernetes version, are merged by the current chairs. Documentation changes are handled case by case.

A community review gives staff a second reading of the evidence. It does not replace the validator in `.github/workflows/validate.yaml`, and it does not approve or merge anything.

## What to check on a result submission

Start with the validator output on the PR, then read `PRODUCT.yaml` and the artifacts. Link [instructions.md](instructions.md) where a finding depends on it.

- Every `MUST` requirement is `Implemented`. The only exception is `cluster_autoscaling`, which may be `N/A` with a justification in `notes` for platforms that do not ship a cluster autoscaler (instructions.md, "Opting Out"). The validator rejects other cases and flags `N/A` for reviewer attention.
- A requirement marked `Implemented` is not backed by a test that was skipped. The validator catches this when the skipped test is cited as evidence. Also read `e2e.log`, `junit.xml` or `results.json` for skipped tests that the notes or evidence do not mention.
- Evidence from simulated or emulated hardware (for example a simulated GPU exporter or a device plugin advertising devices that are not present) is stated in `notes` of the affected requirements and in the submission README.
- Status fields are explicit. A `SHOULD` requirement may have an empty `status` and empty `evidence`. A requirement with evidence but an empty or invalid `status` should be corrected.
- Evidence that is documentation only names the product version the pages describe, so it can be checked against `platformVersion`.
- `vendorName` matches the organization name under CNCF Members in the [CNCF Landscape](https://landscape.cncf.io/members). The validator checks this. If the PR template box is unticked, look for an explanation in the description.
- For v1.37 and later, test artifacts are included for requirements that have an automated test. instructions.md calls this recommended, and the validator warns when it is missing. Note it as minor.
- The PR description says how the cluster was set up (node count, accelerator type, platform version), so the artifacts can be read in context.

## How to write the review

Leave one comment per review, not one per line. Cite the file and requirement `id` or line, and say what evidence would resolve it. Put blocking items first, meaning anything that makes the status say more than the evidence shows, and list minor items after them. Begin with what the submission does well, and keep the tone neutral.

## Re-review (proposed)

Review again only when `PRODUCT.yaml` or the test artifacts change after the last review comment. A new commit that touches only the README or other documentation does not need another pass.

## What reviewers do not do

Reviewers do not approve or merge on behalf of staff and do not decide membership questions. A passing review is not a certification decision.

## Escalation

For membership, the validator, or whether a submission may be merged, tag the CNCF staff named in #90 or write to conformance@cncf.io. For schema or version questions, tag the current chairs. Open a new issue for disagreements about this page.

## Open choices (proposed)

Staff merge after one community comment and a passing validator, and the number of community reviewers required, are proposed in [this comment on #90](https://github.com/cncf/k8s-ai-conformance/issues/90#issuecomment-8043026797) and are for the maintainers to decide.