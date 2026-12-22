# portmap — which process is holding port 3000

Find the process behind a port and the folder it was started from, on Linux. One command, no root needed.

Which process is holding port 3000, and which folder was it started from.

![portmap output](portmap.svg)

## Why

You start something, close the terminal, come back later, and the port is busy. `ss` and `lsof` tell you the process name. They do not tell you *which project folder* it came from, which is the part you actually need before you kill it.

`portmap` prints the port, the protocol, the process, the PID, how long it has been running, and the working directory it was launched from.

## Run it

One line, no root, no install step:

```bash
curl -fsSL -o ~/.local/bin/portmap https://raw.githubusercontent.com/shakra000/shakra-linux-portmap/main/portmap && chmod +x ~/.local/bin/portmap && portmap
```

After that it is just `portmap` whenever you need it.

Machine-readable output for scripts:

```bash
portmap --json
```

## What you get

```
PORT   PROTO PROCESS         PID     UPTIME   WORKING DIR
------ ----- --------------- ------- -------- -----------
3000   tcp   python3         1045    0m       /tmp
5000   tcp   python3         1047    0m       /tmp
8000   tcp   python3         1043    0m       /tmp
8080   tcp6  agent-exec-serv 814     2m       ~
```

Ports owned by other users show as `-`. Run it with `sudo` if you want those too; it does not need root for your own processes.

## How it works

No `ss`, no `lsof`, no `netstat`, nothing to install:

1. Reads the listening sockets from `/proc/net/tcp` and `/proc/net/tcp6` (state `0A`).
2. Matches each socket inode against the open file descriptors in `/proc/<pid>/fd`.
3. Reads the process name from `/proc/<pid>/comm`, the folder from `/proc/<pid>/cwd`, and the start time from `/proc/<pid>/stat`.

That means it also works on minimal containers and rescue shells where the usual tools are missing.

## Requirements

Linux with `/proc` mounted, and bash 4 or newer. Nothing else.

## Ideas or something missing?

Email majidayehyashakra@gmail.com, or open an issue here.

## License

MIT, see [LICENSE](LICENSE).
