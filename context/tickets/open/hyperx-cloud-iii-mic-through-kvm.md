# HyperX Cloud III mic dead through KVM switch

**Status:** open
**Created:** 2026-02-06 (approx; session date)
**Symptom owner:** human

## Symptom

HyperX Cloud III USB headset works fully on PS5 (plugged direct). Through the
KVM switch to the Windows desktop or Linux laptop:

- Playback: works, sounds good.
- Mic: shows up as selectable capture device on both OSes, but carries no
  voice (silence, not dropout).
- Workaround: unplug headset from KVM and plug direct — mic works. But then
  it's no longer switchable, defeating the purpose.

## Hardware facts (collected on this Linux box, 2026-02-06)

- `lsusb`: `03f0:03cc HP, Inc HyperX Cloud III`
- Enumerates fine through the KVM's hub path: `/sys/bus/usb/devices/1-1.4`,
  full speed (12 Mbps), USB 2.00, single configuration, 4 interfaces:
  - iface 0: AudioControl (volume/feature unit)
  - iface 1: AudioStreaming OUT (playback) — S16_LE / S24_3LE, 2ch,
    44.1/48/96 kHz, alt 1 & 2
  - iface 2: AudioStreaming IN (capture) — S16_LE / S24_3LE, 1ch MONO,
    44.1/48/96 kHz, alt 1 & 2
  - iface 3: (HID, presumably button/LED control)
- ALSA sees capture endpoint cleanly: `/proc/asound/III/stream0` shows
  `Capture: Interface 2, Endpoint 0x81 (1 IN) (SYNC)`, Status: Stop.
- So the capture interface **enumerates** through the KVM. Problem is
  runtime data flow, not descriptor visibility.

## History correction (2026-12-12, later session)

User clarified: the KVM workflow worked for ~a year with the **previous
headset** (~200 VCs). The Cloud III mic **never worked through the KVM**,
from day one. Direct plug always worked (PS5 + PCs).

→ Kernel-regression theory (Nov 13 7.2.14→7.3.4 bump) is DEAD. This is
Cloud III + KVM interaction, ticket's original hypothesis #1.

**Why Cloud III specifically:** it is a full-speed (12 Mbps) USB device
using two isochronous streams simultaneously (playback OUT + capture IN).
The KVM's 4-port hub (Dev 002) shares transaction translators between the
headset and its emulated HIDs (Dev 006/012). Full-speed iso IN gets
starved → mic arrives attenuated ~-20dB. The webcam through the same hub
works because it negotiates 480M (high-speed, no TT contention).

**Decomposition of today's failures:**
1. Physical: KVM path attenuates capture ~-20dB (kernel-level measured,
   not a PipeWire artifact)
2. Software: Flatpak Discord 1.0.173/1.0.174 receives literal silence
   (constant -68dBFS) while simultaneous capture of the same node has
   voice — independent app bug, unexplained

**Candidate fixes (in order):**
1. Powered USB hub between KVM and headset (TT isolation) — keeps workflow
2. 3.5mm analog + TRRS splitter per machine — guaranteed, mic bypasses USB
3. KVM with dedicated high-speed audio port (hardware replacement)

## Prior sessions (recovered from ~/.pi/agent/sessions, 2026-12 session)

Three sessions, one story. Same machine (darlene), same controller
(usb-0000:00:14.0). The Nov 15 "behind a hub" headset WAS through this KVM —
the KVM is the hub.

**2026-11-15 (~/Vaults session):** Mic dead in Discord after update.
- PipeWire node stuck in error: `suspended -> error (Start error: No space
  left on device)` = ALSA `-ENOSPC` on capture start.
- Diagnosis: headset at 12M full speed behind hub; full-speed isochronous
  bandwidth too small — playback gets in, capture can't.
- `modprobe -r snd_usb_audio` cleared node error state; capture then ran but
  peak ≈ 0.0003 (silence). User switched headsets; session ended
  "research later".

