# Karpelès Lab — From silicon to software

We develop open, independently verifiable computing technologies, spanning circuit design, hardware description, operating systems, compilers, cryptography, networking and application engines.

Our projects share a common philosophy: computing systems should be understandable, reproducible and auditable at every layer.

Rather than building a single monolithic platform, we develop independent, reusable components that work on their own or together. Wherever practical we implement technologies directly from their specifications, mostly in pure Rust, without opaque dependencies or proprietary tooling: a TLS/QUIC stack, a JavaScript engine and browser, an OS kernel, a compiler back end, assembler and linker, an HDL compiler, a media framework, and open-hardware boards.

Verification is part of the work, not an afterthought: we prove that compiled firmware matches its C source, check enclave attestation offline, and audit the hardware wallets people trust with their keys.

**Build independently. Verify everything. Share openly.**

[![Website](https://img.shields.io/badge/Website-klb.jp-blue)](https://klb.jp)
[![OxideAV](https://img.shields.io/badge/GitHub-OxideAV-orange)](https://github.com/OxideAV)
[![portablesql](https://img.shields.io/badge/GitHub-portablesql-00ADD8)](https://github.com/portablesql)
[![Tibane Labs](https://img.shields.io/badge/GitHub-TibaneLabs-8A2BE2)](https://github.com/TibaneLabs)

**For AI agents:** start at [`llms.txt`](https://github.com/KarpelesLab/.github/blob/master/llms.txt) for a map of our packages, with [usage docs](https://github.com/KarpelesLab/.github/tree/master/docs) covering the [pure-Rust ecosystem](https://github.com/KarpelesLab/.github/blob/master/docs/rust/README.md), [Go modules](https://github.com/KarpelesLab/.github/blob/master/docs/go.md) and [frontend libraries](https://github.com/KarpelesLab/.github/blob/master/docs/frontend.md).

---

## Featured Projects

| Project | Description | Stars |
|---------|-------------|-------|
| [cverif](https://github.com/KarpelesLab/cverif) | Proves that compiled machine code matches its C source (translation validation), with coverage and constant-time checks | ![Stars](https://img.shields.io/github/stars/KarpelesLab/cverif) |
| [reticle](https://github.com/KarpelesLab/reticle) | VHDL and Verilog compiler from scratch in Rust: simulation, synthesis, formal verification, FPGA place-and-route and programming | ![Stars](https://img.shields.io/github/stars/KarpelesLab/reticle) |
| [goro](https://github.com/KarpelesLab/goro) | PHP interpreter implemented in Go | ![Stars](https://img.shields.io/github/stars/KarpelesLab/goro) |
| [teamclaude](https://github.com/KarpelesLab/teamclaude) | Multi-account Claude proxy with quota-based rotation | ![Stars](https://img.shields.io/github/stars/KarpelesLab/teamclaude) |
| [usdpython](https://github.com/KarpelesLab/usdpython) | Apple's usdzconvert and USD-related tools | ![Stars](https://img.shields.io/github/stars/KarpelesLab/usdpython) |
| [OxideAV](https://github.com/OxideAV) | Pure-Rust media transcoding and streaming framework — 140+ codec, container and filter crates | ![Stars](https://img.shields.io/github/stars/OxideAV/oxideav-workspace) |
| [reflink](https://github.com/KarpelesLab/reflink) | Reflink (copy-on-write) file copy in Go | ![Stars](https://img.shields.io/github/stars/KarpelesLab/reflink) |
| [squashfs](https://github.com/KarpelesLab/squashfs) | SquashFS read/write implementation in pure Go | ![Stars](https://img.shields.io/github/stars/KarpelesLab/squashfs) |
| [fstool](https://github.com/KarpelesLab/fstool) | Build, inspect, convert and repack disk images and filesystems in pure Rust | ![Stars](https://img.shields.io/github/stars/KarpelesLab/fstool) |
| [compcol](https://github.com/KarpelesLab/compcol) | 40+ compression codecs behind one streaming API, pure Rust | ![Stars](https://img.shields.io/github/stars/KarpelesLab/compcol) |
| [cterm](https://github.com/KarpelesLab/cterm) | Terminal emulator optimized for AI coding tools | ![Stars](https://img.shields.io/github/stars/KarpelesLab/cterm) |
| [graphitesql](https://github.com/KarpelesLab/graphitesql) | Pure, safe, `no_std` Rust re-implementation of SQLite | ![Stars](https://img.shields.io/github/stars/KarpelesLab/graphitesql) |
| [portablesql](https://github.com/portablesql) | Portable SQL toolkit for Go — one codebase for MySQL, PostgreSQL and SQLite | ![Stars](https://img.shields.io/github/stars/portablesql/psql) |

---

## Repository Categories

### Languages & Runtimes
Interpreters, shells, and runtime environments.

- **[goro](https://github.com/KarpelesLab/goro)** - PHP interpreter implemented in Go
- **[goro-rs](https://github.com/KarpelesLab/goro-rs)** - PHP interpreter in Rust
- **[rustygo](https://github.com/KarpelesLab/rustygo)** - Go → Rust compiler with a Rust runtime (GC, scheduler, channels, reflect) — design stage
- **[lode](https://github.com/KarpelesLab/lode)** - Lode systems programming language: safety without lifetimes, no runtime, comptime (early development)
- **[nodejs](https://github.com/KarpelesLab/nodejs)** - Node.js factory and pool for Go

### AI & Developer Tools
Tooling built around AI-assisted development.

- **[teamclaude](https://github.com/KarpelesLab/teamclaude)** - Multi-account Claude proxy with automatic quota-based rotation
- **[cterm](https://github.com/KarpelesLab/cterm)** - Terminal emulator optimized for AI coding tools
- **[mcprun](https://github.com/KarpelesLab/mcprun)** - MCP server runner
- **[mcptk](https://github.com/KarpelesLab/mcptk)** - Build MCP servers in Rust over stdio, Streamable HTTP and WebSocket, with tasks, OAuth and Claude Code channels
- **[carl](https://github.com/KarpelesLab/carl)** - Local MCP server that gives AI agents hands: Google account access (Gmail, Calendar, Drive…), agent-to-agent messaging, with Carl as the trust boundary (formerly manu)
- **[atelier](https://github.com/KarpelesLab/atelier)** - Minimal-TUI AI coding harness in Rust for OpenAI-compatible APIs, ChatGPT plans and local oxinfer models
- **[oxinfer](https://github.com/KarpelesLab/oxinfer)** - LLM, diffusion, speech and embedding inference in pure Rust: SIMD CPU, Metal/CUDA/WebGPU detected at run time ([demo](https://karpeleslab.github.io/oxinfer/))
- **[aipencil](https://github.com/KarpelesLab/aipencil)** - Render structured JSON scene descriptions to deterministic SVG/PNG
- **[nixvm](https://github.com/KarpelesLab/nixvm)** - Portable sandbox running a real Linux userland by emulating syscalls, not hardware
- **[bnpm](https://github.com/KarpelesLab/bnpm)** - Sandboxed package manager using Linux namespaces

### Pure Rust Ecosystem
A growing family of pure-Rust implementations — no C, no FFI, often `no_std`. See also [OxideAV](#media--audio) and [graphitesql](#databases--sql).

**Applications & engines**
- **[argus](https://github.com/KarpelesLab/argus)** - Web browser written in pure Rust (in-house engine, GUI + headless)
- **[kataan](https://github.com/KarpelesLab/kataan)** - High-performance JavaScript engine in pure Rust (interpreter, bytecode VM, x86-64 JIT, WebAssembly)
- **[z3rs](https://github.com/KarpelesLab/z3rs)** - `no_std` port of the Z3 theorem prover, no GMP or native deps
- **[mathesis](https://github.com/KarpelesLab/mathesis)** - Mathematica-style computational notebook running entirely in the browser ([live](https://karpeleslab.github.io/mathesis/))
- **[rsurl](https://github.com/KarpelesLab/rsurl)** - Pure-Rust curl — HTTP/1-3, FTP, SFTP, WebSocket, and many more protocols
- **[httpsd](https://github.com/KarpelesLab/httpsd)** - HTTP/1.1, HTTP/2 and HTTP/3 server with a sans-I/O core and pluggable runtimes
- **[puressh](https://github.com/KarpelesLab/puressh)** - SSH library and CLI suite (ssh/sftp/scp/sshd)
- **[puregit](https://github.com/KarpelesLab/puregit)** - Git from scratch: object model, packfiles, smart protocol client + server over HTTP and SSH
- **[fstool](https://github.com/KarpelesLab/fstool)** - Build, inspect, convert, and repack disk images and filesystems
- **[origami](https://github.com/KarpelesLab/origami)** - Experimental first-principles protein folder (all-atom MD, GPU-accelerated via wgpu)
- **[cadlab](https://github.com/KarpelesLab/cadlab)** - Headless electronics CAD for programs and AI agents: parts, circuits, boards, autorouting, DRC, fab outputs (CLI + MCP)
- **[guide](https://github.com/KarpelesLab/guide)** - Placement and routing engine shared across PCBs, FPGAs and other routing problems (pre-alpha)
- **[ems](https://github.com/KarpelesLab/ems)** - FDTD electromagnetic field solver, a drop-in replacement for openEMS (early development)

**Systems & toolchain**
- **[kintane](https://github.com/KarpelesLab/kintane)** - Modular OS kernel, from no-MMU microcontrollers to multi-socket SMP
- **[purestd](https://github.com/KarpelesLab/purestd)** - A Rust `std` that never calls libc — direct kernel syscalls all the way down
- **[dldota](https://github.com/KarpelesLab/dldota)** - Load system shared libraries from static or libc-free binaries by booting the system's own ld.so
- **[rustlibc](https://github.com/KarpelesLab/rustlibc)** - Full libc in Rust with C bindings, a drop-in for glibc or musl
- **[latticefoundry](https://github.com/KarpelesLab/latticefoundry)** - Clean-room compiler back-end framework (SSA IR, codegen, object files, linker core)
- **[qld](https://github.com/KarpelesLab/qld)** - Fast parallel linker, drop-in for GNU ld / gold / lld / mold
- **[rsasm](https://github.com/KarpelesLab/rsasm)** - Multi-target assembler accepting real-world asm syntaxes
- **[reticle](https://github.com/KarpelesLab/reticle)** - VHDL and Verilog compiler from scratch: simulation, synthesis, formal verification, FPGA place-and-route, bitstreams and JTAG programming
- **[univdreams](https://github.com/KarpelesLab/univdreams)** - Universal decompiler + compiler (ELF, PE, Mach-O round-trip)
- **[rsemu](https://github.com/KarpelesLab/rsemu)** - Multiplatform emulator built on a generic framework, machines described by config files
- **[x11anywhere](https://github.com/KarpelesLab/x11anywhere)** - Portable X11 server with native backends for Linux, macOS and Windows
- **[fullrust](https://github.com/KarpelesLab/fullrust)** - 100% Rust binaries
- **[oscall](https://github.com/KarpelesLab/oscall)** - Zero-dependency `no_std` OS layer: files, mmap, sockets, io_uring/IOCP, processes; raw syscalls on Linux (no libc), macOS, Windows, WASI
- **[cverif](https://github.com/KarpelesLab/cverif)** - Proves that compiled ARM Thumb machine code matches its C source (translation validation), with coverage, counterexamples and constant-time checks; zero deps

**Libraries**
- **[purecrypto](https://github.com/KarpelesLab/purecrypto)** - Crypto toolkit: classical & post-quantum, X.509, TLS/DTLS/QUIC
- **[purecrypto-tpm](https://github.com/KarpelesLab/purecrypto-tpm)** - TPM 2.0 stack speaking the wire protocol directly, no tpm2-tss
- **[puremp](https://github.com/KarpelesLab/puremp)** - Arbitrary-precision arithmetic: integers, rationals, MPFR-class floats, polynomials, matrices
- **[compcol](https://github.com/KarpelesLab/compcol)** - 40+ compression/decompression codecs behind one uniform streaming API, plus an allocation-free `embed` mode for microcontrollers (absorbed minizlib)
- **[minlz-rs](https://github.com/KarpelesLab/minlz-rs)** - S2 compression, binary-compatible with Go's klauspost/compress/s2
- **[anydcode](https://github.com/KarpelesLab/anydcode)** - Encode/decode 50+ 1D/2D barcode symbologies (QR, Data Matrix, PDF417, Aztec, App Clip Codes…)
- **[charcode](https://github.com/KarpelesLab/charcode)** - WHATWG Encoding Standard character conversion, zero deps, no `unsafe`
- **[tomlproc](https://github.com/KarpelesLab/tomlproc)** - Complete TOML 1.1.0 parser and serializer, zero deps, `no_std`
- **[emjson](https://github.com/KarpelesLab/emjson)** - Streaming JSON parser, writer and in-place editor for embedded systems, in a few hundred bytes of RAM
- **[noroi](https://github.com/KarpelesLab/noroi)** - Rich curses-style terminal UI with zero external crates
- **[stipple](https://github.com/KarpelesLab/stipple)** - Self-drawn, themeable cross-platform UI toolkit (desktop, mobile, web)
- **[ldtray](https://github.com/KarpelesLab/ldtray)** - Cross-platform tray icons with no compile-time GUI linkage
- **[dlsym](https://github.com/KarpelesLab/dlsym)** - Memory-safe dlopen/LoadLibrary with a C header → Rust bindings generator
- **[rawusb](https://github.com/KarpelesLab/rawusb)** - Dependency-free cross-platform USB access in the spirit of libusb (Linux, macOS, Windows)
- **[rsupd](https://github.com/KarpelesLab/rsupd)** - Signed release distribution and in-place auto-updates (successor to goupd)
- **[cacrt](https://github.com/KarpelesLab/cacrt)** - `no_std` curated CA root certificates by OpenSSL subject hash
- **[psl2](https://github.com/KarpelesLab/psl2)** - Fast `no_std` Public Suffix List with built-in IDNA
- **[polyclip](https://github.com/KarpelesLab/polyclip)** - Exact integer 2D polygon geometry: booleans, offsetting, arcs, distance queries, triangulation
- **[csx](https://github.com/KarpelesLab/csx)** - CSXCAD/openEMS-compatible geometry and material modeling, zero dependencies
- **[hdf5rs](https://github.com/KarpelesLab/hdf5rs)** - HDF5 file reader and writer, no libhdf5, no `unsafe`

### Databases & SQL
Database toolkits and storage engines.

- **[portablesql](https://github.com/portablesql)** - Portable SQL toolkit for Go: write database code once, run it on MySQL / MariaDB, PostgreSQL / CockroachDB and SQLite
  - [psql](https://github.com/portablesql/psql) core (struct binding, query builder, transactions, associations) with [MySQL](https://github.com/portablesql/psql-mysql), [PostgreSQL](https://github.com/portablesql/psql-pgsql) and [SQLite](https://github.com/portablesql/psql-sqlite) drivers — [docs](https://portablesql.github.io)
- **[graphitesql](https://github.com/KarpelesLab/graphitesql)** - Pure-Rust, `no_std` re-implementation of SQLite, file-format compatible, targets WebAssembly
- **[pebbledb](https://github.com/KarpelesLab/pebbledb)** - Rust port of CockroachDB's Pebble LSM key-value storage engine

### Cloud & Infrastructure
Building blocks for cloud-native applications and distributed systems.

- **[fleet](https://github.com/KarpelesLab/fleet)** - Fleet cloud system
- **[clouddb](https://github.com/KarpelesLab/clouddb)** - Decentralized indexed database using LevelDB
- **[cloudhttp](https://github.com/KarpelesLab/cloudhttp)** - Easy SSL HTTP server for AWS, GCP, etc.
- **[cloudinfo](https://github.com/KarpelesLab/cloudinfo)** - Fetch info on current cloud environment

### Networking & Protocols
Low-level networking tools and protocol implementations.

- **[magictls](https://github.com/KarpelesLab/magictls)** - Auto PROXY/PROXYv2/TLS detection on TCP streams
- **[dns](https://github.com/KarpelesLab/dns)** / **[dnsbox](https://github.com/KarpelesLab/dnsbox)** - DNS message parsing/encoding and DNSSEC (Go / `no_std` Rust)
- **[pktkit](https://github.com/KarpelesLab/pktkit)** / **[pktkit-rs](https://github.com/KarpelesLab/pktkit-rs)** - Zero-copy packet toolkit for virtual network topologies — switches, NAT, virtual TCP/IP, WireGuard (Go / Rust)
- **[swnat](https://github.com/KarpelesLab/swnat)** - Userspace IPv4 NAT engine for TCP/UDP/ICMP with per-namespace connection tracking
- **[slirp](https://github.com/KarpelesLab/slirp)** - SLiRP networking stack in Go
- **[pppoeproxy](https://github.com/KarpelesLab/pppoeproxy)** - Simple PPPoE client/server proxy
- **[spotlib](https://github.com/KarpelesLab/spotlib)** / **[spotlib-rs](https://github.com/KarpelesLab/spotlib-rs)** - Spot end-to-end encrypted messaging protocol client (Go / Rust; also [Python](https://github.com/KarpelesLab/pyspotlib) and [Erlang](https://github.com/KarpelesLab/spoterl), wire format in [spotproto](https://github.com/KarpelesLab/spotproto))
- **[smartremote](https://github.com/KarpelesLab/smartremote)** - Transparent partial HTTP file access with caching and resume

### Cryptography & Security
Secure implementations for authentication, HSM, and post-quantum cryptography.

- **[hsm](https://github.com/KarpelesLab/hsm)** - Go support for Hardware Security Modules
- **[jwt](https://github.com/KarpelesLab/jwt)** - JWT tokens without external dependencies
- **[jwttool](https://github.com/KarpelesLab/jwttool)** - Command-line JWT generation tool
- **[mldsa](https://github.com/KarpelesLab/mldsa)** / **[slhdsa](https://github.com/KarpelesLab/slhdsa)** - Post-quantum signature schemes
- **[authenticode](https://github.com/KarpelesLab/authenticode)** - Pure-Go Authenticode signing for Windows PE files (no CGO)
- **[gosigner](https://github.com/KarpelesLab/gosigner)** - Remote Authenticode signing with a USB token over the Spot network
- **[lnp22](https://github.com/KarpelesLab/lnp22)** - Lattice-based NIZK proof framework (LNP22, CRYPTO 2022)
- **[anyhash](https://github.com/KarpelesLab/anyhash)** - 60 hash algorithms selected by name, with cloneable state
- **[tmpsecfile](https://github.com/KarpelesLab/tmpsecfile)** - Anonymous, encrypted-at-rest temporary files for Go
- **[tpmlib](https://github.com/KarpelesLab/tpmlib)** - TPM (Trusted Platform Module) support
- **[echeck](https://github.com/KarpelesLab/echeck)** - Intel SGX/TDX attestation checker (C library/CLI, Go and Rust): verifies the DCAP quote embedded in an X.509 certificate up to Intel's root CA, offline
- **[vpnet-verifier](https://github.com/KarpelesLab/vpnet-verifier)** - Checks offline (via the echeck crate) that every vp.net WireGuard server runs a reproducible vpnetd-sgx build inside Intel SGX
- **[ultimate2026](https://github.com/KarpelesLab/ultimate2026)** - Draft composite signature/KEM/key-agreement scheme over every serious 2026 algorithm (secure while any one survives); Python, Go and Rust (purecrypto) implementations ([site](https://karpeleslab.github.io/ultimate2026/))
- **[browser_rnd](https://github.com/KarpelesLab/browser_rnd)** - Identify the JS engine behind `Math.random()` output and predict its past and future values (IE6 to current Chrome/Firefox/Safari, Flutter, React Native), in Rust
- **[vncpasswd](https://github.com/KarpelesLab/vncpasswd)** - VNC password encryption/decryption

**Hardware security research**
- **[ledger_nano_x_pads](https://github.com/KarpelesLab/ledger_nano_x_pads)** - Interactive map of the Ledger Nano X board: test pads, traced nets, KiCad reconstruction ([view](https://karpeleslab.github.io/ledger_nano_x_pads/))
- **[ledger_nano_re](https://github.com/KarpelesLab/ledger_nano_re)** - Reverse engineering of the original Ledger Nano (ST23YT66): X-rays, die photos, bond-wire map, USB/HID notes
- **[ledger_nano_s_re](https://github.com/KarpelesLab/ledger_nano_s_re)** - Ledger Nano S hardware RE: board photos, BOM, KiCad reconstruction, secure-element pinout notes
- **[ledger_nano_splus_re](https://github.com/KarpelesLab/ledger_nano_splus_re)** - Ledger Nano S+ secure element identification (ST33K1M5) and ball map from photos and public certification documents
- **[ledger_flex_re](https://github.com/KarpelesLab/ledger_flex_re)** - Ledger Flex main board: X-rays, stitched microscope views, work-in-progress KiCad reconstruction
- **[ledger_implant_osint](https://github.com/KarpelesLab/ledger_implant_osint)** - Tracker of publicly reported hardware-wallet implant cases with archived sources ([site](https://karpeleslab.github.io/ledger_implant_osint/))
- **[signerscope](https://github.com/KarpelesLab/signerscope)** - Open-hardware bench detector for antenna implants in hardware wallets: the wallet sits in a TEM cell swept with RF and a notch reveals an implant (rev 0.2 prototype boards built Nov 2026, not yet validated; [site](https://www.signerscope.com/)); formerly ledger_implant_detector
- **[cverif-hww](https://github.com/KarpelesLab/cverif-hww)** - Proves published Trezor, OneKey and KeepKey firmware matches its published C source with cverif, incl. constant-time checks ([results](https://karpeleslab.github.io/cverif-hww/))

### Blockchain & Wallets
Multi-chain wallet infrastructure, signing, and cryptographic primitives.

- **[libwallet](https://github.com/KarpelesLab/libwallet)** - Multi-chain mobile wallet library with TSS — Ethereum, Bitcoin, Solana, Tron, NFTs
- **[lsdk](https://github.com/KarpelesLab/lsdk)** - Rust SDK, CLI and WebHID console for BOLOS hardware wallets: genuine check, apps/firmware, sideloading, EVM/BTC/Solana signing ([console](https://karpeleslab.github.io/lsdk/))
- **[wltemu](https://github.com/KarpelesLab/wltemu)** - Runs real Coldcard, Trezor and OneKey firmware on emulated boards (rsemu), natively or [in the browser](https://karpeleslab.github.io/wltemu/), with scripted scenarios and host-tool bridges
- **[btcwallet](https://github.com/KarpelesLab/btcwallet)** - Read-only inspector for legacy Berkeley DB bitcoin wallet.dat files (no libdb, never prints private keys)
- **[tsslib-rs](https://github.com/KarpelesLab/tsslib-rs)** - `no_std` threshold signatures: FROST (incl. secp256k1/Taproot), DKLs23 ECDSA, threshold ML-DSA
- **[outscript](https://github.com/KarpelesLab/outscript)** / **[outscript-rs](https://github.com/KarpelesLab/outscript-rs)** - Output scripts, addresses and transaction signing across many networks (Go / Rust)
- **[ethrpc](https://github.com/KarpelesLab/ethrpc)** / **[ethrpc-rs](https://github.com/KarpelesLab/ethrpc-rs)** - Ethereum JSON-RPC client (Go / Rust)
- **[rlp](https://github.com/KarpelesLab/rlp)** - Dependency-free Ethereum RLP encoding and decoding (Go)
- **[massalib](https://github.com/KarpelesLab/massalib)** - Massa blockchain library for Go: addresses, operation signing, node gRPC client
- **[erigon-seg](https://github.com/KarpelesLab/erigon-seg)** - Read, query, write and merge Erigon 3 seg state files
- **[secp256k1](https://github.com/KarpelesLab/secp256k1)** / **[edwards25519](https://github.com/KarpelesLab/edwards25519)** - Elliptic curve primitives
- **[base58](https://github.com/KarpelesLab/base58)** / **[bech32m](https://github.com/KarpelesLab/bech32m)** - Address encodings
- **[blindsig](https://github.com/KarpelesLab/blindsig)** - Blind signatures
- **[alltheseeds](https://github.com/KarpelesLab/alltheseeds)** - Browse every BIP39 seed phrase in order with its BTC/ETH addresses, all computed client-side ([site](https://karpeleslab.github.io/alltheseeds/))

### Tibane Labs
Wallets, hardware-wallet firmware and Solana programs from our sister org [Tibane Labs](https://github.com/TibaneLabs).

- **[TibaneApp](https://github.com/TibaneLabs/TibaneApp)** - Non-custodial multi-chain wallet for the Solana Seeker, built in Flutter on [libwallet](https://github.com/KarpelesLab/libwallet) (MPC keys, DEX swaps, dApp browser)
- **[clawdwallet](https://github.com/TibaneLabs/clawdwallet)** - Agent-side runtime for the ClawdWallet 2-of-3 TSS custody wallet on Solana, over [Spot](https://github.com/KarpelesLab/spotlib)
- **[catcard](https://github.com/TibaneLabs/catcard)** - Clean-room open-source Rust firmware for Coldcard hardware wallets (`no_std`, Cortex-M4F)
  - [catcard-sdk](https://github.com/TibaneLabs/catcard-sdk) (air-gapped signing over BBQr / BC-UR QR codes for web and Node.js) and [catcard-mgr](https://github.com/TibaneLabs/catcard-mgr) (web manager for CatCard or stock Coldcard over USB)
- **[coldcard-firmware-archive](https://github.com/TibaneLabs/coldcard-firmware-archive)** - Every officially signed Coldcard firmware, verified against Coinkite's SHA256 manifest
- **[chiefsplitter](https://github.com/TibaneLabs/chiefsplitter)** - Solana program for configurable fee splitting
- **[chiefstaker](https://github.com/TibaneLabs/chiefstaker)** - Solana program for staking SPL / Token-2022 tokens with time-weighted SOL rewards ([SDK](https://github.com/TibaneLabs/chiefstaker-sdk))
- **[chiefburner](https://github.com/TibaneLabs/chiefburner)** - Solana program that burns or closes unwanted tokens, NFTs and SNS domains in one instruction and returns the recovered rent, with an optional cranker fee
- **[chiefliquidity](https://github.com/TibaneLabs/chiefliquidity)** - Solana AMM + lending protocol where liquidation executes atomically inside the swap, no keepers
- **[das](https://github.com/TibaneLabs/das)** - Metaplex DAS with CockroachDB support and a Redis-free Yellowstone gRPC ingester
- **[cardano_secondfi_analysis](https://github.com/TibaneLabs/cardano_secondfi_analysis)** - Forensic analysis of the June 2026 SecondFi (formerly Yoroi) Cardano wallet drain: a predictable Ed25519 nonce in a third-party JS signer allowed key recovery from a single signature

### File Systems & Storage
Pure Go implementations for various file system and archive formats.

- **[squashfs](https://github.com/KarpelesLab/squashfs)** - SquashFS read/write implementation
- **[iso9660](https://github.com/KarpelesLab/iso9660)** - ISO9660 image reading and creation
- **[vfs](https://github.com/KarpelesLab/vfs)** - Virtual filesystem abstraction
- **[reflink](https://github.com/KarpelesLab/reflink)** - Copy-on-write file copy
- **[gobzip2](https://github.com/KarpelesLab/gobzip2)** - Pure Go bzip2 compression/decompression with parallel support
- **[gzscan](https://github.com/KarpelesLab/gzscan)** - Scanner for gzip files in disk images

### Media & Audio
Multimedia processing libraries — pure Rust and pure Go, no C dependencies where possible.

- **[OxideAV](https://github.com/OxideAV)** - Pure-Rust media transcoding and streaming — no C libraries, no FFI, every format implemented clean-room from the spec
  - 140+ crates: video (H.264/H.265/H.266, AV1, VP8/VP9, ProRes…), audio (AAC, Opus, FLAC, MP3, AC-3, DTS…), images (PNG, WebP, JPEG XL, AVIF, HEIF…), containers (MP4, Matroska, Ogg…), subtitles, and 3D/CAD (STL, OBJ, glTF, USDZ, FBX, IFC, STEP, VRML, X3D) with CPU and GPU scene renderers
  - The `oxideav` CLI and `oxideplay` player ship from [oxideav-workspace](https://github.com/OxideAV/oxideav-workspace); use crates individually or all at once via [oxideav-meta](https://github.com/OxideAV/oxideav-meta)
- **[avgo](https://github.com/KarpelesLab/avgo)** - AV library in Go
- **[ffprobe](https://github.com/KarpelesLab/ffprobe)** - FFprobe tools in Go
- **[hlsmaker](https://github.com/KarpelesLab/hlsmaker)** - HLS stream creation
- **[goavif](https://github.com/KarpelesLab/goavif)** - AVIF codec in pure Go (no CGO)
- **[gowebp](https://github.com/KarpelesLab/gowebp)** - Pure-Go WebP encoder (no CGO)
- **[static-opus](https://github.com/KarpelesLab/static-opus)** - Statically linked libopus for Go
- **[static-portaudio](https://github.com/KarpelesLab/static-portaudio)** - PortAudio static for Go
- **[gogd](https://github.com/KarpelesLab/gogd)** - PHP gd image operations in native Go (no cgo, no libgd)
- **[mblur](https://github.com/KarpelesLab/mblur)** - ImageMagick's motionBlur ported to Go
- **[nanami](https://github.com/KarpelesLab/nanami)** - Articulatory speech and singing synthesizer (simulated vocal tract, not neural) driven by LLM-friendly markup (research prototype)

### Data Formats & Parsing
Parsers and serializers for various data formats.

- **[pjson](https://github.com/KarpelesLab/pjson)** - Enhanced JSON with contexts and group resolution
- **[graphql](https://github.com/KarpelesLab/graphql)** - GraphQL query parser
- **[gopcre2](https://github.com/KarpelesLab/gopcre2)** - Pure Go PCRE2 (Perl-compatible regex), no CGO
- **[gomailparse](https://github.com/KarpelesLab/gomailparse)** - Streaming MIME email parser for Go
- **[ini](https://github.com/KarpelesLab/ini)** - Simple INI file handling
- **[csscolor](https://github.com/KarpelesLab/csscolor)** - CSS color parser
- **[tpl](https://github.com/KarpelesLab/tpl)** - Template engine for Go

### Internationalization & Localization
Tools for building multilingual applications.

- **[strftime](https://github.com/KarpelesLab/strftime)** - strftime with BCP 47 language tags
- **[strtotime](https://github.com/KarpelesLab/strtotime)** / **[strtotime-rs](https://github.com/KarpelesLab/strtotime-rs)** - PHP-compatible strtotime() (Go / `no_std` Rust)
- **[gotz](https://github.com/KarpelesLab/gotz)** / **[timezone-data-rs](https://github.com/KarpelesLab/timezone-data-rs)** - Raw IANA timezone data, embedded (Go / Rust)
- **[goicu](https://github.com/KarpelesLab/goicu)** - ICU-compatible transliteration and text break iteration for Go
- **[intlrs](https://github.com/KarpelesLab/intlrs)** - `no_std` ICU analog in Rust: normalization, collation, segmentation, bidi, IDNA, CLDR formatting
- **[lngdb](https://github.com/KarpelesLab/lngdb)** - Language database for Go
- **[countrydb](https://github.com/KarpelesLab/countrydb)** - Country database
- **[currencydb](https://github.com/KarpelesLab/currencydb)** - Currency database
- **[flagemoji](https://github.com/KarpelesLab/flagemoji)** - Flag emoji utilities
- **[ibanlib](https://github.com/KarpelesLab/ibanlib)** - IBAN parsing and generation

### Hardware Integration
Libraries for interacting with hardware devices.

- **[streamdeck](https://github.com/KarpelesLab/streamdeck)** - Elgato StreamDeck API
- **[pixoo64](https://github.com/KarpelesLab/pixoo64)** - Pixoo64 LED display library
- **[usbmagic](https://github.com/KarpelesLab/usbmagic)** - Library and CLI for programmable USB test instruments (Cynthion), with [FPGA gateware](https://github.com/KarpelesLab/usbmagic-gateware)
- **[visgrok](https://github.com/KarpelesLab/visgrok)** - Driver, recorder, protocol decoders and TUI/web UI for Sipeed SLogic logic analyzers (sigrok-compatible)
- **[scopecap](https://github.com/KarpelesLab/scopecap)** - Live microscope capture and multi-zoom mosaic stitching, with a pure-Rust ToupTek USB3 camera driver
- **[selecard](https://github.com/KarpelesLab/selecard)** - Reverse-engineered protocol and tool for the SeleCard III 426 MHz garage remote
- **[kwi](https://github.com/KarpelesLab/kwi)** - Unpack and repack LOADING.KWI firmware of Toyota/Lexus (Panasonic/Aisin AW) navigation head units
- **[odock](https://github.com/KarpelesLab/odock)** - Open-hardware USB-C deck (KiCad): 10 Gbps + DisplayPort, 140 W pass-through charging, SD, 2.5 GbE, RP2350 status LCD; USB4 planned (routing in progress)
- **[multivolt](https://github.com/KarpelesLab/multivolt)** - Open-hardware USB-C PD breadboard power supply (dual 1.2–5 V rails, OCP) and DIP level translator (KiCad, generated from Python)
- **[lightning_debug](https://github.com/KarpelesLab/lightning_debug)** - iCE40 FPGA carrier board for a Lightning breakout: sniff/emulate every Lightning pin, USB passthrough, FT2232H debug UART (KiCad; first boards brought up: an iPhone enumerates through it at 480 Mb/s, iBoot UART log captured)
- **[intel-dcapd](https://github.com/KarpelesLab/intel-dcapd)** - Intel DCAP daemon

### Frontend & Web
JavaScript/TypeScript libraries for web development.

- **[klbfw](https://github.com/KarpelesLab/klbfw)** - KLB framework module for frontend code (also in [Rust](https://github.com/KarpelesLab/klbfw-rs) and [Swift](https://github.com/KarpelesLab/swiftrest))
- **[fyvue](https://github.com/KarpelesLab/fyvue)** - Vue library for KLB systems
- **[react-klbfw-hooks](https://github.com/KarpelesLab/react-klbfw-hooks)** - React hooks for KLB framework
- **[react-autoruby](https://github.com/KarpelesLab/react-autoruby)** - Auto ruby tag generation for React
- **[i18next-klb-backend](https://github.com/KarpelesLab/i18next-klb-backend)** - i18next backend for KLB systems

### 3D & Apple USD
Tools for 3D content and Apple's Universal Scene Description format.

- **[usdpython](https://github.com/KarpelesLab/usdpython)** - Apple's usdzconvert and USD tools (our most starred Python repo!)

### Other Tools
Small utilities outside the main ecosystems.

- **[klbtoo](https://github.com/KarpelesLab/klbtoo)** - Gentoo overlay for KarpelesLab packages (purecrypto, rsurl, puressh as an OpenSSH replacement)
- **[makstat](https://github.com/KarpelesLab/makstat)** - macOS menu-bar system monitor and widget grouping processes by executable, with auto-kill rules
- **[btmalloc](https://github.com/KarpelesLab/btmalloc)** - Research C allocator that partitions the heap by allocation call site; LD_PRELOAD drop-in, benchmarked against jemalloc/mimalloc/tcmalloc/snmalloc
- **[x11bench](https://github.com/KarpelesLab/x11bench)** - 52 visual X11 rendering tests with PNG reference images for validating X11 client library rendering, against a real X server or Xvfb (C++)
- **[wtf555](https://github.com/KarpelesLab/wtf555)** - A triple-redundant, dual-clock, self-testing, fail-safe 555 timer in ~1100 lines of VHDL

### Go Utilities
General-purpose Go libraries and tools.

- **[goupd](https://github.com/KarpelesLab/goupd)** - Auto updater for Go applications
- **[uhash](https://github.com/KarpelesLab/uhash)** - Multi-algorithm hashing tool
- **[xuid](https://github.com/KarpelesLab/xuid)** / **[xuid-rs](https://github.com/KarpelesLab/xuid-rs)** - Type-prefixed, base32-encoded UUIDs (Go / Rust)
- **[ringbuf](https://github.com/KarpelesLab/ringbuf)** - Ring buffer with readers
- **[weak](https://github.com/KarpelesLab/weak)** - Weak reference map (Go 1.18+)
- **[textutil](https://github.com/KarpelesLab/textutil)** - Text processing (word wrapping, etc.)
- **[lambda](https://github.com/KarpelesLab/lambda)** - Lambda calculus: Church encodings, reduction and Tromp diagrams (text/SVG)
- **[typutil](https://github.com/KarpelesLab/typutil)** - Type conversion utilities
- **[rndstr](https://github.com/KarpelesLab/rndstr)** - Random string generation
- **[bgrun](https://github.com/KarpelesLab/bgrun)** - Background process runner with PTY support, attach/detach and terminal-screen export over a Unix socket
- **[replvar](https://github.com/KarpelesLab/replvar)** - `{{variable}}` replacement and expression evaluation in strings, with filters
- **[emitter](https://github.com/KarpelesLab/emitter)** - Thread-safe pub/sub event hub with context-aware delivery and lightweight triggers
- **[shutdown](https://github.com/KarpelesLab/shutdown)** - Signal handling and LIFO cleanup for graceful daemon shutdown
- **[idlock](https://github.com/KarpelesLab/idlock)** - Lock by key, with atomic multi-key locking
- **[ldcache](https://github.com/KarpelesLab/ldcache)** - Read, edit and write glibc `ld.so.cache` files
- **[qemuctl](https://github.com/KarpelesLab/qemuctl)** - Launch or attach to QEMU VMs and control them over QMP

---

## Technology Focus

Our 280+ repositories are predominantly written in:

- **Rust** - Where new development happens: a pure-Rust ecosystem spanning crypto, networking, a browser and JS engine, SQLite, a kernel and toolchain, AI inference, and the [OxideAV](https://github.com/OxideAV) media stack
- **Go** - Our established libraries for cloud infrastructure, networking, crypto, language runtimes and utilities, including [portablesql](https://github.com/portablesql); maintained, with new work moving to Rust
- **JavaScript/TypeScript** - Frontend frameworks and React/Vue components
- **C/C++** - Static library bindings and low-level tools
- **Python** - USD tools and analysis utilities

---

## Contributing

We welcome contributions! Each repository has its own contribution guidelines. Feel free to open issues or submit pull requests.

---

*Tokyo, Japan*
