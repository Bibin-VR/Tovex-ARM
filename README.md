<div align="center">

# TØVEX · ARM

**Operations, engineered.**

A fully configurable industrial data-logger platform for Raspberry Pi + Mitsubishi PLC lines.

</div>

---

Tovex-ARM turns a Raspberry Pi into the data spine of a production line. It reads every
item off a Mitsubishi PLC over SLMP, builds the batch report, delivers it to the office,
and shows the line live on a shop-floor screen — with every field configurable from one
browser-based console, nothing to edit by hand.

## What's configurable, all from the GUI

| Area | You control |
|---|---|
| **PDF format** | Company, address, report title, footers, columns, statistics |
| **PLC connection** | IP, port, comm type, plus the dedicated static IP for the PLC subnet |
| **Registers** | Every field's device, word count, and format; report columns; the fresh-start bit |
| **WiFi / internet** | Scan, pick, connect — for report delivery and updates |
| **SMB delivery** | Windows share host, share name, and credentials |
| **Test run** | End-to-end proof: connect → acquire → build a PDF → deliver, showing the acquired values |
| **Real-time kernel** | PREEMPT_RT install and CPU isolation — opt-in, no forced reboot |
| **Updates** | A safe `apt` upgrade that waits out package locks and holds the real-time kernel, so an update can't break a running line |
| **Recheck & summary** | Re-verify every setting and print a status summary |

Every setting lives in one config file — the single source of truth. The GUI edits it,
the background managers act on it, and the PLC reader and report renderer read from it.

## Built for the factory floor

| | |
|---|---|
| **Real-time** | PREEMPT_RT kernel; the collector runs at real-time priority on its own isolated CPU core, protected from the OOM killer — nothing on the box can starve data collection |
| **Unattended** | Designed to run for months. Self-healing services, power-cut recovery, store-and-forward delivery, durable journals |
| **Deterministic** | The PLC segment is a dead-end network that can never hijack the machine's default route |
| **Safe to update** | System upgrades wait out package locks and pin the real-time kernel, so an update can't break a running line |
| **Locked down** | The settings console is password-protected; the read-only kiosk display is not, so an unattended screen never sits at a login box |

## Status

In production at **Sai Samarth Engineering, Goa**, on check-weigher and VTD lines.

Successor to the earlier `plc-checkweigher` system — same proven PLC and reporting core,
now generic and configurable rather than compiled in.

---

<div align="center">

**[tovex.cc](https://tovex.cc)** · Goa, India · contact@tovex.cc

<sub>Tovex-ARM is proprietary. This repository is an overview; the source is not public.</sub>

</div>
