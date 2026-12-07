# CampardsOS

> Amidst the oppressive ecosystems of Windows and macOS, CampardsOS strives to be an operating system even broader and freer than Linux.

**CampardsOS** is an independent x86-64 UEFI operating system project built from the ground up. Rejecting the closed walls, forced telemetry, and artificial restrictions imposed by corporate tech giants, it is engineered purely around raw hardware capability and absolute user freedom.

## Why CampardsOS? — Breaking Free from Closed Ecosystems

Modern mainstream operating systems have forgotten who owns the machine:

* **Windows** burdens your hardware with decades of legacy bloat, background telemetry, forced updates, and sluggish resource overhead.
* **macOS** locks users inside a tightly policed walled garden—dictating what software you can run, stripping away deep system control, and tying performance to proprietary hardware.

**CampardsOS is a truly Open OS.** There are no locked bootloaders, no hidden corporate backdoors, and no patronizing restrictions telling you what you are "allowed" to do with your own computer. Every layer—from the bare-metal bootloader to the GUI compositor—is open, inspectable, and completely under your command.

## 5 Core Pillars

1. **Relentless Optimization:** Stripping away legacy baggage and redundant abstraction layers—leveraging dirty-rectangle rendering, zero-copy memory paths, and fast `SYSCALL` interfaces to squeeze every drop of performance out of the hardware.
2. **Extreme Power Efficiency:** Designed with a tickless kernel architecture, deep CPU C/P-state power gating, and zero-FPS idle compositing to rival Apple Silicon-class efficiency even on x86 hardware.
3. **Uncompromising Hardware Security:** Enforcing strict hardware-level isolation from the kernel floor up—including `W^X` memory policies, `SMEP`/`SMAP`, kernel page-table isolation, and process sandboxing—without sacrificing user control.
4. **Absolute Authority to the User:** The OS never polices, tracks, or overrides its owner. Full root authority, kernel-level visibility, and total system customization belong unconditionally to the user.
5. **A Hybrid GUI Fusing macOS & Windows:** Combining the fluid translucency, refined typography, and clean aesthetics of macOS with the productive window snapping, taskbar multitasking, and power-user workflows of Windows.

## Jump In & Hack On It

You don't need to be a kernel wizard to mess around with CampardsOS. Break things, experiment, mod the GUI, tweak the scheduler, test wild ideas in QEMU, or point out what's broken—every experiment is welcome here.

* **Try crazy ideas:** Want to test a wild UI tweak, a weird driver idea, a new test case, or a performance experiment? Fork it, break it, and see what happens.
* **Report bugs & rough edges:** Early prototypes have plenty of rough edges. Spotting a crash, a build quirk, or an awkward behavior is huge help.
* **Share suggestions & design thoughts:** Have ideas for features, workflows, security, power savings, or hybrid GUI details? Drop them in and shape where this goes.

## How to Run

1. Install **Visual Studio Code (VS Code)**.
2. Install **QEMU** (make sure `qemu-system-x86_64` and OVMF/UEFI firmware paths are available on your system).
3. Extract `CampardsOS` onto your **Desktop** (`Desktop\CampardsOS`).
4. Open **Command Prompt (`cmd`)** inside the `CampardsOS` folder.
5. Since the build flow is set up in a `make`-style workflow, run:
   ```cmd
   make run
