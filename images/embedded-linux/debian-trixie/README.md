# embedded-linux: Debian trixie

Tools for Yocto, U-Boot, and Linux kernel development. x86_64 only.

## Pull

```sh
podman pull ghcr.io/pinmux/embedded-linux:debian-trixie
```

The image is rebuilt daily. Dated tags, such as `debian-trixie-20261229`, are
kept for 30 days.

To run the pulled image, use its `ghcr.io` name in the run command below. Add
`--pull=newer` to get the latest daily build.

## Build

From this directory, with `podman` installed:

```sh
podman build --pull --no-cache -t embedded-linux:debian-trixie .
```

## Run

```sh
podman run --rm -it --userns=keep-id embedded-linux:debian-trixie
```

`--userns=keep-id` runs the shell as your user. BitBake does not run as root.

Files that you create in the container are lost when it exits.

## Notes

- There is no `sudo`. To add a package, add it to the `Containerfile`.
- For U-Boot or kernel docs, create a Python venv and `pip install` the
  requirements of that source tree. PDF output is not supported given current
  package list.
- Yocto Scarthgap (5.0) does not list Debian 13 as a supported host, but a
  `core-image-minimal` build should work.
