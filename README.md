# mixer-gpd

Arch Linux package of [mixer-gpd](https://github.com/goabonga/mixer-gpd), the audio
mixer and mixing daemon for the GPD Pocket (`chtrt5645` sound card), packaged for
the AUR.

## Installation

```sh
makepkg -si
systemctl --user daemon-reload
systemctl --user enable --now mixer-daemon.socket
```

The package does not enable anything by itself. It replaces `gpd-pocket-mixer`,
which owned the same files, and depends on the
[ctui](https://github.com/goabonga/ctui) package, which must be installed to build it.

## What it installs

| File | Purpose |
| --- | --- |
| `/usr/bin/mixer` | terminal mixer and command line |
| `/usr/bin/mixer-daemon` | the mixing daemon |
| `/usr/lib/alsa-lib/libasound_module_pcm_mixer.so` | the `mixer` ALSA plugin |
| `/usr/lib/systemd/user/mixer-daemon.{socket,service}` | activation of the daemon by its socket |
| `/usr/lib/systemd/system/mixer-state.service` | restores and saves the card state |
| `/etc/alsa/conf.d/99-mixer.conf` | routes `default` through the daemon, kept on upgrade |

The commands, the daemon and the card state are described in the
[upstream README](https://github.com/goabonga/mixer-gpd#readme).

## Verification

```sh
scripts/check-sums.sh
makepkg --force       # downloads the sources, builds them and runs the upstream tests
```
