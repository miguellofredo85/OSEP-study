## 1. Foundations: Kiosks, Thin Clients, and "Living Off the Land"

Interactive kiosks and thin clients (physical like Wyse or virtual like Citrix) lock down a mainstream OS behind a restrictive interface to reduce abuse while still connecting to internal networks or back-end services. Because aftermarket kiosk veneers often sit on top of standard OS components, misconfigurations and helper dialogs frequently leak more capability than intended.

In OSEP-style assessments, you rarely have Kali tools or compilers on the target, so you rely on **living off the land**—repurposing native binaries, scripts, and UI subsystems (similar to GTFOBins/LOLBAS). In the lab, physical access is simulated with **TigerVNC** (`xtigervncviewer`, password `lab`), using full-screen mode (`*` menu -> Full screen) so keystrokes and shortcuts go to the kiosk rather than your host.

---

## 2. Kiosk Enumeration & Escaping the Browser Sandbox

### Interface, Shortcut, and URI Probing

* **UI & input checks**: Test context menus (right-click), modifier/mouse combos, and window-manager shortcuts; verify whether the browser is the only running app.


* **Address bar & internal pages**: Probe `file:///` paths (for example, stripping `index.html` from `file:///var/www/localhost/index.html` to test directory listings) and `about:` keywords (`about:config`, `about:preferences`), noting whether they error or render blank.


* **Protocol handlers**: Blocked schemes (`chrome://`, `ftp://`, `mailto:`, `smb://`) dead-end, whereas an allowed scheme like `irc://` can invoke Firefox's **Launch Application** dialog. Always keep *"Remember my choice for..."* unchecked so you can switch targets later.



### Argument-Passing Quirks & Profile Breakout

When Firefox launches a helper for `irc://myhost`, it passes the URI as the first argument (e.g., `dunstify irc://myhost`), which causes binaries like `/bin/bash` to fail unless a wrapper neutralizes or consumes the argument. Launching **Firefox itself** with a profile argument (`irc://myhost -P "haxor"`) opens the Profile Manager, lets you create an unrestricted profile (`haxor`), and exposes menus/developer tools missing from the kiosk profile.

### Read-Only Enumeration Without a Terminal

Even without a terminal emulator or file manager, you can still inspect key files over `file:///`:

* `/etc/passwd` to identify valid login accounts and shared home directories (e.g., `root`, `operator`, `guest`).


* `/proc/version` to gauge kernel age and direct kernel-exploit feasibility.


* Home directories (such as checking for SSH keys) and available binaries under `/bin`, `/usr/bin`, `/sbin`, `/usr/sbin`, and `/opt`.



---

## 3. Command Execution & Building a Pseudo-Terminal (`gtkdialog`)

### Writing Files & Handling Input Quirks

Deprecated **Scratchpad** (in an unlocked Firefox profile) can write plain-text files when you switch the save filter from *JavaScript Files* to *All Files*, though it can leave files with `600` permissions that you must `chmod` afterward. Also watch for UI input quirks—such as `<` being mangled into `>`—which you can work around by copying `<` from an existing HTML file.

### Turning `gtkdialog` Into a Working Shell

Without `gcc`, `g++`, or terminal emulators, `/usr/bin/gtkdialog -f <file>` turns XML-like markup into executable `<action>` triggers. If the VTE terminal widget is unavailable (`libvte` missing), you can simulate a shell by binding:

* An `<entry>` (`<variable>CMDTORUN</variable>`) for command input.


* An `<edit>` (`<variable>CMDOUTPUT</variable>`, `<input file>/tmp/termout.txt</input>`) for scrollable, copyable output.


* A `<button>` whose `<action>` runs the command into `/tmp/termout.txt` and then calls `refresh:CMDOUTPUT`.



---

## 4. Privilege Escalation & Root TTY Takeover (Porteus Case Study)

### Why Standard Checks Can Stall

SUID searches (`find / -perm -u=s -exec ls -al {} +`) and kernel checks may turn up no exploitable flaws or lack debugging/build tooling. Auditing `ps aux` shifts focus to privileged daemons and display components—specifically `openbox` running as `root`.

### Symlink + `openbox --replace` Write Primitive

Restarting the window manager (`openbox --replace`) tears down and recreates the X session while preserving post-boot changes. If the kiosk refresh routine rebuilds `/home/guest/.mozilla/firefox/<profile>/bookmarks.html`, backing up the profile directory and symlinking `<profile>` to a privileged directory (such as `/usr/bin` or `/etc/cron.hourly`) can cause a privileged write of `bookmarks.html`.

* You can `chmod` and overwrite `bookmarks.html`, though directory permissions prevent renaming it.


* `/etc/profile.d/*.sh` fails without `.sh`, and `/etc/cron.d` enforces strict ownership checks, making `/etc/cron.hourly` attractive in the lab for non-root-owned scripts.


* Staging a local copy of `/bin/busybox`, having `/etc/cron.hourly/bookmarks.html` set `root:root` and `+s` at the top of the hour, and invoking `/home/guest/busybox sh <script>` gives repeatable root execution.



### Re-Enabling TTYs & Reclaiming VNC as `root`

If VT switching is disabled (`DontVTSwitch` in `/etc/X11/xorg.conf.d/10-xorg.conf`), you can copy it to a temp file, adjust permissions for editing, comment out `DontVTSwitch`, copy it back with `644` permissions, and restart `openbox`. Next, add an autologin `agetty` line for `tty3` in `/etc/inittab` (restoring `600` permissions), reload with `/sbin/init q`, and restart `x11vnc -rawfb vt3` so reconnecting lands on a root TTY.

