# Feather VM — QEMU / SPICE / VirtFS work branch

This branch is the integration workspace for the Feather VM project.

## Source baseline

The full application baseline is supplied in the uploaded archive `Feather-VM-SPICE-VirtFS-blocker-fixes(1).zip`. It contains the `browser-vm/` application, bundled v64 runtime, QEMU WebAssembly executable, QEMU source tree, firmware, and experimental QEMU integration code.

**Import status:** the GitHub branch was created successfully, but the GitHub connector available in this session does not provide a bulk repository/archive upload operation. The complete 56 MB archive (12,657 entries) has therefore not yet been imported into this branch. This repository must not be treated as a runnable application until that source import is completed.

## Integration priorities

1. Import the complete `browser-vm/` source tree without dropping required assets, licenses, or the QEMU source.
2. Connect the QEMU WASM runtime to the Feather VM lifecycle, display, input, and storage paths.
3. Implement browser-directory staging into Emscripten FS and a real guest VirtFS/9p mount.
4. Build a matching Emscripten SPICE server stack and provide a browser-reachable transport/client path.
5. Keep TPM 2.0 explicitly unavailable until an in-process TPM backend is built and connected.
6. Run reproducible build, command capability, guest boot, file-sharing, and SPICE connection tests before marking features operational.

## Current evidence

The supplied baseline explicitly reports that its QEMU worker rejects VM startup, its QEMU CLI worker is a separate headless experiment, VirtFS has no browser-folder-to-guest integration, and SPICE is disabled unless a matching Emscripten-built dependency stack is present. These are the starting blockers, not completed features.

See [QEMU / SPICE / VirtFS import notes](QEMU-SPICE-VIRTFS-STATUS.md).
