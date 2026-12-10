# Lapis One system software rk3576-v1.0.0: sources

Source code and license notices for the open-source components in the Lapis One system image `rk3576-v1.0.0`.

## Components

| Group | Contents | License | Materials |
| --- | --- | --- | --- |
| Linux kernel | Linux 6.1.191 with Rockchip and Pamir changes | GPL-2.0-only; Linux-syscall-note on the files whose SPDX line names it | Source tree without one unused supplier firmware file (see `kernel/BUILD.md`), configuration, build scripts, build notes and a list of changed files |
| U-Boot | U-Boot 2017.09 with Rockchip and Pamir changes | GPL-2.0-only | Full source tree, build scripts, build notes and a list of changed files |
| Debian packages | 550 source packages from Debian 13 (trixie) and its security and backports suites, unmodified: 472 for the installed packages and 78 that installed packages name in `Built-Using` or `Static-Built-Using` because they contain code from them | Per package | Each Debian source package as Debian publishes it: the `.dsc`, the upstream source and Debian's changes |
| Packages built by Pamir | android-adbd, bluez, chromium, ffmpeg, gstreamer-webrtc, gstreamer1.0-rga, gstreamer1.0-rockchip, libdrm-cursor, librga, libv4l-rkmpp, mpp, rauc, rockchip-update-engine, umtp-responder, v4l-utils, plus the Rust crates vendored into gstreamer-webrtc and the build recipes for these packages | Per package | Source with the Pamir changes and the packaging used to build it |
| Nix packages | The 96 packages in the Nix store under the GPL, LGPL, MPL or similar licenses | Per package | Upstream source, the patches nixpkgs applies, and the license text of every Nix package on the image |
| Rockchip boot binaries | rkbin: the loader, trust and tool binaries the U-Boot and kernel image builds use | Rockchip's rkbin license | The binaries as Rockchip distributes them, with one settings file changed |
| Rust crate | serialport 4.10.0 | MPL-2.0 | The unmodified crates.io release |
| MPL modules in Nix programs | option-ext 0.2.0 in the Google Workspace CLI, go-version 1.9.0 in gh | MPL-2.0 | The unmodified releases, under `nix/sources/vendored/` in the Nix archive |

`open-source.json` lists all 669 components with version, license and archive. Each component also has its path inside the archive and its SHA-256 hash, except the 96 Nix packages: their entries list their files under `nix/sources/`, and the `SHA256SUMS` file in the Nix archive holds those hashes.

In `open-source.json`, `modified` means changed by Pamir. Debian and nixpkgs apply their own patches to the packages they build, and those patches ship in the archives: in each Debian source package, and under `nix/sources/patches/` in the Nix archive. A component that only Debian or nixpkgs patched has `modified` set to `false`.

In the kernel and U-Boot sources, each file Pamir modified from the base named in `CHANGES-pamir.txt` carries a one-line comment near the top that says it was modified and gives the dates of the changes. Files that cannot take a comment without a risk to their format are listed instead in `MODIFIED-FILES.txt` at the root of the source archive, and `CHANGES-pamir.txt` lists every file that differs from the base: added, modified and deleted. It does not list files left out of the archive. The RAUC source has a sixth patch that adds the same comments to the files the five Pamir patches change; it changes comments only and was not part of the build of the shipped package. These comment lines were added for this release, so they are not in the git commits named in the `BUILD.md` files. Because each comment line moves the rest of its file down by one line, a kernel or U-Boot built from these sources differs from the shipped one in the line numbers some diagnostic messages carry; the `BUILD.md` files give the command that removes the comment lines and restores the exact sources of the image. The kernel archive also leaves out `drivers/net/wireless/rockchip_wlan/aic8800/aic8800_bsp/aicwf_firmware_array.c`, about 1.9 MB of AICSemi firmware data that the build does not compile.

## Applicable versions

Lapis One system image `rk3576-v1.0.0`, the production image (manifest tag `rk3576-v1.0.0`, build `46867374429-1`). `open-source.json` records the SHA-256 hashes of the image files under `image`:

