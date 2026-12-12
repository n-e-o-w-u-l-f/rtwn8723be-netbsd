# rtwn8723be-netbsd

[English](README.md) · [Deutsch](README.de.md) · [Français](README.fr.md)

**Project version: 0.1.0**

Experimental native NetBSD driver development for the Realtek RTL8723BE PCIe
WLAN adapter, based on the Linux `rtlwifi/rtl8723be` reference implementation.

## Versioning

- **0.1.x** — experimental development, hardware bring-up, diagnostics and
  driver construction.
- **1.0.0** — first functional software release proven on the target HP
  TPN-W121.

Version 1.0 is a hardware-proven target milestone, not a source/API milestone.

## Current state

Version **0.1.0** remains experimental. F77 is the verified HP recovery
kernel; it is not evidence that the current source tree is a working WLAN
driver.

The genuine `bt_prepare` and complete `dm_init` callbacks are now bound.
The device owns persistent policy/DM history, immutable configured action
providers, accepted BTC work and serialized native I/O. All 54 lifecycle
callback slots are bound; absent genuine providers still reject admission
before PCI/MMIO effects. This structural count does not establish runnable
hardware. The corrected source has qualified 56 regression-script results,
a complete 49-unit native link and 336 selected RTL global definitions with
zero final undefined symbols. Its final independent proof passed all 4675
checks. See the [BTC/DM ownership checkpoint](docs/BT_DM_PROVIDER_OWNERSHIP_20261110.md).

The final native gate rebuilt the changed runtime object, verified the other
48 objects unchanged from an independently proved fresh private build, and
completed normal dependency generation and the full kernel relink. The earlier
kernel/map and evidence remain archived. The candidate remains uninstalled,
unbooted and BUILT_NOT_TESTREADY.

Historical registration/ownership checkpoint: The genuine register_ieee80211 callback now owns actual ifnet/net80211 registration and persistent RX/datapath backing. Native start/stop methods serialize lifecycle operations, preserve failed owners, drain old softints before hardware shutdown and retain IRQ resources for restart. The exact source passed 33 regression scripts, 18 owner and 13 IRQ behavioral mutations, all 48 native objects and a fresh full private HP kernel link. Missing genuine providers still reject attach before PCI/MMIO effects. See the [registration/ownership checkpoint](docs/NET80211_REGISTER_OWNER_20261110.md).

The native net80211 management/data TX consumer now implements explicit packet/node ownership, real software-CCMP preparation, ring-full retention and completion wakeup, key/context invalidation, and validated legacy rate/protection policy. That previous checkpoint passed 24 focused regressions, a fresh 48-object native HP build and an independently verified full private kernel link. Its kernel retains all 321 selected RTL global definitions, with zero final undefined symbols; no hardware WLAN result is claimed. See the [TX checkpoint](docs/NET80211_TX_CONSUMER_20261110.md) and [current status](STATUS.md).

The current private manifest selects 49 C units. The conservative
world-regdomain unit represents Linux's safe baseline: channels 1–11 are
active CCK/OFDM, 12–13 are passive CCK/OFDM, and channel 14 is passive
CCK-only. EFUSE channel-plan mapping and the country-IE notifier remain open.

The private kernel configuration and both native build tools validate the
same 49 distinct C units, including `rtwn8723be_dm.c`. Private RTL kernel
configurations exclude `i915drmkms` so that WLAN build checks run independently
of the graphics driver.

The 46th unit remains an unbound, resource-journaled pre-`RUNNING` recovery
owner. The 47th high-level BTC `get`/`set` policy and 48th atomic BTC-context
builder now participate in genuine native `bt_prepare`. The new 49th unit
implements the full frozen RTL8723BE DM initializer: DIG, rate adaptation,
EDCA, BB power saving, dynamic TX power, tracking initialization and ATC.
Cold construction happens once; warm initialization preserves fields that
the Linux initializer does not assign. Genuine coherent snapshot/action,
C2H, calibration and hardware-disable suppliers remain required; MP transport
activation and complete recovery/detach integration remain open.

Shadow H is the exact historical 47-unit private build at source checkout
`66fed5c6e732a373e4faa16f96b5742725c99d3b`; it does **not** cover the then-added
48th context unit or the current 49-unit selection. Its private configuration explicitly contains
`no i915drmkms*`; the private PCI manifest and rendered Makefile contain no
i915 input. All 47 selected objects are nonempty, the original PCI source
manifest stayed intact, and the separate kernel identifies as
`RTWN8723BE-NATIVE-SHADOW`. Its SHA-256 is
`390a3905b41463dee6b0395138ed406dee37051d6506a696c8f764fb0024ac38`.
The earlier 48-unit source at d96edb70 passed its own complete private kernel
link; see the [accepted prior gate](docs/HP_NATIVE_KERNEL_GATE_20261109.md)
and [receipt](docs/evidence/HP_NATIVE_KERNEL_GATE_20261109.json). The previous
TX source also passed its matching fresh 48-object build, full private kernel
link and independent source-selection/symbol proof. No candidate from either state was installed or
booted, and no i915 action occurred. The [native object history](docs/HP_NATIVE_OBJECT_CHECKPOINT_20261011.md),
[Shadow H record](docs/HP_NATIVE_SHADOW_H_20261011.md), and historical 46-unit
Shadow G result remain retained as source-specific evidence.

Remaining genuine snapshot/action/C2H/calibration/hardware-disable integration,
MP activation, complete recovery/detach ownership,
PCI/IRQ admission and physical WLAN acceptance remain open. An object build or portable C test is
not a functional driver release. Packaging in `.tgz`, `.tbz` and `.txz`
formats begins only after hardware acceptance.

## Target hardware

- HP TPN-W121
- NetBSD 11.0 amd64
- Intel Celeron N3060 / Braswell
- Realtek RTL8723BE PCIe WLAN
- PCI ID: `10ec:b723`
- Subsystem: `103c:81c1`
- PCI location: `pci2 dev 0 function 0`
- MMIO BAR: `0x18`, 64-bit, base `0x91200000`, size `0x4000`

## Safety boundary

F77 remains the fallback kernel with `i915drmkms` disabled. The observed F83
and F84 screen failures (black panel with backlight after early boot text) do
not yet establish a root cause. No i915 candidate may be activated before a
physical early serial trace exists; never boot F16.0.

`/netbsd` is not replaced by this project. Experimental kernels, if ever
accepted for a test, use separate `/netbsd.rtwn8723be-*` names.
