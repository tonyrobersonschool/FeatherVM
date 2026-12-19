# QEMU, SPICE, and VirtFS — baseline status

This status is based on static inspection of the supplied Feather VM archive. It is not a claim that a QEMU WASM build or browser integration test passed.

| Area | Baseline finding | Required work |
|---|---|---|
| QEMU VM lifecycle | `src/workers/qemu-worker.js` rejects `START_VM`; the active VM remains on v86. | Instantiate QEMU in the worker and connect lifecycle, display, input, block devices, and shutdown. |
| QEMU command bridge | `src/workers/qemu-cli-worker.js` runs the bundled executable separately and headlessly. | Preserve this diagnostic bridge while integrating a real VM runtime. |
| VirtFS | QEMU source includes an Emscripten 9p host shim, but no browser folder export or Emscripten FS mount is wired to the guest. | Stage a selected directory into Emscripten FS before launch, attach `-virtfs`, verify guest 9p mounting, then implement write-back/export. |
| SPICE | Build script defaults to `ENABLE_SPICE=0`; a matching Emscripten-built `spice-server` and browser transport/client are absent. | Cross-build spice-server plus compatible dependencies; add a browser-reachable transport and compatible SPICE client/display path. |
| TPM 2.0 | No in-process TPM backend is connected to the QEMU WASM runtime. | Build and connect a compatible TPM backend in the same WASM runtime; do not report TPM as available before tests pass. |

## Verification boundary

- Static source inspection: performed on the supplied archive.
- QEMU WASM build: not performed; the reviewed environment lacked the required Emscripten/Meson/container toolchain.
- Browser boot test: not performed.
- VirtFS guest read/write test: not performed.
- SPICE client connection test: not performed.
- TPM 2.0 guest test: not performed.

Do not replace the existing QEMU WASM binary with an unbuilt artifact, and do not label any item above operational until its corresponding end-to-end test has passed.
