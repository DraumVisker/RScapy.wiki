# Learning RScapy: a practical handbook

Build a packet, inspect its fields, and compare it with a saved capture. All examples below run offline. RScapy is a Rust framework with an embedded Rhai editor, not a Python Scapy interpreter. The 1.0 release candidate still has partial protocol and API coverage.

## Start here

New to packet analysis? Follow the [eight-chapter packet course](https://github.com/DraumVisker/RScapy/wiki/Packet-Course) from installation through a final offline lab. Each chapter includes a result you can check. For individual tasks, use the [cookbook](https://github.com/DraumVisker/RScapy/wiki/Cookbook).

1. [Install with Cargo](https://github.com/DraumVisker/RScapy/wiki/RSCAPY-HANDBOOK#install-and-run) and check `rscapy --version`.
2. [Build your first packet](https://github.com/DraumVisker/RScapy/wiki/Cookbook#build-and-inspect) in the Dracula workspace or use the terminal example below.
3. [Read a capture](https://github.com/DraumVisker/RScapy/wiki/RSCAPY-HANDBOOK#read-and-write-captures) and [draw the relationships](https://github.com/DraumVisker/RScapy/wiki/VISUALIZATION).
4. [Use the Rust SDK](https://github.com/DraumVisker/RScapy/wiki/RSCAPY-HANDBOOK#use-the-rust-sdk) or [implement a protocol](https://github.com/DraumVisker/RScapy/wiki/PROTOCOL-DEVELOPMENT).
5. [Define a fixed header and load a registry profile](https://github.com/DraumVisker/RScapy/wiki/PROTOCOL-DEVELOPMENT#atomic-extensions-and-profiles).

## First packet, no capture device required

```sh
rscapy script-eval 'let pkt = (IP("192.0.2.1", "192.0.2.2") / UDP(49152, 9000) / Raw("Hello")).build(); pkt.graph()'
```

Find IPv4 at offset 0, UDP at 20 and Raw at 28. The payload adds five bytes for a total of 33. If you see `command not found`, check the [installation instructions](https://github.com/DraumVisker/RScapy/wiki/RSCAPY-HANDBOOK#install-and-run).

## Choose a path

| I want to… | Read next |
| --- | --- |
| Learn the editor, shell and workbench | [User guide](https://github.com/DraumVisker/RScapy/wiki/USER-GUIDE) · [Keyboard shortcuts](https://github.com/DraumVisker/RScapy/wiki/KEYBOARD-SHORTCUTS) |
| Edit fields and check wire bytes | [Cookbook](https://github.com/DraumVisker/RScapy/wiki/Cookbook) · [Packet lifecycle](https://github.com/DraumVisker/RScapy/wiki/PACKET-LIFECYCLE) |
| Understand capture modes | [AsyncSniffer](https://github.com/DraumVisker/RScapy/wiki/ASYNC-SNIFFER) · [Dashboard](https://github.com/DraumVisker/RScapy/wiki/LIVE-DASHBOARD) |
| Inspect Wi-Fi frames | [Offline 802.11 walkthrough](https://github.com/DraumVisker/RScapy/wiki/RSCAPY-HANDBOOK#inspect-wi-fi-offline) |
| Look up a method | [Scripting reference](https://github.com/DraumVisker/RScapy/wiki/COMMANDS) · [CLI reference](https://github.com/DraumVisker/RScapy/wiki/README#cli-command-index) |
| Migrate from Scapy | [Compatibility](https://github.com/DraumVisker/RScapy/wiki/SCAPY-COMPATIBILITY) · [Feature status](https://github.com/DraumVisker/RScapy/wiki/FEATURES) |
| Debug a problem | [Troubleshooting](https://github.com/DraumVisker/RScapy/wiki/RSCAPY-HANDBOOK#troubleshooting-and-safety) |
| Contribute | [Contribution guide](https://github.com/DraumVisker/RScapy/wiki/CONTRIBUTING) · [Quality gates](https://github.com/DraumVisker/RScapy/wiki/QUALITY-GATES) · [Security](https://github.com/DraumVisker/RScapy/wiki/SECURITY) |

Use the current command reference to check availability. Older architecture notes and milestone reports document earlier versions, not promises about the current release.
