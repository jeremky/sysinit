# sysinit

A single script that automates installing and configuring Debian/Ubuntu, Fedora,
Solus and SteamOS. It replaces `aptinit`, `dnfinit`, `solusinit` and `steaminit`.

The distribution is detected from `/etc/os-release`: the script tries `ID`,
then each entry of `ID_LIKE`, and uses the first one that has a
`config/<distro>/` folder. Derivatives such as Ubuntu or Linux Mint
(`ID_LIKE` containing `debian`) therefore use `config/debian/`.

## Features

| Function           | Description                                            | Distros               |
| ------------------ | ------------------------------------------------------ | --------------------- |
| `install_packages` | updates the system and installs `packages.cfg`         | debian, fedora, solus |
| `enable_flathub`   | installs flatpak if needed and adds Flathub            | all                   |
| `install_flatpaks` | installs the apps listed in `flatpaks.cfg`             | all                   |
| `install_herdr`    | installs the herdr multiplexer for the current user    | all                   |
| `install_claude`   | installs Claude Code for the current user              | all                   |
| `install_webi`     | installs the webi package manager for the current user | all                   |
| `init_passwd`      | changes the password of the current user               | steamos               |
| `auto_update`      | enables unattended upgrades                            | debian                |
| `configure_ufw`    | installs and enables the ufw firewall                  | debian                |
| `configure_sshd`   | hardens the OpenSSH server                             | all                   |
| `enable_icons`     | enables the Papirus icon theme (GNOME)                 | fedora, solus         |

> [!IMPORTANT]
> `configure_sshd` writes its config to `/etc/ssh/sshd_config.d/<user>.conf`.
> Password login stays enabled so you can't get locked out: disable it once
> your ed25519 key is imported.
>
> On SteamOS, keep `init_passwd` first in `config.cfg`: the `deck` user has no
> password until it runs, so `sudo` can't be used before that.

## Configuration

Each distro has its own folder in `config/`:

```txt
config/
├── debian/   config.cfg packages.cfg
├── fedora/   config.cfg packages.cfg
├── solus/    config.cfg packages.cfg flatpaks.cfg
└── steamos/  config.cfg flatpaks.cfg
```

`config.cfg` lists the functions to run, in order. Comment out the ones you
don't want to use.

## Usage

Run the script as a regular user. It calls `sudo` when it needs to:

```bash
./sysinit.sh                      # runs config/<distro>/config.cfg
./sysinit.sh configure_sshd       # runs a single function
```
