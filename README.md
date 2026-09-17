# MOS iperf3

mos-iperf3 provides a **MOS plugin** that integrates `iperf3` into the MOS ecosystem.

---

## Overview

This repository contains the **MOS plugin implementation**, optional helper
functions, and configuration files (such as `settings.json`, if present).

iperf3 is a network throughput testing tool. The MOS plugin lets you start a server
(in a terminal session, so it runs for as long as the terminal stays open) and run bounded
client tests against a remote host, with the default port stored in `settings.json`.


### Binary Source

- iperf3: [https://github.com/esnet/iperf](https://github.com/esnet/iperf)

---

## Build & Automation

This repository includes **GitHub Actions workflows** used to build and package
the plugin and its associated components for MOS (amd64 and arm64).

The build process is fully automated and produces `.deb` artifacts that can be
installed through the MOS Hub.

---

## Licensing

The contents of this repository (plugin code, build scripts, configuration,
and automation) are licensed under **GPL-3.0**.

`iperf3` itself is licensed under its respective upstream license.

---

## Third-Party Software

This repository builds and packages third-party open-source software.
Refer to `THIRD_PARTY.md` for details.
