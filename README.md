# pinmux-containers

Opinionated container images for my own use, published as an example to learn
from.

## Goals

- A few images for different tasks, for use with `podman run`.
- Daily rebuilds with GitHub Actions, published to GitHub's container registry.
- x86_64 first.
- Later: a sealed Fedora rawhide bootc image for bare metal, signed for UEFI
  Secure Boot.

## Status

Early work. Not published yet.

- [embedded-linux, Debian trixie](images/embedded-linux/debian-trixie/README.md)

## License

MIT. See [LICENSE](LICENSE).
