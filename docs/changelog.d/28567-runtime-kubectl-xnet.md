- **Runtime image: the bundled `kubectl` 1.38.0 is now built with `golang.org/x/net` 0.64.0.** That
  fixes CVE-2026-97044, the last high-severity finding left on the 1.38.0 release binary; no
  `kubectl` release carries the fix yet. `kubectl version` in the image reports `v1.38.0+quorum`.
