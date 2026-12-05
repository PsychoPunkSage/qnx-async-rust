# Running mio's tests on QNX 8

## 1. Host

- Linux x86_64 with QNX SDP 8.0 installed (`~/qnx800` below).
- Rust nightly with `rust-src`:

```sh
rustup toolchain install nightly --component rust-src
```

`x86_64-pc-qnx` is a tier 3 target, so std is built from source with
`-Z build-std`. The SDP provides the linker; no extra linker config is needed.

## 2. QNX 8 VM (QEMU)

```sh
source ~/qnx800/qnxsdp-env.sh
ssh-keygen -t ed25519 -f ~/.ssh/qnx_vm -N ''
mkdir -p ~/vm/qnxvm && cd ~/vm/qnxvm
mkqnximage --type=qemu --arch=x86_64 --cpu=4 --ram=2G --data-size=1000 \
  --hostname=qnxvm --ssh-ident=$HOME/.ssh/qnx_vm.pub --run=-h
mkqnximage --getip     # VM address
mkqnximage --stop      # shut down
```

Later boots: `cd ~/vm/qnxvm && mkqnximage --run=-h`.

`~/.ssh/config`:

```
Host qnx
    Hostname <VM address>
    User root
    IdentityFile ~/.ssh/qnx_vm
```

## 3. Runner

[`qnx-runner.sh`](qnx-runner.sh) is a cargo runner: it copies each test
binary to the VM over SSH, runs it, and removes it. `QNX_SSH_HOST` overrides
the host (default `qnx`).

## 4. Test

getrandom 0.3 (a mio dev-dependency through `rand`) does not know
`target_os = "qnx"` yet. Patch a local copy by adding `"qnx"` next to `"nto"`
in its `Cargo.toml`, `src/backends.rs` and `src/util_libc.rs`, then point
`GETRANDOM` at it.

```sh
source ~/qnx800/qnxsdp-env.sh
export CARGO_TARGET_X86_64_PC_QNX_RUNNER=/path/to/qnx-async-rust/ci/qnx-runner.sh
git clone -b qnx-ionotify https://github.com/PsychoPunkSage/mio && cd mio

# ionotify selector (default on QNX)
cargo +nightly test -Z build-std=std,panic_abort --target x86_64-pc-qnx \
  --all-features --config "patch.crates-io.getrandom.path=\"$GETRANDOM\""

# poll() selector, for comparison
RUSTFLAGS="--cfg mio_unsupported_force_poll_poll" \
cargo +nightly test -Z build-std=std,panic_abort --target x86_64-pc-qnx \
  --all-features --config "patch.crates-io.getrandom.path=\"$GETRANDOM\""
```

Compile check only (no VM):

```sh
cargo +nightly check -Z build-std=std,panic_abort --target x86_64-pc-qnx --all-features
```
