# kubectl for the runtime image

`main.go` is Kubernetes 1.38.0's own `cmd/kubectl/kubectl.go`, unchanged. `go.mod` pins the same
1.38.0 modules (`k8s.io/* v0.38.0`) with one difference from the release binary:
`golang.org/x/net` is 0.64.0 instead of 0.63.0, which fixes CVE-2026-97044. `kubectl version`
reports `v1.38.0+quorum` so the build is not mistaken for the release binary.

**Go back to the release binary** once a kubectl release ships `golang.org/x/net` 0.64.0 or later
(`go version -m kubectl` lists it): delete this directory and the `kubectl` stage in
[`../Dockerfile`](../Dockerfile), and download the binary with its published SHA-256 again.

**Until then, to bump:** `go get k8s.io/kubectl@v0.X.Y k8s.io/component-base@v0.X.Y k8s.io/client-go@v0.X.Y`,
then `go mod tidy`, copy `cmd/kubectl/kubectl.go` from the matching Kubernetes tag, and update the
version in the Dockerfile's `-ldflags`.
