# CLAUDE.md

Waveshare RPI-HMI-7A display support for Venus OS on a Raspberry Pi 4: kernel modules, device
tree overlays, boot script, installer and the optional gui-v2 setup. Details: README.md.

## Working here
- Code, comments and documentation in English. License: GPL-2.0 (derived from the Linux kernel).
- Build: `scripts/prepare-kernel.sh` prepares the Venus kernel tree in `kernel-src/`, then
  `make -C driver dist` builds the release tarball.
- No commit, push, tag or release without the maintainer's OK. Work in a branch and open a pull
  request; nothing is pushed to `main` directly.
- `private/` and `private_refs/` hold local notes and device logs with MAC and IP addresses. They
  stay out of git and are not quoted in commits, issues or pull requests.
- No secrets in the repository: tokens, passwords, IP addresses.
- Venus OS's root filesystem is read-only: everything lives under `/data/` and survives firmware
  updates.
- Nothing is installed or run on a live GX device without its owner's OK; develop and build
  locally.
- Documentation describes the current state, not old alternatives.
