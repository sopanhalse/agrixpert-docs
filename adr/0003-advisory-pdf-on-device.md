# ADR 0003: Advisory PDF is generated on the phone

Status: accepted, 16 November 2026

## Context

Java PDF libraries (OpenPDF, OpenHTMLtoPDF/PDFBox) do not shape Devanagari correctly, so Hindi
advisories would render broken. A server-side fix needs headless Chromium (for example in Lambda).
None of the 13 acceptance criteria require a PDF.

## Decision

- Generate the PDF on the device with `expo-print` (Android's WebView renders Devanagari correctly)
  from an HTML template, and share it with `expo-sharing`.
- No server endpoint: `GET /advisories/{id}/pdf` is removed from the API.
- The PDF shows advisory ID, version, issue date and time, and expert name, so it can be traced to
  the immutable issued advisory.
- Built at the end of M5 if time allows, otherwise in v1.1.
