# curl fork that speaks HTTP over a Windows named pipe

## Context

Requested from the firkin session (`de3fbd7b44c1-agent-cli-first-slice-b4`) on behalf of the user.

- firkin lives in `firkin-media/firkin`. Its per-user resident process, `firkin-agent`, is controlled by the `firkin` CLI over a private IPC channel (ADR 0002 in that repo).
- The first slice uses JSON-lines request/response over a local socket via the `interprocess` crate. That is a Unix socket on Linux/macOS and a named pipe on Windows. Every connection opens with a `hello` message that carries the protocol version.
- The eventual plan is to switch to HTTP over that same local endpoint on all three platforms, Docker-style. The agent can then be debugged with `curl --unix-socket` on Linux/macOS.
- On Windows there is a gap: curl cannot connect to a named pipe, so there is no equivalent way to debug the agent there.

## Need

A curl that can send HTTP over a Windows named pipe, for example a `--named-pipe \\.\pipe\<name>` option analogous to `--unix-socket`. This would restore the debugging story on Windows before or when firkin switches to HTTP over the pipe.

The preferred route is an upstream contribution to curl, if that turns out to be feasible. Otherwise, a fork carried by nqaf.

Not urgent. firkin adoption is expected to be slow, so this is groundwork for the eventual switch.

## Next steps (original)

- Before forking, check whether upstream curl, an existing fork, or another tool already covers HTTP over a Windows named pipe.
- If nothing does, decide between an upstream contribution and an nqaf-carried curl fork.

## Resolution

Closed without code. nqaf will not carry a curl fork, and no upstream contribution will be made. When firkin switches to HTTP, `firkin-agent` should listen on an AF_UNIX socket on Windows instead of a named pipe. Then the stock `curl --unix-socket C:\...\agent.sock http://x/...` works on Windows, as it does on Linux and macOS. Windows versions older than 1803, which lack AF_UNIX, don't matter.

The firkin session that made this request has ended. The user will pass the follow-up to firkin themselves.

### Findings (researched 2026-11-25)

- **Upstream curl has no named-pipe transport.** No issues or PRs exist, open, rejected or stale, and `docs/TODO.md` has no item for it. On curl-users (Oct 2023), Daniel Stenberg said that `--unix-socket` and named pipes are different things, with no position on accepting a feature: https://curl.se/mail/archive-2023-10/0009.html. libcurl programs can open a pipe through `CURLOPT_OPENSOCKETFUNCTION`, but the curl command line can't.
- **curl supports `--unix-socket` on Windows over AF_UNIX.** It was enabled in 7.65.1 and 7.70.0, and the "Address family not supported" bug was fixed in 7.80.0 (curl#5162). The System32 `curl.exe` (8.13.0, Schannel) lists `UnixSockets`: https://curl.se/windows/microsoft.html. Windows AF_UNIX supports only `SOCK_STREAM`, has no fd or credential passing, and uses file system ACLs for access control: https://devblogs.microsoft.com/commandline/af_unix-comes-to-windows/
- **The work that firkin needs is on the Rust server side.**
  - `interprocess` (2.4.x) uses only named pipes for Windows local sockets.
  - tokio (tokio#2201) and mio (mio#1667, closed) don't support AF_UNIX on Windows. A std proposal (rust#147335) was closed.
  - `uds_windows` (blocking; zbus uses it) is the most-used crate. `win_uds` and `uds-stream-windows` are young tokio wrappers.
  - hyper can serve over any `AsyncRead + AsyncWrite` stream, so an async AF_UNIX listener is the only missing piece.
- **Bridges exist but are clunky.** npiperelay plus socat is mostly used from WSL. PowerShell's `NamedPipeClientStream` can send hand-written HTTP. No curl fork with named-pipe support was found.

## Grill Log

### 2026-11-26

- Q: Which route: AF_UNIX on Windows in firkin (no curl change), upstream `--named-pipe`, an nqaf curl fork, or keep named pipes plus a bridge? — A: AF_UNIX on Windows in firkin. Stock curl on Windows (including the System32 `curl.exe`, 8.13.0, feature `UnixSockets`) already supports `--unix-socket` over Windows AF_UNIX. Windows versions older than 1803 (no AF_UNIX) don't matter. No curl change is needed.

### 2026-12-15

- Q: How should the AF_UNIX follow-up reach firkin: a message to the requesting firkin session, a GitHub issue in `firkin-media/firkin`, or only a record here? — A: Only a record here. The user would have preferred the message, but that session has ended. The user will pass the findings on to firkin.
