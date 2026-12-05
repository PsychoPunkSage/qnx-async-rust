id: async-rust-on-qnx
title: Async Rust on QNX 8: tokio with a native ionotify backend
summary: Build Rust std for QNX 8, run a tokio echo server on a QEMU target, and compare mio's poll() selector with its native ionotify() selector
categories: Porting & Open Source, Getting Started
tags: intermediate
platforms: QEMU
published: 2026-12-06
status: draft
authors: PsychoPunkSage
feedback_link: https://github.com/PsychoPunkSage/qnx-async-rust/issues

# Async Rust on QNX 8: tokio with a native ionotify backend

## Overview
Duration: 2:00

[tokio](https://tokio.rs) is the async runtime most Rust network code runs on.
Under it sits [mio](https://github.com/tokio-rs/mio), which asks the OS which
sockets are ready. On QNX, mio uses `poll()`, and QNX's `poll()` checks
**every** registered socket on every wakeup, idle ones included.

A native QNX selector for mio, built on `ionotify()` and pulses, removes that
cost ([tokio-rs/mio#2056](https://github.com/tokio-rs/mio/pull/2056)).

### What you'll do

- Build Rust std for QNX 8 and run a binary on a QEMU target
- Run a tokio echo server on QNX
- Measure it on mio's `poll()` selector and on the `ionotify()` selector

### What you'll need

- A Linux x86_64 host with QEMU and KVM
- QNX SDP 8.0 ([free QNX Everywhere licence](https://www.qnx.com/products/everywhere/))
- Basic Rust and shell

## Set up the host
Duration: 10:00

Install QNX SDP 8.0 with the QNX Software Center. This codelab assumes
`~/qnx800`.

Install Rust nightly with the std source. The QNX 8 targets are tier 3, so
there is no prebuilt std; cargo builds it from source.

```sh
rustup toolchain install nightly --component rust-src
```

Every command below needs the SDP environment. `qnxsdp-env.sh` is a bash
script, so run it from bash:

```sh
source ~/qnx800/qnxsdp-env.sh
```

## Boot a QNX 8 VM
Duration: 10:00

Create an SSH key and an x86_64 QEMU image with `mkqnximage`:

```sh
ssh-keygen -t ed25519 -f ~/.ssh/qnx_vm -N ''
mkdir -p ~/vm/qnxvm && cd ~/vm/qnxvm
mkqnximage --type=qemu --arch=x86_64 --cpu=4 --ram=2G --data-size=1000 \
  --hostname=qnxvm --ssh-ident=$HOME/.ssh/qnx_vm.pub --run=-h
mkqnximage --getip
```

Add the VM to `~/.ssh/config`, using the address `--getip` printed:

```
Host qnx
    Hostname <VM address>
    User root
    IdentityFile ~/.ssh/qnx_vm
```

Check it:

```sh
ssh qnx uname -a
```

```
QNX qnxvm 8.0.0 ... x86pc x86_64
```

Stop the VM with `mkqnximage --stop`; start it again with
`cd ~/vm/qnxvm && mkqnximage --run=-h`.

## Hello, QNX
Duration: 5:00

Get the runner script: cargo calls it to copy each binary to the VM over SSH
and run it there.

```sh
mkdir ~/async-qnx && cd ~/async-qnx
git clone https://github.com/PsychoPunkSage/qnx-async-rust
cargo new hello && cd hello
```

Create `.cargo/config.toml`:

```toml
[build]
target = "x86_64-pc-qnx"

[unstable]
build-std = ["std", "panic_abort"]

[target.x86_64-pc-qnx]
runner = "../qnx-async-rust/ci/qnx-runner.sh"
```

Run it:

```sh
cargo +nightly run
```

```
     Running `.../qnx-async-rust/ci/qnx-runner.sh target/x86_64-pc-qnx/debug/hello`
Hello, world!
```

The first build compiles std, so it takes a minute. The SDP provides the linker;
no other config is needed.

## A tokio echo server
Duration: 10:00

The program starts a one-thread tokio echo server, opens `N` idle client
connections, then times 20,000 round trips of 64 bytes on one more connection.

```sh
cd ~/async-qnx
cargo new echo && cd echo
cp -r ../hello/.cargo .
```

`Cargo.toml`:

```toml
[package]
name = "echo"
version = "0.1.0"
edition = "2021"

[dependencies]
tokio = { version = "1", features = ["rt", "net", "io-util"] }

[patch.crates-io]
# mio with the ionotify selector (tokio-rs/mio#2056)
mio = { git = "https://github.com/PsychoPunkSage/mio", branch = "qnx-ionotify" }
# tokio and socket2 releases don't know target_os = "qnx" yet
tokio = { path = "../qnx-async-rust/patches/tokio-1.54.1" }
socket2 = { git = "https://github.com/rust-lang/socket2", rev = "b6c3b8e" }
```

The QNX 8 targets have `target_os = "qnx"`. Released tokio, socket2 and mio
only know QNX 7's `"nto"`, hence the patches.

`src/main.rs`:

```rust
use std::io::{Read, Write};
use std::net::TcpStream;
use std::time::Instant;

use tokio::io::{AsyncReadExt, AsyncWriteExt};
use tokio::net::TcpListener;

const ROUNDS: usize = 20_000;

fn main() -> std::io::Result<()> {
    let idle: usize = std::env::args().nth(1).map_or(0, |n| n.parse().unwrap());

    // Echo server: a one-thread tokio runtime, one task per connection.
    let rt = tokio::runtime::Builder::new_current_thread().enable_io().build()?;
    let listener = rt.block_on(TcpListener::bind("127.0.0.1:0"))?;
    let addr = listener.local_addr()?;
    std::thread::spawn(move || rt.block_on(serve(listener)));

    // Idle clients: connected, never used.
    let _idle: Vec<TcpStream> = (0..idle)
        .map(|_| TcpStream::connect(addr))
        .collect::<Result<_, _>>()?;

    // One active client: 64-byte ping-pong, timed.
    let mut conn = TcpStream::connect(addr)?;
    conn.set_nodelay(true)?;
    let mut buf = [0u8; 64];
    let mut lat = Vec::with_capacity(ROUNDS);
    let start = Instant::now();
    for _ in 0..ROUNDS {
        let t = Instant::now();
        conn.write_all(&buf)?;
        conn.read_exact(&mut buf)?;
        lat.push(t.elapsed());
    }
    let rps = ROUNDS as f64 / start.elapsed().as_secs_f64();
    lat.sort();
    println!(
        "{idle} idle: {rps:.0} req/s, p50 {:?}, p99 {:?}",
        lat[ROUNDS / 2],
        lat[ROUNDS * 99 / 100]
    );
    Ok(())
}

async fn serve(listener: TcpListener) -> std::io::Result<()> {
    loop {
        let (mut stream, _) = listener.accept().await?;
        stream.set_nodelay(true)?;
        tokio::spawn(async move {
            let mut buf = vec![0; 4096];
            while let Ok(n @ 1..) = stream.read(&mut buf).await {
                if stream.write_all(&buf[..n]).await.is_err() {
                    break;
                }
            }
        });
    }
}
```

Run it with no idle connections, then with 200:

```sh
cargo +nightly run --release -- 0
cargo +nightly run --release -- 200
```

The clients use std blocking sockets, so only the server's sockets are
registered with mio. Each registration uses one QNX registered event, capped
per process by `RLIMIT_SIGEVENT_NP` (256 by default), so stay under about 250
connections or raise the limit.

## poll() vs ionotify
Duration: 5:00

On QNX the build above uses the ionotify selector. Build the same code on mio's
`poll()` selector into a separate target directory:

```sh
export RUSTFLAGS="--cfg mio_unsupported_force_poll_poll"
export CARGO_TARGET_DIR=target/poll
cargo +nightly run --release -- 0
cargo +nightly run --release -- 200
unset RUSTFLAGS CARGO_TARGET_DIR
```

One example run on a 4-vCPU QEMU VM:

| Selector | Idle connections | Requests/s | p50    | p99    |
| -------- | ---------------- | ---------- | ------ | ------ |
| poll     | 0                | 12.8k      | 74 µs  | 190 µs |
| poll     | 200              | 3.1k       | 245 µs | 881 µs |
| ionotify | 0                | 13.7k      | 65 µs  | 204 µs |
| ionotify | 200              | 13.8k      | 66 µs  | 154 µs |

Absolute numbers depend on the VM; compare runs from the same session. With
`poll()`, 200 idle connections cut throughput about 4×. With ionotify they have
no measurable cost.

## How the ionotify selector works
Duration: 3:00

- **`poll()`**: each wakeup asks the resource manager (`io-sock`) about every
  registered fd, then disarms them all. Cost grows with the number of fds.
- **ionotify**: each fd gets a pulse event (`MsgRegisterEvent`) whose value
  names its slot, armed with `ionotify(fd, _NOTIFY_ACTION_POLLARM, ...)`.
  `io-sock` sends the pulse when that fd becomes ready.
- mio's `select` waits in `MsgReceivePulse` on a private channel, so a wakeup
  costs the same however many fds are registered.
- Delivery disarms, so each pulsed fd is armed again on the next `select`; if
  it is still ready, `POLLARM` says so right away and mio reports it again.
- mio's `Waker` is a pulse on the same channel.

```
fd ── ionotify(POLLARM) ──> io-sock ── pulse ──> channel ──> mio select ──> tokio
```

## Going further
Duration: 2:00

- **Full benchmark** (mio and tokio, 10 to 1000 connections, CPU included):
  `qnx-async-rust/bench/run.sh`. Results are in the
  [qnx-async-rust README](https://github.com/PsychoPunkSage/qnx-async-rust).
- **Run mio's test suite on QNX:**
  [`ci/README.md`](https://github.com/PsychoPunkSage/qnx-async-rust/blob/main/ci/README.md).
- **Upstream:** issue [tokio-rs/mio#1902](https://github.com/tokio-rs/mio/issues/1902),
  `target_os = "qnx"` support [tokio-rs/mio#2053](https://github.com/tokio-rs/mio/pull/2053),
  ionotify selector [tokio-rs/mio#2056](https://github.com/tokio-rs/mio/pull/2056).