**2026-11-23 (~/Dotfiles session):** Same symptom on Windows AND Linux.
- Capture source existed (`mono-fallback`, s24le 1ch 48k), not muted.
- **Kernel-level capture WORKED**: user's direct `arecord`/`parecord` to
  ALSA device played back audibly (/tmp/mic-direct.wav).
- **PipeWire path streamed zeros**: pw-record from node name → peak
  19/32767, silent. (One earlier "failure" was a false negative — wrong
  node id, pactl vs wpctl numbering mismatch.)
- Agent wrote `~/.config/wireplumber/wireplumber.conf.d/51-hyperx-mic.conf`
  forcing `audio.format = "S16LE"`, `period-size 1024`, `disable-batch` —
  to shrink capture bandwidth.
- Final S24 vs S16 altset comparison (hw:2,0) was never reported back.
- Config was never `chezmoi add`-ed → **still unmanaged drift** (verified
  this session: not in `chezmoi managed`).

**Established facts across sessions:**

1. Mic works (PS5 direct, direct-plug to PCs).
2. Kernel/ALSA capture CAN work (Nov 23 audible playback) — but that was
   with headset moved off the hub path; unclear if through KVM.
3. PipeWire capture through KVM/hub path = zeros, or ENOSPC at start.
4. S16LE forced config never validated; device's S16 altset possibly broken.

## Revised diagnosis

Root-cause consistent: **full-speed USB hub path (the KVM) can't sustain
iso IN for this headset.** Direct-plug fixes it every time. Remaining
unknown: is it bandwidth arithmetic (fixed with S16LE low-bandwidth mode)
or the KVM hub dropping iso IN packets entirely (unfixable, swap path).

## Test session 2026-12-12 (findings)

Setup: headset through KVM (confirmed `lsusb -t`: Dev 013, 12M, behind 4p
hub Dev 002 with KVM HID emulation Dev 006/012 + webcam Dev 008).

1. Kernel `arecord` S24_3LE 48k mono through KVM: **runs, no ENOSPC**, but
   speech burst only ~1.1% fs RMS / 4.67% peak = **~20dB low**. (Direct
   plug Nov 23 was clearly audible.)
2. Kernel S16_LE: near-silence (0.37% peak) → **device's S16 altset broken**.
3. `amixer -c 3`: Mic Volume = max (18944/18944, 0dB) — not a gain issue.
4. Removed `51-hyperx-mic.conf` (S16LE-forcing) from
   `~/.config/wireplumber/wireplumber.conf.d/` → source back to native
   `s24le 1ch 48k`. Backup: `~/dotfiles-backup-wireplumber-51-hyperx-mic.conf`.
5. `pw-record --format s24 --rate 48000 --channels 1` (node NAME) through
   KVM: **captures real signal now** (burst 0.28% fs RMS) — was digital
   zeros before conf removal. Conf removal fixed PipeWire path; conf was
   forcing the broken S16 altset. (Nov 23 mystery solved: zeros were the
   S16 altset, not bandwidth.)
6. **Remaining problem: capture through KVM is heavily attenuated** even at
   kernel level with gain maxed — consistent with iso IN packet loss +
   interpolation, not a config issue.

## Next options (physical, in order)

1. Headset in a different USB port on the KVM8401B (non-HID/generic port).
2. Compare direct-plug S24 recording today to quantify (expect ~10x level).
3. Powered USB hub in KVM generic port.
4. Analog: 3.5mm + TRRS splitter per host.
5. Keep USB through KVM for playback only + separate mic? (defeats purpose)

## Headset hardware (from Amazon listing, 2026-02-06 session)

- HyperX Cloud III Black, mfr part **727A8AA** (ASIN B0C3BSZ56D, UPC
  197029008220), wired, HP Inc.
- Connectivity: USB-A dongle + USB-C adapter + USB-to-3.5mm cable; 3.5mm
  jack on the headset itself. 53mm drivers, 10mm mic, 64Ω, 2yr warranty.
- Implication: **analog fallback is viable** — 3.5mm cable with mic.
  TRRS plug needs a combo jack or TRRS splitter on each host, but frees
  playback+mic from the KVM USB path entirely. USB could stay in the KVM
  for volume/control or be unplugged.

