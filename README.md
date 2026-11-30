<p align="center">
  <img src="docs/social-preview.png" alt="vps-bench: a Linux VPS benchmark script that tests CPU, disk and network speed" width="760">
</p>

<h1 align="center">vps-bench: Linux VPS benchmark script</h1>

<p align="center">
  Test the CPU, disk and network speed of any Linux VPS or dedicated server with one command.<br>
  Plain Bash you can read in five minutes. No root required. Nothing is uploaded.
</p>

<p align="center">
  <a href="LICENSE"><img alt="MIT License" src="https://img.shields.io/badge/license-MIT-1463ff"></a>
  <img alt="Shell: Bash" src="https://img.shields.io/badge/shell-bash-0a1630">
  <img alt="Platform: Linux" src="https://img.shields.io/badge/platform-linux-0f2550">
  <a href="https://pikosystem.github.io/vps-bench/"><img alt="Website" src="https://img.shields.io/badge/docs-pikosystem.github.io-9cc0ff"></a>
</p>

---

## Quick start

Download the script, read it, then run it:

```bash
curl -fsSLO https://raw.githubusercontent.com/PikoSystem/vps-bench/main/vps-bench.sh
less vps-bench.sh
bash vps-bench.sh
```

Or run it directly:

```bash
curl -fsSL https://raw.githubusercontent.com/PikoSystem/vps-bench/main/vps-bench.sh | bash
```

A full run takes about two minutes.

## What it measures

| Test | How | Notes |
|---|---|---|
| System info | `/proc`, `os-release`, `systemd-detect-virt`, `df` | OS, kernel, virtualization type, CPU model, cores, AES-NI, RAM, swap, disk |
| CPU | `sysbench cpu` (1 thread and all threads) | Falls back to `openssl speed` (SHA-256, AES-256-GCM) when sysbench is missing |
| Disk, sequential | `dd` with `conv=fdatasync` | Read test runs only as root, after dropping the page cache |
| Disk, random 4K | `fio`, 50/50 read/write, iodepth 64, direct I/O | Runs only when fio is installed |
| Network | `curl` download of public test files | Hetzner (Falkenstein, Nuremberg, Helsinki, Ashburn), OVHcloud (Roubaix) and the nearest Cloudflare edge. IPv4. Time-limited per file; failed rows show the reason |

For the most complete results, install the optional tools first:

```bash
# Debian / Ubuntu
sudo apt install -y sysbench fio
# RHEL / AlmaLinux / Rocky (EPEL)
sudo dnf install -y epel-release && sudo dnf install -y sysbench fio
```

## Options

```text
--skip-cpu         Skip the CPU test
--skip-disk        Skip the disk test
--skip-net         Skip the network download test
--disk-size MB     Size of the sequential disk test file (default: 1024)
--net-seconds N    Time limit per network download (default: 10)
--dir PATH         Directory for the disk test file (default: current directory)
-h, --help         Show help
-v, --version      Show the version
```

Example: test a mounted volume with a 2 GB file and skip the network test:

```bash
bash vps-bench.sh --dir /mnt/volume --disk-size 2048 --skip-net
```

## Privacy and safety

- The script never uploads results or system data. The only network traffic is downloading public test files from the providers listed above.
- The disk test writes one temporary file in the test directory and deletes it on exit, even after Ctrl+C.
- It checks free space before writing and skips the disk test if there is not enough.
- Benchmarks put real load on the server. On shared hosting, ask your provider before running them.

## Reading the results

A single run is a snapshot. Neighbours on the same host, time of day and network routes all change the numbers. Run it a few times at different hours before you compare providers, and compare the same test with the same options.

## How it compares

[YABS](https://github.com/masonr/yet-another-bench-script) and [bench.sh](https://github.com/teddysun/across) are well-known scripts that do more, such as Geekbench and iperf3 tests. vps-bench is smaller on purpose: one Bash file with no binaries to download, so you can audit it before you run it.

## Requirements

Linux with Bash 4+, coreutils and curl. sysbench, fio and openssl are optional.

## Contributing

Bug reports and pull requests are welcome. Please run [ShellCheck](https://www.shellcheck.net/) on your change before opening a pull request.

## License

[MIT](LICENSE). Maintained by [PikoSystem](https://github.com/PikoSystem), the team behind [PikoServer](https://pikoserver.com) VPS hosting.
