# BlueCAT BB architecture and app compatibility

## Product requirement

BlueCAT BB is a general-purpose radio bridge. RepeaterBook Connect is one supported client. Third-party applications must be able to use the public interface without a RepeaterBook account, subscription, proprietary authorization handshake or required RepeaterBook app. Existing open-source licensing and attribution remain in place.

The wireless design uses BLE to the phone/tablet/computer and Bluetooth Classic SPP to the radio. Preserve D74/D75 support while separately qualifying D750. Wi-Fi is not required. USB-C supplies power and provides a programming/service connection; a USB data bridge to apps is a separate future feature, not implemented by the current BLE firmware.

## Preserve the existing B.B. Link interface

| Interface | UUID | App operation |
| --- | --- | --- |
| Advertised service | 00000001-ba2a-46c9-ae49-01b0961f68bb | Discover by service UUID |
| App to bridge | 00000002-ba2a-46c9-ae49-01b0961f68bb | Write Without Response |
| Bridge to app | 00000003-ba2a-46c9-ae49-01b0961f68bb | Subscribe to notifications |

Keep the UUIDs, characteristic properties, KISS framing/escaping, existing adapter-management commands and raw radio byte path compatible. Applications should discover by service UUID rather than require the retail product name. A name change must not be required to use the protocol. Do not claim universal compatibility: apps must support this BLE interface and the intended radio protocol. Bluetooth Classic-only, audio and proprietary BLE apps do not automatically become compatible.

The present product target is one controlling client at a time. Do not promise concurrent CAT and packet clients sharing a radio. They can conflict over TNC state and interleave commands. Configuration and operating apps should release their connections before another client takes over.

## Two supported workflows

| Workflow | Expected behavior | Current implementation |
| --- | --- | --- |
| Packet/KISS | Carry KISS traffic for compatible packet applications; optionally manage radio TNC setup | Existing bridge and automatic setup code are retained; third-party app regression testing is pending |
| Raw CAT / VFO | Carry model-specific serial commands and replies without automatic packet setup | Set Allow Radio Control OFF; raw ASCII CAT ends in CR; buffer fragmented replies through CR |

Allow Radio Control is the inherited setting name for automatic packet/KISS setup, not a permission gate for all CAT commands. With it ON, the current firmware can query/change TNC state on BLE connection and attempt restoration on disconnect. With it OFF, a client is responsible for the radio state it needs. Turning it OFF does not itself exit an already active KISS session.

The current setting is persistent and shared across apps. Documentation and the configuration UI must explain this so switching from a packet app to a CAT app does not appear broken. Clean DevKitC preferences default it OFF. Packet users may need to enable it or configure the radio manually.

A clearer per-session mode selection or separate CAT endpoint can be considered later. Those are proposals, not implemented changes. If added, preserve the legacy interface and behavior for existing clients; do not silently reinterpret legacy traffic.

## Reliability and qualification

- Subscribe before sending, distinguish BLE connection from radio connection, and require a radio round-trip before declaring a CAT session ready. See [connection sequence](repeaterbook-connect.md).
- Adapter management replies are binary KISS-framed data; CAT replies are a byte stream. BLE notifications are not message boundaries.
- The current bridge can drop raw writes while queued adapter commands are being processed. Clients must sequence setup and radio commands; this limitation needs improvement before promising lossless general-purpose serial service.
- Preserve existing model-specific limitations. D750 discovery, authenticated pairing and reconnect after leaving Pairing Mode are separate acceptance checks. v0.7.9 pairing changes do not prove reconnect.
- Test RepeaterBook CAT and at least one representative third-party KISS client on supported radio models. Verify mode switching, radio settings restoration, app handoff and power-cycle recovery. Actual packet transmission requires a separately authorized radio test.
- Keep USB firmware programming and its board identification safeguards. Existing DevKitC builds deliberately disable BLE firmware writes; protocol compatibility does not require enabling retail hardware update images.

## Current change boundary

This document records product requirements. The devkitc-r2 source change only adds upstream v0.7.9 authenticated/encrypted SPP initiation and identification. No new endpoint, session-mode negotiation, USB app transport or simultaneous-client support has been implemented. The built r2 binary remains unchanged by this documentation update.
