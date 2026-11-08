# Fenc - File Encrypter

Public website and supporting resources for File Encrypter, an app for
password-based AES-256-GCM file encryption and decryption.

Website: <https://veniva.github.io/fenc/>

This app is distributed as closed-source software as part of our approach to security, aiming to reduce the exposure of its implementation details, potentially making the discovery of exploitable vulnerabilities more difficult, and increase the cost and effort required for potential attackers. While this approach does not guarantee security, it may help reduce certain risks associated with publicly accessible source code.

We are particularly concerned that advances in AI technologies will increasingly enable malicious actors to discover and exploit previously unknown vulnerabilities in open-source applications with each new feature release, potentially leading to zero-day attacks before these vulnerabilities are reported or patched.

## Snap

Listing: <https://snapcraft.io/file-encrypter>

This snap uses strict confinement. It has access to regular files in the user's home directory by default. It can optionally access removable media once the `removable-media` interface is connected manually:

```bash
sudo snap connect file-encrypter:removable-media
```

## Flatpak

### Select external storage

Flatpak users can grant the app access to an external drive with a `flatpak override` command, for example:

```bash
flatpak override --user \
  --filesystem="/media/mate/MY_DRIVE" \
  io.github.veniva.fenc
```

### More tweaks

Home folder access can also be obtained by the user instead of requesting it in the manifest:

```bash
flatpak override --user --filesystem=home io.github.veniva.fenc
```