---

## 5. Windows Kiosk Breakout Mechanics

Windows kiosks share the same escape surface whenever path inputs, dialogs, or hotkeys aren't tightly constrained:

* **Paths & URIs**: Environment variables (`%APPDATA%`, `%COMSPEC%`, `%WINDIR%`), UNC paths (`\\127.0.0.1\C$\...`), `shell:` shortcuts (`shell:System`, `shell:Downloads`), and `file:///`.


* **Dialogs & shortcuts**: Search/help links, drag-and-drop onto binaries, Print-dialog file browsers, context-menu shortcuts, and lock-screen/Task Manager keys.


* **Allow/blocklist friction**: Copying and renaming binaries can bypass naive filename/path/hash blacklists, whereas writable allowlisted targets can be abused if permissions allow.



---

## Complete Exercise Walkthroughs

### Section 1: Kiosk Enumeration

1. **Additional OS & system info**: Read `file:///etc/passwd` (login shells and shared homes), `file:///proc/version` (kernel build), directory listings under `file:///` (e.g., `/opt`, `/etc`, `/usr/bin`), and home-directory artifacts.


2. **Firefox `about:` & address-bar probing**: Test `about:support`, `about:buildconfig`, `about:plugins`, `about:memory`, `about:networking`, and `file:///` directories. Document which pages are blanked/filtered versus which leak paths, versions, or handler behavior.



### Section 2: Command Execution

1. **Filesystem browsing**: Use **Other Locations** -> **Computer** in the Launch Application picker to map `/bin`, `/usr/bin`, `/sbin`, `/usr/sbin`, `/opt`, and writable paths (`/tmp`, `/home/guest`), noting the absence of compilers and terminal emulators.


2. **Useful helper binaries**:
* `/usr/bin/firefox` (`-P "haxor"`): escapes the locked profile.


* `/usr/bin/gtkdialog` (`-f <file>`): GUI-driven command execution.


* `/bin/busybox`: fallback Unix applets.


* `/usr/bin/dunstify`: confirms external execution and URI-argument passing.




3. **Extra Mile (write without Scratchpad)**: In the unlocked browser's Web Developer Console, test whether any privileged/extension API can write files; if content scripts are sandboxed, fall back to a helper binary, URI handler, or existing editable file rather than assuming raw JS can touch the filesystem.



### Section 3: Post-Exploitation (`gtkdialog` Terminal)

1. **More reliable terminal + `stderr`**: Capture stdout and stderr together, append rather than clobber, and add a clear button:


```xml
<window>
  <vbox>
    <vbox scrollable="true" width="600" height="420">
      <edit>
        <variable>CMDOUTPUT</variable>
        <input file>/tmp/termout.txt</input>
      </edit>
    </vbox>
    <hbox>
      <text><label>Command:</label></text>
      <entry><variable>CMDTORUN</variable></entry>
      <button>
        <label>Run!</label>
        <action>bash -c "$CMDTORUN" >> /tmp/termout.txt 2>&amp;1</action>
        <action>refresh:CMDOUTPUT</action>
      </button>
      <button>
        <label>Clear</label>
        <action>: > /tmp/termout.txt</action>
        <action>refresh:CMDOUTPUT</action>
      </button>
    </hbox>
  </vbox>
</window>

```


2. **Other useful `gtkdialog` widgets**: `<tree>`/`<list>` (process/file listings), `<filechooser>` (path selection), `<progressbar>` (status feedback), and `<notebook>` (tabbed workflows).


3. **Extra Mile (mini text editor)**: Add a `FILEPATH` entry, a **Load** button that copies `$FILEPATH` into `/tmp/editbuf.txt` and refreshes an editor `<edit>`, and a **Save** button that writes `/tmp/editbuf.txt` back to `$FILEPATH`.



### Section 4: Privilege Escalation

1. **Writable locations as a normal user**: Run `find / -writable 2>/dev/null` (and check `/tmp`, `/var/tmp`, `/dev/shm`, `$HOME`, and any misconfigured folders) to separate scratch space from hijackable paths.


2. **Root-owned processes & roles**: Filter `ps aux` for `root` and map each service: `init` (PID 1/service supervision), `xdm`/`startx`/`X` (display server), `openbox` (window manager), `dbus-daemon` (IPC), and `x11vnc` (remote VNC access).


3. **Running cron jobs**: Audit `/etc/crontab`, `/etc/cron.d/*`, `/etc/cron.{hourly,daily,weekly,monthly}/*`, and `/var/spool/cron/crontabs/*` (as permitted) to check schedules and ownership rules.


4. **Why symlinking a *directory* works vs. a *file***: When the refresh routine recreates `bookmarks.html` inside the profile directory, pointing the **directory** symlink at a privileged folder lets the new file land there (and become user-owned if created that way); symlinking only the file often fails or gets replaced/unlinked depending on how the script writes it.



### Section 5: Windows Kiosk Breakout

1. **Notepad Help -> direct app links**: Open Help (`F1`), search terms like `command prompt`, `Windows PowerShell`, `control panel`, or `system properties`, and click embedded links/dialogs; exact availability (such as `cmd.exe`, `powershell.exe`, Control Panel applets, or MMC consoles) depends on the OS build and how tightly help/shell protocols are locked down.
