# LiRAYS Scada: downloads

The installers of [LiRAYS Scada](https://liraysautomation.com), a SCADA platform for industrial
plants. Its code is not here.

**By downloading or using LiRAYS Scada you accept its [license agreement](LICENSE).** If you do not
accept it, do not download it. It is free, also in production, but its code is not open: you may not
decompile it, copy it into another product or offer it as a service that several customers share.

**[Download the newest version](https://github.com/LiRAYS-Automation/lirays-downloads/releases/latest)**

| For | File |
| --- | --- |
| Debian 12 or later, Ubuntu 22.04 or later | `lirays-server-amd64.deb` |
| Raspberry Pi OS and others on 64-bit ARM | `lirays-server-arm64.deb` |
| Red Hat, Rocky and Alma 9 or later | `lirays-server-amd64.rpm`, or `arm64` |
| Any other Linux with glibc 2.28 or later | `lirays-server-amd64.tar.gz`, or `arm64` |
| Docker | `compose.yaml`, with the image `ghcr.io/lirays-automation/lirays-server` |
| Docker without internet | `lirays-image-amd64.tar.gz`, or `arm64` |
| Plant gateways that their server updates without internet | `lirays-gateway-amd64.release`, or `arm64` |

The guide to install, upgrade and maintain it is `lirays-guide.tar.gz`. Each version has its own
license agreement, `license.txt`.

## Install it

```sh
curl -fLO https://github.com/LiRAYS-Automation/lirays-downloads/releases/latest/download/lirays-server-amd64.deb
sudo apt install ./lirays-server-amd64.deb
sudo lirays-server init
```

On Red Hat, Rocky and Alma it is the `.rpm`, with `sudo dnf install ./lirays-server-amd64.rpm`.

## Check that a file is ours

Every version has the checksums of its files, signed with the key of [`lirays.asc`](lirays.asc):

```sh
gpg --import lirays.asc
gpg --verify SHA256SUMS.asc SHA256SUMS
sha256sum --check --ignore-missing SHA256SUMS
```

A version never changes after it is published. Those with `rc` in their
number, such as 1.0.0-rc.1, are candidates: for trying what comes next, and not for a plant that
is running. Until 1.0.0 is published, the newest version is a candidate.
