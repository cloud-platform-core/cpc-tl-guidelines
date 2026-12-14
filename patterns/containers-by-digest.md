# Reference containers by digest

> Fictional Example Lab pattern, taken from [Spec 0001](https://github.com/cloud-platform-core/cpc-tl-rfcs/blob/main/specs/0001-workflow-engine-mvp.md).

**Problem:** an image tag can later point to different content.

**Pattern:** reference each container image by its digest, and make the pipeline fail when a reference uses only a tag.

**Evidence:** a passing run, and a deliberately failing run with a tag-only reference.

**Cost:** updates need a reviewed change to the digest.
