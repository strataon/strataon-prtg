# STRATAON PRTG Integration

Official PRTG integration resources for STRATAON devices.

This repository provides official PRTG OID Library files for monitoring STRATAON products through SNMP using PRTG Network Monitor.

## Supported Products

The current STRATAON PRTG integration includes support for:

- miniPLC
- smartPDU
- miniENV
- sentiaMAN
- sentiaPRO
- sentiaLOK

Support may vary according to product model and firmware version.

## Requirements

- PRTG Network Monitor
- SNMP enabled on the STRATAON device
- Network connectivity between the PRTG probe and the monitored device

## SNMP configuration

Select the same SNMP version on the device and in PRTG. STRATAON devices
support only one active version at a time. For SNMPv2c, use the device's
community string.

For SNMPv3, check the [minimum firmware for your model](https://github.com/strataon/strataon-mibs#snmpv3).
In [PRTG device settings](https://www.paessler.com/manuals/prtg/device_settings),
open **Credentials for SNMP Devices** and select **SNMP v3**.
Configure both authentication and encryption (`authPriv`) to match the device:

- Enter the SNMPv3 user name and authentication password.
- Select the authentication protocol (SHA-1 or SHA-256).
- Select the encryption protocol (AES-128 or AES-256) and enter the encryption key.

Use the existing OID library for polling. STRATAON devices do not send SNMPv3 traps.

## OID Library

The current PRTG OID Library is available at:

```text
oidlib/STRATAON-PRTG.oidlib
