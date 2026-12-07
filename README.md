# tuiauto

Run an interactive terminal program, see what is on its screen, and type into it,
from a script or an AI agent. It does not touch your desktop, keyboard or mouse, so
you can keep working while it runs.

This repository holds the documentation and the release builds. The source code is
not published here.

## Install

With [lmctl](https://lmctl.ai):

```console
$ lmctl install tuiauto
```

Or download the archive for your platform from the
[latest release](https://github.com/lmctl-ai/tuiauto/releases/latest), check it
against `SHA256SUMS`, and put the `tuiauto` binary on your `PATH`.

| Platform | Archive | Needs |
|---|---|---|
| Linux x64 | `tuiauto-linux-x64.tar.gz` | glibc 2.28 or newer (RHEL 8/9, Ubuntu 20.04+, Debian 10+) |
| Linux arm64 | `tuiauto-linux-arm64.tar.gz` | glibc 2.28 or newer |
| macOS arm64 (Apple silicon) | `tuiauto-darwin-arm64.tar.gz` | |
| Windows x64 | `tuiauto-windows-x64.zip` | Windows 10 or later |

Each release also carries the same archives under versioned names, such as
`tuiauto-v0.1.4-linux-x64.tar.gz`. The Linux builds have no other dependencies.

```console
$ curl -LO https://github.com/lmctl-ai/tuiauto/releases/latest/download/tuiauto-linux-x64.tar.gz
$ curl -LO https://github.com/lmctl-ai/tuiauto/releases/latest/download/SHA256SUMS
$ sha256sum --ignore-missing -c SHA256SUMS
$ tar xzf tuiauto-linux-x64.tar.gz && ./tuiauto version
```

## Quick start

```console
$ tuiauto start --name py -- python -q
$ tuiauto wait --text ">>>"
$ tuiauto type "6*7" --enter --wait-text 42
$ tuiauto keys ctrl+d --wait-exit
```

A program you start keeps running between commands until you end it. Rows and
columns are counted from 1, as shown by `screen`.

## Commands

| Command | What it does | Example |
|---|---|---|
| `start [--name N] [--cols 120] [--rows 30] [--cwd D] [--env K=V]... [--unset K]... [--record F.cast] [--restore] -- CMD ARGS` (or `--cmd "line"`) | Start a program | `tuiauto start --name py -- python -q` |
| `list` | Show your sessions | `tuiauto list` |
| `attach [-s NAME]` | Watch and use a session yourself; Ctrl+] leaves it running | `tuiauto attach -s py` |
| `kill [NAME] \| --all` | End a session | `tuiauto kill py` |
| `stop` | End all sessions and stop tuiauto | `tuiauto stop` |
| `screen [--format view\|text\|lines\|ansi] [--scrollback N\|all] [--attrs] [--ruler]` | Show the screen | `tuiauto screen` |
| `screenshot [--png FILE\|--svg FILE] [--scale 1-4] [--no-cursor] [--max-bytes N]` | Save a picture of the screen | `tuiauto screenshot --png shot.png` |
| `find TEXT [--regex R] [--icase]` | Show where text is | `tuiauto find "Error"` |
| `wait [--text S] [--regex R] [--gone S] [--changed] [--exit] [--stable MS] [--new] [--history] [--timeout MS] [--icase]` | Wait until all conditions are true | `tuiauto wait --text ">>>"` |
| `state` | Is an AI agent idle, busy, asking, or stopped on an error? | `tuiauto state` |
| `choices` | Show the multiple-choice question on the screen | `tuiauto choices` |
| `choose N[,N] [--expect SIGNATURE] [--text T] [--no-submit] [--timeout MS]` | Answer it | `tuiauto choose 2` |
| `type TEXT [--enter] [--raw\|--paste] [--char-delay MS] [--delay MS] [--escapes]` | Type text | `tuiauto type "hello" --enter` |
| `keys KEY... [--delay MS]` | Press keys | `tuiauto keys ctrl+c` |
| `send BYTES` | Send special character codes | `tuiauto send "\e[A"` |
| `click ROW COL \| --text S [--nth N] [--button B] [--double] [--mods M]` | Click, in programs that support the mouse | `tuiauto click --text "OK"` |
| `scroll up\|down [N] [--row R --col C]` | Scroll | `tuiauto scroll down 5` |
| `resize COLS ROWS` | Change the screen size | `tuiauto resize 100 40` |
| `serve [--host H] [--port P] [--token T] [--detach]` | Accept requests from other programs | `tuiauto serve --detach` |
| `service install\|uninstall\|start\|stop\|status [--port P] [--host H] [--account A --password-file F]` | Run automatically when Windows starts | `tuiauto service status` |
| `info` · `version` · `help` | About tuiauto | `tuiauto info` |

Choose a session with `-s NAME`; the default is the most recently started. Add
`--json` to get JSON only. A failed command or a timed-out wait exits with code 1.
Input commands also take `--wait-text`, `--wait-stable`, `--wait-exit` and so on,
to act and see the result in one step. `tuiauto help` lists every option.

## Restarting after a reboot

Start a session with `--restore` and it is started again, in the same folder, the
next time tuiauto starts. It is forgotten when you `kill` it or it finishes
normally. To have this happen when you log on, run `tuiauto serve --detach` from
your login tasks, or use `tuiauto service install` on Windows.

## Use from other programs

```console
$ tuiauto serve --detach
$ curl -X POST -H "Authorization: Bearer $TUIAUTO_TOKEN" -d '{"text":"hi","enter":true}' http://127.0.0.1:8766/type
```

Send `POST /<command>` with the command's options as JSON. Every request needs your
token: set `TUIAUTO_TOKEN` or pass `--token`. Anyone with the token can run
programs as you, so keep it private. By default only your own computer can connect.

On Windows, a service installed without `--account` runs programs with full system
rights. Give `--account` and `--password-file` to run them as you.

Settings: `TUIAUTO_STATE_DIR` changes where tuiauto keeps its files, and
`TUIAUTO_NO_AUTOSTART=1` makes commands fail instead of starting it for you.

## Graphical apps

For graphical apps on Windows, see guiauto (`lmctl install guiauto`).

## License

MIT (see [LICENSE](LICENSE)). The embedded Terminus Font glyphs are under the SIL
Open Font License 1.1 (see [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)).