## KVM hardware (from Amazon listing, 2026-02-06 session)

- Model: **DXchip KVM8401B** (ASIN B0D3Q3PQL3, part ZX-8401B001)
- 4-port HDMI KVM, wired remote control, 4 switch positions
- USB spec on listing is vague: 1 A / 12 V rating, "compatible with USB
  devices (keyboard, mouse, printer, scanner, USB camera)" — no mention of
  USB3 or audio support. Generic cheap KVM (DXchip001), 4.1★ (83 reviews).
- No dedicated-audio or USB3 port claims found in listing — consistent with
  a single shared USB 2.0 hub with HID emulation, hypothesis #2/#1.

## External evidence (web, 2026-02-06)

- level1techs forum (USB 2.0 on KVM and mics): USB audio devices plugged
  into KVM's keyboard/mouse (HID-emulated) port produce corrupted/garbled
  or silent audio; same devices work on the KVM's plain USB3 port. Wendell's
  take: HID ports expect driverless devices; normal audio usually OK but
  not always. → Try every USB port on the KVM8401B; if it has distinct
  keyboard/mouse vs generic ports, use generic ones.
- Multiple reports (superuser, reddit r/audio) of mic capture specifically
  failing through KVM while playback works — matches our symptom exactly.
- Tesmart FAQ: "no audio output" class problems common across budget KVMs;
  USB audio interfaces through KVM is a known pain point.

## Hypotheses (ranked)

1. **KVM mangles isochronous IN traffic.** Many KVMs pass control/bulk
   happily but break or starve iso IN endpoints (mic capture) while leaving
   iso OUT (playback) intact. Matches symptom exactly: playback fine, mic
   silent, device still listed.
2. **Full-speed bandwidth contention on the KVM's internal hub.** Headset at
   full speed shares the hub with emulated HID; 24-bit/96k alt setting may
   fail to stream even though it's selected, or the host picks an alt the
   KVM's hub can't sustain.
3. **Sample-rate/format mismatch.** Host app opens capture at a rate the
   device advertises but the KVM path garbles. Check: force 48 kHz 16-bit
   everywhere and retest.
4. **Mic gain/mute via HID iface 0 reset by KVM replug.** Less likely —
   direct plug into the same computers works without touching gain.

## Diagnostics to run

- [x] `lsusb -t` — headset 12M behind KVM hub (2026-12-12)
- [x] Kernel S24 vs S16 through KVM (2026-12-12): S24 runs but ~-20dB,
      S16 near-silence → S16 altset broken
- [x] PipeWire capture with conf removed: works, still low level
- [x] Mic gain check: maxed, not the issue
- [ ] User confirms talking timing in pt4.wav test + playback audibility
- [ ] Direct-plug A/B recording today (quantify KVM attenuation)
- [ ] Try each USB port on the KVM8401B — esp. non-HID/generic ports.
- [ ] Windows: `mmsys.cpl` level meter through KVM.

## Housekeeping

- [ ] `~/.config/wireplumber/wireplumber.conf.d/51-hyperx-mic.conf` is live
      but NOT in chezmoi source. Once validated, `chezmoi add` it
      (config-context workflow).
- [ ] Stray test files in repo root: `.mic-test.wav`, `.mic-test3.wav`,
      `.mic-test4.wav`, `.mic-test5.wav` — delete or move to /tmp when done.
- [ ] Nov 15 promised "web research" on HyperX + full-speed USB ENOSPC —
      partially covered by KVM research this session (level1techs/superuser).

## Likely outcomes

- Kernel capture through KVM works with S16LE + correct port → bandwidth
  fix; keep 51-hyperx-mic.conf, chezmoi add it.
- Kernel capture through KVM silent at any rate → KVM drops iso IN; options
  are a dedicated USB audio passthrough port, 3.5mm analog per host, or KVM
  replacement.

(superseeded by History correction above — KVM attenuation confirmed
physical; S16LE conf removed as harmful; Discord flatpak bug is separate)

## Resolution notes

(append findings + date as we go)
