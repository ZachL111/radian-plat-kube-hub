# Radian Plat Kube Hub Walkthrough

I use this file as a small checklist before changing the Java implementation.

| Case | Focus | Score | Lane |
| --- | --- | ---: | --- |
| baseline | rollout width | 142 | ship |
| stress | quota pressure | 148 | ship |
| edge | route drift | 197 | ship |
| recovery | secret scope | 115 | watch |
| stale | rollout width | 203 | ship |

Start with `stale` and `recovery`. They create the widest contrast in this repository's fixture set, which makes them better review anchors than the middle cases.

The useful comparison is `rollout width` against `secret scope`, not the raw score alone.
