# Abdullah Almalki

**Systems & Interface Engineer** — من الهايبرفايزر إلى الواجهة.

I build complete systems, not prototypes: a GPU-passthrough workstation, a UEFI
hypervisor loader, reverse-engineered browser internals, shipped games, and
computer-vision pipelines. Every project below ran on real hardware or a real
build — with measured numbers, not promises.

---

## Selected systems

| | Project | What it does |
|---|---|---|
| 01 | **APEX-KVM** | Windows guest on KVM with an RTX 3060 passed to a physical DisplayPort. 12 GB hugepages, a consistent identity layer across boots, and a 240 Hz Rust reader over QMP. |
| 02 | **AlphaHV** | UEFI Type-1 hypervisor loader: VMCS setup, VMXON entry, EPT/MTF shadowing for PCI, EDID, NVMe and HID, isolated exit path. Tested build b41 on real hardware. |
| 03 | **Snap Voice Note** | Edge MV3 extension adding voice notes to Snapchat Web. Located the send path in webpack, built AAC-LC through WebCodecs with a hand-written MP4 muxer. Zero network calls. |
| 04 | **SnapRecon** | Automated recon harness for Snapchat Web internals — 60+ rounds on headless Edge, worker capture and protocol mapping. |
| 05 | **[Mosaic Piano](https://github.com/abdullahmalki93-arch/mosaic-piano)** | Fullscreen 16:9 mosaic piano. Ten songs from 25 processed samples, free mosaic mode, full Arabic shaping. One exe, no install, no internet. |
| 06 | **[Apex Arena](https://github.com/abdullahmalki93-arch/apex-arena)** | Browser FPS in Three.js: slide-hop movement, ledge climbing, three weapons with distinct recoil, endless waves. Runs by opening a single HTML file. |
| 07 | **Real-time Vision** | C++ pipeline splitting capture, inference and actuation, with TensorRT, DirectML and CUDA paths, tracking and smoothing, Arduino HID output. |
| 08 | **Photo Restoration** | CodeFormer + GFPGAN face restoration, YOLOv8-seg subject isolation, depth-based bokeh — a multi-layer blur that no filter matches. |

---

## Live repositories

- **[mosaic-piano](https://github.com/abdullahmalki93-arch/mosaic-piano)** — Python + pygame, 23 MB of samples, builds to a single exe. MIT.
- **[apex-arena](https://github.com/abdullahmalki93-arch/apex-arena)** — Three.js r137, one HTML file, no build step. MIT.

---

## Stack

`C` · `C++` · `Rust` · `x86-64 ASM` · `UEFI / VMX / EPT` · `QEMU / KVM / VFIO` · `JavaScript` · `Three.js / WebGL` · `Python` · `CUDA / TensorRT / DirectML` · `IDA / Ghidra / x64dbg`

---

**Open to full-time roles and focused contracts · remote · UTC+3**
`abdullahmalki93@gmail.com`