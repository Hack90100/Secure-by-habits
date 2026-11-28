# Procedure 3 — Level 3: building the compartmentalized lab

**Time:** several sessions over a week or two.
**Hardware:** a machine on the Qubes OS [Hardware Compatibility List](https://www.qubes-os.org/hcl/) —
generous RAM (32 GB comfortable) and a large SSD.
**Philosophy:** everything below uses placeholder names. Generate YOUR OWN
random names on paper, keep the mapping offline, and never publish the
mapping. Renaming hides names; it is not a security control by itself — the
control is the isolation each qube enforces.

All qube names below are illustrative (`vm-a7k2` etc.). Substitute yours.

## Phase 1 — Base system (day 1)

1. Back up anything important from the machine's current life. Then wipe it:
   this machine becomes single-purpose.
2. Install Qubes OS from a **verified** ISO: check the digest against a
   source you obtained independently of the download page (a signed mirror,
   a different network path). Download-time consistency is not authenticity,
   but skip this check only if you accept supply-chain risk consciously.
3. During setup: enable LUKS full-disk encryption with a strong passphrase.
   Enable Secure Boot if the board supports it.
4. First boot: run all template updates fully (`dnf update` in each
   template) before building anything on top. An updated base is the floor.

## Phase 2 — Network architecture (day 1–2)

```
sys-net → sys-firewall → [work qubes]
sys-net → sys-firewall → sys-vpn-b3x → [profiling-sensitive qubes]
sys-net → sys-firewall → sys-whonix-gw → [anonymous workstations]
sys-net → sys-usb → [devices only]
offline: vm-notes-a7k2, vm-admin-x4q9 (netvm = none)
```

1. Keep `sys-net` and `sys-firewall` minimal: they touch the outside world,
   so nothing personal should ever run in them.
2. Add a VPN qube for everyday privacy, and Whonix gateway/workstation
   templates for the Tor compartment. Tor goes in its **own** chain; the
   last tunnel before the internet decides the IP the destination sees —
   see docs/04-level-3-advanced.md, section 5.
3. Verify the chain visually whenever unsure:
   `qvm-ls --network`

## Phase 3 — Work qubes (day 2–3)

For each life-compartment (personal admin, work, finance, pseudonymous),
create a dedicated AppVM on a **dedicated clone** of the template:

```shell
qvm-clone fedora-40 tpl-work-9f2c
# install the work browser and tools in tpl-work-9f2c, then shut it down,
qvm-sync-appmenus tpl-work-9f2c
qvm-create --class AppVM --template tpl-work-9f2c --label blue vm-work-9f2c
```

Rules baked into the design:

- Banking never happens in the qube that does casual browsing.
- Documents from other people open only in disposables:
  `qvm-prefs vm-work-9f2c default_dispvm ""` — untrusted files get their own
  throwaway qube, destroyed after reading.
- The notes qube never gets a network:

```shell
qvm-prefs vm-notes-a7k2 netvm ""
qvm-prefs vm-notes-a7k2 netvm        # must print nothing — verify, don't assume
```

## Phase 4 — USB hardening (day 3)

1. USB devices pass only through `sys-usb`. Keyboard input to dom0 is
   denied by input-policy; check the ordering of your deny rules:
   `sudo grep -rn 'qubes.Input' /etc/qubes/policy.d/`
2. Before attaching any USB device, check what it claims to be, in
   `sys-usb`:

```shell
for i in /sys/bus/usb/devices/*:*; do
  d=${i%:*}
  [ "$(cat $d/idVendor 2>/dev/null)" = <vendor-id> ] &&
    echo "$i class=$(cat $i/bInterfaceClass)"
done
```

   Classes `02`/`0a` (communication/serial) are expected for a serial-style
   device. **Class `03` (HID = keyboard) on an unexpected device: stop.**
   A device that can type can run commands inside whatever qube receives it.

## Phase 5 — Offline AI compartment (day 4, the pull-and-lock pattern)

Local models without exposing the lab:

```shell
# 1. temporarily give the download dvm a network
qvm-prefs dvm-model-b1e7 netvm sys-firewall
# 2. inside dvm-model-b1e7:
ollama serve > /tmp/ollama.log 2>&1 &
ollama pull <model>
du -sh ~/.ollama                 # note the size for the private volume
pkill ollama
# 3. lock it down again — never skip this
qvm-shutdown --wait dvm-model-b1e7
qvm-prefs dvm-model-b1e7 netvm ""
qvm-prefs dvm-model-b1e7 netvm   # must print nothing
```

Give the receiving offline qube enough private volume and RAM:

```shell
qvm-volume extend vm-ai-c3d8:private 60GiB
qvm-prefs vm-ai-c3d8 memory 16000
qvm-prefs vm-ai-c3d8 maxmem 0
qvm-prefs vm-ai-c3d8 vcpus 4
```

Daily check afterwards, inside the offline qube:
`ping -c2 -W2 1.1.1.1` **must fail**.

## Phase 6 — Backups and maintenance (day 5, then forever)

1. `qvm-prefs <qube> include_in_backups False` only for qubes you truly
   want excluded; everything else is in scope for Qubes' encrypted backups.
2. Keep one backup target offline and one off-site, same 3-2-1 rule as
   Level 2.
3. After a fresh release of anything critical (templates, firmware,
   hypervisor updates), wait briefly and watch community reports before
   rolling it into every qube — delayed adoption is cheap insurance against
   poisoned updates.
4. Write your daily checks on paper or in an offline qube: running qubes,
   offline status, pool usage. Suspicion is a feature: investigate anything
   unexpected instead of explaining it away.

## Verification checklist

- [ ] Every compartment has its own template and qube
- [ ] Notes/admin qubes print nothing for `netvm`
- [ ] Input policy deny rules precede any allows
- [ ] Every USB class was checked before its first attach
- [ ] AI compartment passed the fail-required ping test
- [ ] Encrypted backup exists and one restore succeeded
- [ ] Your real qube-name mapping exists only offline
