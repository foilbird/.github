# Foilbird OS

An immutable, API-managed operating system for Kubernetes nodes,
assembled from unmodified Debian 13 packages.

- No SSH, no shell, no package manager on the node: management only through
  `foil-agent`, a typed gRPC API over mutual TLS, every call audited.
- Read-only `/usr` on signed dm-verity, Secure Boot with your own keys,
  TPM-bound encrypted `/var`.
- Signed A/B updates with automatic rollback.

**Status:** v1-alpha, not for production. Tested in QEMU/KVM virtual machines
only; GPU support is experimental. No images or keys are published: you build
with your own.

[Source](https://github.com/foilbird/foilbird) ·
[Releases](https://github.com/foilbird/foilbird/releases) ·
[foilbird.com](https://foilbird.com) ·
Security: security@foilbird.com

Apache-2.0. Foilbird is not affiliated with Debian.
