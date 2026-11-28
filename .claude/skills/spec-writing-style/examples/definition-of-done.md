# Example: definition of done at a human gate

Use this shape when you ask a person to confirm what "finished" means, or to
sign off on the contract between two pieces of work (for example, which PR must
land first and what the second one may then rely on). It is the closing
question of a requirements interview, and it seeds the test fixtures and the
acceptance check.

## Why it works

- **One decision, stated first.** The reader knows what to answer before reading the details.
- **Terms before use.** Each name the reader did not introduce gets one line, so the rest reads
  without guessing.
- **Done is observable and ordered.** Each numbered item names something a person or CI can check,
  in landing order. The order is the integration point: item 2 relies on item 1.
- **Pass, fail, and out of scope are separate lists.** "Must fail" names the regressions to guard
  against. "Out of scope" names deferrals so nobody silently assumes them.
- **Each case is one short line,** concrete enough to become one fixture row.
- **It ends with one open question** that invites anything the lists missed.
- **No internal IDs or jargon.** PRs are named by what they do, and commits by their short hash.

## The example

The context: a small infrastructure change. A new pull request kind, `runner-image`, must reach the
default branch before the workflows that use it, because CI builds the release tool from a pinned
commit that does not know the kind.

---

## Definition of done: how we know this work is finished

**Decision needed:** confirm or change the cases below. They become the test fixtures and the
checks for implementation acceptance.

**Terms**
- **Support PR:** the small PR that adds only the `runner-image` kind and its tests.
- **Digest PR:** the existing reviewed runner workflow PR, which moves the pins and uses the new
  kind.

**Proposed definition of done**
1. The support PR merges through the queue with all four required checks passing. `main` then
   classifies `runner-image`.
2. The digest PR moves all five tool pins to the support PR's merge commit, using the same commit
   everywhere.
3. On the digest PR's unchanged head, all four required checks pass, including the title guard. It
   then merges through the queue.

**Must pass**
- A PR from the releaser App bot on `automation/runner-image-digest` is classified as
  `runner-image`.
- `release-intent check-config` built from the new pinned commit accepts the release config.
- The offline handoff test still passes: update with an exact lease, no-op rerun, stale lease
  refused, missing branch with no write.

**Must fail**
- A human PR on `automation/runner-image-digest` is not classified as `runner-image`.
- Any of the five pins left on the old commit, `4339458`.
- A missing bot branch causes a push or PR write.

**Out of scope**
- First-time bot branch creation, which is deferred.
- Publishing a real runner image, or a live workflow run.

**Last question:** does anything else belong in this work? For example, should one live dry run of
the digest workflow be required after merge?
