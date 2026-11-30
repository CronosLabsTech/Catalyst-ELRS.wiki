# Catalyst ELRS - Dual Brushless ESC & ExpressLRS Receiver

> <hr/>
>
> 🚧 **This manual is under construction**
> Catalyst ELRS is not yet shipping. Sections marked _TBD_ will be filled in
> before release. For the AFHDS 2A version of Catalyst, see the
> [Catalyst MK1 wiki](https://github.com/CronosLabsTech/Catalyst-MK1/wiki).
>
> <hr/>

## Table of Contents

- [Liability](#liability)
- [Functional Overview](#functional-overview)
  - [Specifications](#specifications)
- [Suppliers](#suppliers)
- [Quick Start](#quick-start)
- [Binding](#binding)
- [Receiver Configuration](#receiver-configuration)
- [AM32 Configuration](#am32-configuration)
- [Firmware Updates](#firmware-updates)
  - [Receiver firmware](#receiver-firmware)
  - [AM32 ESC firmware](#am32-esc-firmware)
- [LED Status Indicators](#led-status-indicators)
- [Failsafe](#failsafe)
- [Troubleshooting](#troubleshooting)
- [Acknowledgements](#acknowledgements)

## Liability

Catalyst is intended for use by individuals with working knowledge of robotics and electronics.
By using Catalyst, the user accepts full responsibility for proper use, installation, and maintenance.

The manufacturer and distributors are **not liable** for injuries, damages, or losses - direct or
indirect - resulting from use or misuse of this product, including property damage, personal injury,
or system failure.

Use of Catalyst is entirely **at the user's own risk**.

## Functional Overview

Catalyst ELRS combines two AM32-based brushless ESCs and a 2.4 GHz
[ExpressLRS](https://www.expresslrs.org/) receiver into a single compact board, designed for
combat robotics.

It carries the same dual-ESC design approach as [Catalyst MK1](https://github.com/CronosLabsTech/Catalyst-MK1/wiki),
with the AFHDS 2A receiver replaced by an ExpressLRS radio. That brings ExpressLRS binding,
telemetry, and the handset-side ExpressLRS Lua configuration menu to the Catalyst platform.

### Specifications

| | |
| --- | --- |
| **Radio protocol** | ExpressLRS 2.4 GHz |
| **Receiver MCU / radio** | ESP32-C3 + SX1281 |
| **ESCs** | 2x AM32 (AT32F421), preconfigured and user-configurable |
| **Telemetry** | Supported (required for the handset Lua menu) |
| **Input voltage** | _TBD_ |
| **Dimensions / weight** | _TBD_ |
| **PWM outputs** | _TBD_ |
| **Recommended robot weight** | _TBD_ |

## Suppliers

_TBD - Catalyst ELRS is not yet available for purchase._

Interested in carrying Catalyst? Please reach out at cronoslabstech@gmail.com for vendor inquiries.

## Quick Start

_TBD_

## Binding

Catalyst ELRS binds like any other ExpressLRS receiver. See the
[ExpressLRS binding documentation](https://www.expresslrs.org/quick-start/binding/) for the
general procedure.

_Catalyst-specific details TBD._

## Receiver Configuration

Receiver settings are exposed through the ExpressLRS Lua script on the handset.

> ⚠️ The receiver's settings only appear in the handset menu when **telemetry is enabled**. With
> telemetry off, the handset cannot read the receiver's parameters and the entries will be missing.

## AM32 Configuration

Both ESCs run [AM32](https://am32.ca/) and are configurable through the AM32 web configurator over
the receiver's serial passthrough.

_Catalyst ELRS default configuration TBD._ For general AM32 configuration guidance, the
[Catalyst MK1 AM32 Configuration section](https://github.com/CronosLabsTech/Catalyst-MK1/wiki#am32-configuration)
applies to the same ESC design.

## Firmware Updates

### Receiver firmware

The ExpressLRS receiver can be updated over WiFi or UART using the standard ExpressLRS tooling.

_Catalyst-specific target and procedure TBD._

### AM32 ESC firmware

The ESCs are updated with the same AM32 tool used to configure them.

_TBD_

## LED Status Indicators

_TBD_

## Failsafe

_TBD_

## Troubleshooting

_TBD_

## Acknowledgements

Catalyst ELRS builds on two open-source projects:

- [ExpressLRS](https://github.com/ExpressLRS/ExpressLRS) - the radio link
- [AM32](https://github.com/am32-firmware/AM32) - the ESC firmware
