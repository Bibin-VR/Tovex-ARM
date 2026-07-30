<div align="center">

# TØVEX · ARM

**Operations, engineered.**

Industrial data-logger platform for Mitsubishi PLC lines.

</div>

---

Tovex-ARM turns a Raspberry Pi into the data spine of a production line. It reads
every item off a Mitsubishi PLC over SLMP, builds the batch report, delivers it to
the office, and shows the line live on a shop-floor screen — all configured from a
single console, with nothing to edit by hand.

## What it does

**Reads the PLC.** Polls the machine's trigger bits in real time and decodes each
item — weights, counts, statuses, barcodes — directly from the D-registers.

**Builds the report.** Every batch becomes a production PDF with your company
header, your columns, and your summary statistics. Delivery to a Windows share is
automatic, and queued safely if the office PC is offline — so a report is never
lost and never sent twice.

**Shows the line.** A full-screen kiosk terminal for the shop floor: live values,
the register map decoding in real time, and running pass/reject counts.

**Configures itself.** One console covers the whole machine — PLC address, register
map, report layout, networking, delivery, real-time kernel, and boot priorities.
Change a value in one place and the entire system follows.

## Built for the factory floor

| | |
|---|---|
| **Real-time** | PREEMPT_RT kernel. The collector runs at real-time priority on its own isolated CPU core and is protected from the OOM killer, so nothing on the box can starve data collection. |
| **Unattended** | Designed to run for months: self-healing services, power-cut recovery, store-and-forward delivery, and durable journals. |
| **Deterministic** | The PLC segment is a dead-end network that can never hijack the machine's default route. |
| **Safe to update** | System upgrades wait out package locks and pin the real-time kernel, so an update cannot break a running line. |
| **Locked down** | The settings console is password-protected. The read-only kiosk display is not, so an unattended screen never sits at a login box. |

## Status

In production at **Sai Samarth Engineering, Goa**, on check-weigher and VTD lines.

Successor to the earlier `plc-checkweigher` system, generalized so that every field
— registers, report columns, headers, network, priorities — is configurable rather
than compiled in.

---

<div align="center">

**[tovex.cc](https://tovex.cc)** · Goa, India · contact@tovex.cc

<sub>Tovex-ARM is proprietary. This repository is an overview; the source is not public.</sub>

</div>
