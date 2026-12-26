# CHERI subsection source notes (2026-12-26)

## Findings applied to the Japanese source and 12 existing translations

- CHERI capability width is twice the architecture’s native pointer width: 128 bits for 64-bit architectures and 64 bits for 32-bit architectures. CHERIoT therefore uses 32-bit addresses and 64-bit capabilities; the article no longer groups CHERIoT with 128-bit layouts.
- The validity tag is a separate, non-addressable bit associated with a capability. The diagram now distinguishes that tag from the capability payload and does not present a single universal field breakdown.
- Metadata fields, bounds compression, and tag implementation details vary by architecture and implementation. Fixed `18/18/28/64` widths were removed.
- Bounds and permission checks help prevent out-of-bounds accesses. The article no longer claims that CHERI makes all buffer overflows impossible or that a generic memory controller always clears the tag.

## Sources

- [CHERI C/C++ Programming Guide — CHERI capabilities](https://ctsrd-cheri.github.io/cheri-c-programming/background/cheri-capabilities.html): capability width, separate validity tag, architecture-dependent layout, and bounds compression.
- [CHERIoT Programmers Guide](https://cheriot.org/book/cheriot-programmers-guide.pdf): 32-bit addresses and 64-bit capabilities on CHERIoT; tag behavior.
- [CHERI ISA v9, University of Cambridge](https://www.cl.cam.ac.uk/techreports/UCAM-CL-TR-987.pdf): a CHERI Concentrate reference layout and note that Arm Morello uses a variant with different precision constants and encoding.

## Scope and limitation

This is a targeted AI fact-check of the CHERI subsection in the Japanese source and 12 available translations, not a fresh independent fact-check of every claim in the articles. No Thai translation exists in this bundle. Existing review entries retain `scopeIncomplete: true`; this pass does not represent a human or native-speaker sign-off.
