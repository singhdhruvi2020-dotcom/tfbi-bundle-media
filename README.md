# TFBI Bundle Media

Artifact Publish Target for TFBI Research Bundles, per **KB-18 v1.0** (Research Bundle Delivery Protocol).

This repo holds only already-published binary artifacts (M3 keyframe
archives, M6 research proxies) for videos whose Research Bundle has been
published, delivered as **GitHub Releases** — one release per video UUID,
with the M3 archive and M6 proxy attached as release assets. It is **not**
an engineering archive:

- It is not `tfbi-studio-os` (code) or `tfbi-research` (the canonical,
  private, versioned archive every bundle is assembled into).
- It is fully regenerable from `tfbi-research` at any time — if this repo
  were deleted, every release could be reproduced by re-running
  `tfbi-bundle publish` for each UUID.
- Its public visibility is an implementation detail of the Artifact
  Publish Target abstraction (KB-18 Sec 4), not a statement about the
  confidentiality of Studio OS's engineering repos, which stay private.

Using Releases rather than committed files avoids unbounded git-history
growth as binary artifacts accumulate — see KB-18 Sec 4/12 and the
implementation comparison behind this choice.

## Layout

One release per video UUID (tag = UUID), with two assets:

```
{uuid}_keyframes.zip   # M3 -- per KB-18 Sec 7 naming
{uuid}_proxy.mp4       # M6
```

Research never accesses this repo directly — it reads the URLs Studio OS
writes into the Corpus Progress Dashboard in Notion after publishing.
