# aurora-j313-kernel

The [Aurora](https://aurorasilicon.org) Linux kernel for one MacBook Air M1
(J313) on Fedora Asahi Remix 44, built as an RPM by GitHub Actions so the Mac
doesn't spend hours compiling it.

It follows Aurora's own Fedora kernel package
([fedora-aurora](https://github.com/aurora-silicon/fedora-aurora),
`packages/kernel-aurora`): same kernel commit, same config, plus:

- `patches/0001`: Force Click deep press becomes a right click.
- `patches/0002`: the deep press is detected while the firmware clicks,
  and, as on macOS, the deep press and easing off it each click, played
  without a mode switch; the J313's actuator refuses host-controlled mode,
  which Aurora's driver needed for all of it. Strengths are the driver's
  defaults (`haptic_deep_strength` etc. to change them).
- `config/j313.config`: `APPLE_SEP` etc. stay modules so `/etc/modprobe.d`
  options (Touch ID identity, `xart_guard`) keep applying.
- No `aura` (Fedora's m1n1 stays the Stage 2) and no `aurora-userpages`.

The BCM4378 Wi-Fi fix this repo used to carry (#926) went into Aurora as
[linux#1078](https://github.com/aurora-silicon/linux/pull/1078).

Since Aurora 7.3.0-41 the kernel needs Aurora's `avd-fw` (video decoder
firmware). `aurora-kernel-update` adds it and Aurora's VA-API driver
`libva-v4l2-request-avd` (no more green video in Chromium and Electron) to
the `aurora-mesa` repository's `includepkgs` and installs them from there.

Speakers: since 2026-12-07 this Mac runs Aurora's speaker stack
(`speakerguardd-v2`, `aurora-audio`, `aurora-speaker-upgrade`, and Aurora's
PipeWire, all from the `aurora-mesa` repository's `includepkgs`). It uses
the J313's own tuning from Apple's macOS 27.2 restore image (AID4; it does
not select by speaker ID, so Fedora's m1n1 is enough). Aurora's kernel gives
the speaker interlock to speakerguardd v2 by default, which refuses Fedora's
`speakersafetyd`. If speakersafetyd ever runs them again
(`aurora-speaker-stack select speakersafetyd`), `aurora-kernel-update`
installs `tools/speakersafetyd-interlock.conf`, a drop-in that selects its
interface before each start; while speakerguardd v2 is installed it
removes that drop-in.

## What runs daily

1. **Track**: when Aurora's `kernel-aurora` package moves to a new commit or
   release, copy its config into `aurora/` and pin it in `upstream.json`.
   If Aurora changed the packaging itself, open an issue.
2. **Watch PRs**: open an issue when an upstream PR in
   `patches/upstream-prs.json` is merged, closed, or changes.
3. **Check patches** against the pinned commit, with git only:
   applies → carried; reverse applies → already upstream, left out and
   reported; neither → issue, no build.
4. **Build** (`ubuntu-24.04-arm`, Fedora 44 container, about 3 hours) when
   any build input changed, then **release** the RPM with `SHA256SUMS`.

Issues get an AI read from Gemini when the `GEMINI_API_KEY` secret is set
(free tier, `gemini-3.8-flash` unless the `GEMINI_MODEL` variable says
otherwise). It only explains and proposes; nothing applies its output. For
a fix, assign the issue to Copilot and review its pull request.

## On the Mac

```sh
aurora-kernel-update --check     # anything new?
pkexec aurora-kernel-update      # install it and make it the default
```

The package installs like Fedora's kernel (`kernel-install`, dracut, GRUB
entry, device trees in `/boot/dtb-<version>`). The
`12-aurora-dtb-pin.install` hook keeps `/boot/dtb`, which m1n1 boots every
kernel with, on an Aurora device tree even when the stock kernel updates.
Two packaged versions are kept; older local builds and the stock kernel
stay in the GRUB menu until removed by hand.

What still keeps this repo going: the force-click patch, the modular
`APPLE_SEP` (Touch ID identity via modprobe options), and Aurora's package
requiring `aura`, which this Mac doesn't run.
