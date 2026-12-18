# ADR 0004: Minimum Android version

Status: accepted, 16 November 2026

## Decision

- Support Android 7.0 (API 24) and later. This is the floor set by React Native and Expo SDK 58; use
  Expo's default `minSdkVersion`.
- Performance baseline: a 2 GB RAM phone on Android 10–11 (Go edition). The 4-second cold-start
  target is measured on this device.

## Why

Farmers' phones are mostly low-cost devices. Memory, not the Android version, is the main risk:
slow start, the app being killed while the camera is open, and large photos.

## Follow-up

Collect phone model and Android version from 20–30 pilot farmers during expert recruitment and
revisit if the baseline is wrong.