| File | SHA-256 |
| --- | --- |
| `lapis-dvt-prod-v1.0.0.raucb` (the system update) | `2fdf102f37ea2ef476a30e2c53df1e10b9d7432f2b051c56d7a31b514e199d84` |
| `rootfs.ext4` (system) | `7458570e0617e068af47115897f2607655a012f7cff1d3547a9494b38534676d` |
| `boot.img` (kernel) | `cf4032d518824ab41ec112c0871c8f1ebc9d27618a40c4e9aaf0742f6caacba4` |
| `vbmeta.img` | `8c5eea3107caa98ac840c15073c949f134cac4d6988466299f3df8f13d8f23ef` |
| `uboot.img` (U-Boot) | `36b6b5de918d0309396c7bbab680b9df8265fdbcc8211b87906bbbb6025fb24f` |

## Downloads

Download the attached files under **Assets**:

| File | Contents |
| --- | --- |
| `lapis-rk3576-v1.0.0-kernel.tar` | Kernel source, configuration, build notes and list of changed files |
| `lapis-rk3576-v1.0.0-u-boot.tar` | U-Boot source, build notes and list of changed files |
| `lapis-rk3576-v1.0.0-rkbin.tar` | Rockchip's boot binaries and tools |
| `lapis-rk3576-v1.0.0-build-scripts.tar` | The scripts that build the kernel and U-Boot images |
| `lapis-rk3576-v1.0.0-debian-1.tar`, `lapis-rk3576-v1.0.0-debian-2.tar` | Debian source packages, names a to k and l to z, with build notes, a table that maps each installed package to its source, and the list of installed packages without source here |
| `lapis-rk3576-v1.0.0-pool.tar` | The packages built by Pamir |
| `lapis-rk3576-v1.0.0-nix.tar` | Nix package sources, patches and license texts |
| `lapis-rk3576-v1.0.0-first-party-deps.tar` | The serialport crate, and the check of the libraries in Pamir's own programs |
| `lapis-rk3576-v1.0.0-install-kit.tar` | The install kit, for a Lapis running v1.0.0. It builds a U-Boot that accepts your own key as well as Pamir's, installs your modified packages into the v1.0.0 system, and writes that system to the slot your Lapis is not running, next to Pamir's software. It starts from the v1.0.0 system update, which Pamir support sends on request. Its `INSTALL.md` has the steps |
| `open-source.json` | Every component with its version, license and archive, and its path inside the archive and hash (for a Nix package, its files under `nix/sources/`), and the hashes of the image files |
| `SHA256SUMS` | Checksums for the files above. Check them with `sha256sum -c SHA256SUMS` |

Each archive unpacks into a directory with a `SHA256SUMS` file for its contents. Both Debian archives unpack into `debian/`; its `SHA256SUMS` comes in `lapis-rk3576-v1.0.0-debian-1.tar` and covers the source packages of both.

The kernel, U-Boot and rkbin archives each hold the source tree as a `.tar.zst` file. To unpack U-Boot and rkbin side by side, as the U-Boot build and the install kit expect:

```sh
tar -xf lapis-rk3576-v1.0.0-u-boot.tar
tar -xf lapis-rk3576-v1.0.0-rkbin.tar
mkdir -p sdk/u-boot sdk/rkbin
tar --zstd -xf u-boot/linux-rockchip-u-boot-88077c61.tar.zst -C sdk/u-boot --strip-components=1
tar --zstd -xf rkbin/rkbin-69dc6af2.tar.zst -C sdk/rkbin --strip-components=1
```

GitHub's automatically generated **Source code (zip/tar.gz)** files contain the repository index, not the component sources.

## Scope

This release covers the components listed in `open-source.json`. It includes Pamir's changes to those components: the Linux kernel, U-Boot, RAUC and the other packages built by Pamir. It does not include Pamir's own independent programs, or the device firmware and libraries that other companies supply in binary form under their own terms, apart from the Rockchip boot binaries listed above; `debian/EXCLUDED.md` lists the installed packages of both kinds. It is a source release, not a system image or an update.
