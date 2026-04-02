# M5Stack IR Proxy for ESPHome

ESPHome IR + BLE proxy configurations for M5Stack devices, using the [ir_rf_proxy](https://esphome.io/components/ir_rf_proxy/) component.

## Supported Devices

| Device | Chip | IR TX Pin | IR RX Pin | Board |
|--------|------|-----------|-----------|-------|
| [M5Stack ATOM Lite](https://docs.m5stack.com/en/atom/atom_lite) | ESP32-PICO | GPIO12 (built-in) | GPIO32 (Grove) | `m5stack-atom` |
| [M5Stack AtomS3 Lite](https://docs.m5stack.com/en/atom/atoms3) | ESP32-S3 | GPIO4 (built-in) | GPIO2 (Grove) | `m5stack-atoms3` |
| [M5Stack NanoC6](https://docs.m5stack.com/en/core/M5NanoC6) | ESP32-C6 | GPIO3 (built-in) | GPIO2 (Grove) | `esp32-c6-devkitm-1` |

## Hardware Notes

All three devices have a **built-in IR transmitter LED** but **no built-in IR receiver**. To use the receive functionality, connect an external IR receiver module (e.g. TSOP38238 or M5Stack IR Unit) to the Grove port.

The IR receiver signal pin should be connected to the Grove data pin listed in the table above.

## Project Structure

```
common.yaml                       — Shared config: IR proxy, BLE proxy, API, OTA, buttons
m5stack-atom-ir/
  m5stack-atom-ir.yaml            — Device config: board + pin substitutions
  m5stack-atom-ir.factory.yaml    — Factory firmware: provisioning + dashboard import
m5stack-atoms3-ir/
  ...
m5stack-nanoc6-ir/
  ...
```

## Usage

### Flashing via ESPHome Dashboard

Use the device YAML directly (e.g. `m5stack-atom-ir/m5stack-atom-ir.yaml`).

### Factory Firmware

The `.factory.yaml` files add first-time provisioning (BLE + serial improv) and `dashboard_import` for Home Assistant adoption. Flash these for devices that need to be set up without an ESPHome dashboard.
