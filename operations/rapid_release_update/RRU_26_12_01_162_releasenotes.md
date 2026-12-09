# Release Notes - `Rapid-Update-sle15-sp6-162-26.12.01`

This document guides an administrator through the deploy of Rapid Release Update on `CSM-1.6.2`.

This page documents the changes introduced by this RRU, compared to the previous RRU version.

* [Kernel Version](#kernel-version)
* [CVE fixes](#cves-fixes)
* [Deploy steps](#deploy-steps)

## Kernel Version

`6.4.0-150600.23.146.1`

## CVEs Fixes

CVEs fixed which have NVD score > 9.

* `CVE-2026-64535` - Linux Kernel `nvmet-tcp` Data Digest Mismatch Use-After-Free
* `CVE-2026-68388` - Linux Kernel SMB Client `fallocate` Overlapping Range Skips Holes
* `CVE-2026-80561` - Linux Kernel `libceph decode_locker()` Bounds Validation Out-of-Bounds Read
* `CVE-2026-89650` - Linux Kernel Ceph MDS Map Export-Targets Bounds Check Out-of-Bounds Read
* `CVE-2026-93207` - Linux Kernel SUNRPC GSS Credential Decode Stale Data
* `CVE-2026-89637` - Linux Kernel SMB Client Malformed Secondary TRANSACT2 Use-After-Free
* `CVE-2026-89530` - Linux Kernel SUNRPC `svcrdma` Inline Reply Pull-Up Buffer Overflow
* `CVE-2026-74746` - Linux Kernel `Netfilter Flowtable` Partially Installed Flow Use-After-Free
* `CVE-2026-72318` - Linux Kernel SMB Client DFS Referral String Offset Out-of-Bounds Read
* `CVE-2026-80558` - Linux Kernel `libceph` Invalid `primary_temp` OSD Index Out-of-Bounds Access
* `CVE-2026-72065` - Linux Kernel MANA Unvalidated RX Packet Length
* `CVE-2026-89652` - Linux Kernel Ceph NFS Export Name Length Buffer Overflow
* `CVE-2026-64534` - Linux Kernel `nvmet-tcp` Digest Error `Refcount` Underflow

## Deploy Steps

See [Rapid Release Update (RRU) for CSM kernel CVE fixes](README.md#release-notes).
