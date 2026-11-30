# Changelog

## 1.0.0

First release.

- System info: OS, kernel, virtualization, CPU model, cores, AES-NI, RAM, swap, disk.
- CPU test with sysbench, or OpenSSL as a fallback.
- Sequential disk test with dd, random 4K test with fio when installed.
- Network download test against Hetzner, OVHcloud and Cloudflare test files.
