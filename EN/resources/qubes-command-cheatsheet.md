
- Daily checks
```Shell
qvm-prefs notes-personal netvm          # must print nothing
qvm-prefs notes-work netvm              # must print nothing
qvm-prefs ai-local netvm                # must print nothing
qvm-prefs dvm-ai netvm                  # nothing, except while pulling a model
qvm-ls --running                       # unexpected qubes running?
qvm-pool info vm-pool                  # pool under 80%?
```

-  Overview and status
```Shell
qvm-ls                                              # all qubes
qvm-ls --running                                    # only running qubes
qvm-ls --paused                                     # paused qubes (e.g. preloaded disposables)
qvm-ls --network                                    # network tree (who uses which netvm)
qvm-ls --fields NAME,CLASS,TEMPLATE,NETVM,LABEL     # compact table
qvm-ls --fields NAME,STATE,TEMPLATE | grep -i disp # list disposables
qvm-ls --fields NAME,DISK                           # disk usage per qube
sudo xentop                                         # live RAM/CPU per qube (check), quit with q
```

- Qube settings
```Shell
qvm-prefs <qube>                    # show all settings
qvm-prefs <qube> netvm              # show network qube (empty = offline)
qvm-prefs <qube> netvm ""           # make the qube offline
qvm-prefs <qube> netvm sys-firewall # give it a network
qvm-prefs <qube> template           # show its template
qvm-prefs <qube> memory 16000       # start memory (MB)
qvm-prefs <qube> maxmem 0           # 0 = fixed memory, no balancing
qvm-prefs <qube> maxmem 8000        # upper limit for balancing
qvm-prefs <qube> vcpus 4            # number of CPUs
qvm-prefs <qube> default_dispvm ""  # no disposable for opening links
qvm-prefs <qube> include_in_backups False
qubes-prefs default_dispvm          # system default disposable template
```

- Start, stop, run
```Shell
qvm-start <qube>
qvm-shutdown --wait <qube>
qvm-shutdown --wait <qube1> <qube2>
qvm-kill <qube>                     # force stop (paused or frozen qubes)
qvm-run <qube> xterm                # open a terminal in the qube
qvm-run <qube> '<command>'          # run a command in a qube
```

- Create, clone, remove
```Shell
qvm-create --class AppVM --template <template> --label green <name>
qvm-clone <template> <new-template>
qvm-remove <qube>                   # delete (only if nothing uses it)
qvm-kill dispNNNN                   # stop a temporary disposable
qvm-destroy dispNNNN                # remove a leftover disposable (check first)
```

- Disk and storage
```Shell
qvm-pool info vm-pool                       # total and used pool space
sudo lvs                                    # alternative: see the Data% column
df -h /                                     # NOTE: shows only dom0's 20G root volume
qvm-volume info <qube>:private              # size and usage of the home volume
qvm-volume extend <qube>:private 170GiB     # new TOTAL size (can't be reduced)
qvm-volume extend <template>:root 30GiB     # template root volume, template off
numfmt --to=iec 182536110080                # bytes to readable (170G)
```

- Move files between qubes
```Shell
qvm-copy <file>                     # asks which qube receives it
qvm-move <file>                     # same, but deletes the original
ls ~/QubesIncoming/<source-qube>/   # where received files land
rm -rf ~/QubesIncoming/*            # clean up after installing
```

- Templates, apps and menus
```Shell
# 👑 after installing a program in a template (template shut down):
qvm-sync-appmenus <template>
qvm-appmenus --get-available <template> | grep -i <app>
qvm-appmenus --update --force <qube>
qvm-appmenus --get-whitelist <qube>
```

- Update and install
```Shell
# 🧩 inside a template
sudo dnf install <package>
sudo dnf remove <package>
sudo shutdown -h now
```

- Preload disposables at boot
```Shell
qvm-features dom0 preload-dispvm-max          # the dom0 value wins
qvm-features default-dvm preload-dispvm-max
qvm-features dom0 preload-dispvm-max 0        # 0 = off
qvm-features default-dvm preload-dispvm-max 0
qvm-features default-dvm                      # all features of the template
```


- Battery checks
```Shell
# Charge and state of every battery
for b in /sys/class/power_supply/BAT*; do echo "$b: $(cat $b/capacity)% $(cat $b/status)"; done

# Battery health (current full capacity vs. design capacity)
for b in /sys/class/power_supply/BAT*; do f=$(cat $b/energy_full 2>/dev/null || cat $b/charge_full); d=$(cat $b/energy_full_design 2>/dev/null || cat $b/charge_full_design); echo "$b health: $((100*f/d))%"; done

# Charge cycles (not every laptop reports this)
cat /sys/class/power_supply/BAT*/cycle_count

# Detailed report if upower is installed (check)
upower -i $(upower -e | grep -i bat)

# Is the charger plugged in?
cat /sys/class/power_supply/A*/online
```

- Allocate memory example with ai local.
```Shell
# 👑 settings
qvm-volume extend dvm-ai:private 60GiB
qvm-prefs ai-local memory 16000
qvm-prefs ai-local maxmem 0
qvm-prefs ai-local vcpus 4
qvm-prefs ai-local netvm ""

# 👑 add a model: network on, pull, then lock again
qvm-prefs dvm-ai netvm sys-firewall
#   🧩 in dvm-ai:
ollama serve > /tmp/ollama.log 2>&1 &
ollama pull llama3.1:8b
ollama pull qwen2.5-coder:7b
ollama list
du -sh ~/.ollama
pkill ollama
#   👑 afterwards:
qvm-shutdown --wait dvm-ai
qvm-prefs dvm-ai netvm ""
qvm-prefs dvm-ai netvm                      # must print nothing

# 👑 daily use
qvm-shutdown --wait dvm-ai
qvm-start ai-local
qvm-run ai-local xterm

# 🧩 in ai-local
ollama serve > /tmp/ollama.log 2>&1 &
ollama list
ollama run llama3.1:8b
ollama ps                                   # what is loaded, RAM use
ping -c2 -W2 1.1.1.1                        # must FAIL
```

- USB devices.
```Shell
qvm-device usb list                 # or: qvm-usb list on older versions (check)
qvm-device usb attach <qube> sys-usb:<id>
qvm-device usb detach <qube> sys-usb:<id>
qvm-device block list               # USB drives
```

- Check USB the status in sys-usb.
```Shell
sudo lsusb -v -d 046d:c548 2>/dev/null | grep -E 'bInterfaceClass|bInterfaceProtocol'
```
