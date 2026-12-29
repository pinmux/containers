# Agent notes

See [README.md](README.md) for the project goals.

- This repo and its images are public. Never add secrets, API keys, or private
  keys.
- One directory for each image: `images/<type>/<distro>/`. Share a base image
  only when real duplication appears.
- Published name: `<type>:<distro>`, plus `<type>:<distro>-YYYYMMDD`. No
  `latest` tag.
- Do not let possible aarch64 support constrain current work.
- Trusted sources for base images and packages: Microsoft, Red Hat, Fedora,
  Debian, Canonical. Ask before you add another.
- Keep docs brief and clear.
- Record decisions here or in the README, not in agent memory.
- Wrap lines at 80 columns, when reasonable to do so, even in documentation.
