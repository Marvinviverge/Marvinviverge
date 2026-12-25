# Hi, I'm Marvin

I build [**Virtum**](https://github.com/Marvinviverge/virtum), an open source command-line tool that runs local virtual machines and multi-VM labs on Linux, with a Docker-like experience.

```bash
virtum run --os debian-13 --name web   # one VM
virtum up                              # a whole lab, described in a YAML file
virtum chaos partition web db          # cut web off from db, see what holds
```

[![Demo: virtum up creates a two-VM lab and virtum shell opens a session in one of them](https://raw.githubusercontent.com/Marvinviverge/virtum/HEAD/assets/demo.en.gif)](https://virtum.dev/en/)

It is written in Rust on top of KVM and libvirt, released under Apache-2.0, and tested on Ubuntu, Debian, Fedora, Arch Linux and Windows 11 (WSL2).

[Website](https://virtum.dev/en/) · [Documentation](https://virtum.dev/en/docs/installation) · [Download](https://virtum.dev/en/download) · [Security policy](https://github.com/Marvinviverge/virtum/blob/HEAD/SECURITY.md)

Outside Virtum, I mostly write TypeScript, Vue and Go.

Found a bug or missing something in Virtum? [Open an issue](https://github.com/Marvinviverge/virtum/issues), in English or French.
