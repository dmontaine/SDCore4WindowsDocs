Title: Remote access and the machine
Subtitle: The four verbs that change Windows rather than SD, and the one thing they all require.

Most administrator verbs change something inside SD. These four change the
machine SD is running on: whether an ssh server exists, who may reach it, whether
SD opens its API socket, and whether `sd` runs from any directory.

| | |
|---|---|
| `ssh.server` | adds or removes the Windows OpenSSH server |
| `remote.ssh` | decides who may reach it |
| `remote.api` | decides whether SD opens its API socket, and who may reach it |
| `append.sd.path` | puts SD's program directory on the Windows system PATH, or takes it off |

> **None of these gives SDSYS remote access, and no setting of these four verbs does.** Opening
> ssh or the API to other computers opens it for ordinary accounts only — and
> of those, only the accounts SDSYS has given the route (`ssh`, `api` or
> `both`, in `create.account` and `modify.account`, or `files-on`, the
> narrower files-only API route), since a new account has none of them. **SDSYS
> has neither route under any setting these four verbs
> control** — it is never joined to `sdssh` or `sdapi`, so opening a route
> here does not touch SDSYS at all. The administrator's own remote doors are
> separate and shut as delivered: `remote.sdsys on` opens remote administration
> for the account SDRADMIN over ssh ([Remote Administration over ssh](22-remote-administration-over-ssh.html)),
> and `remote.sdsys api on` opens SDSYS's API login for chosen addresses
> ([Remote Administration through the API](22a-remote-administration-through-the-api.html)).
> Administration needs a session Windows can show a consent prompt on, which
> means the console, or a remote desktop or remote-control product installed
> as a service. The operating system access page covers this in full.

**An account that has the ssh route signs in with its password, not a key, as delivered.**
Key sign-in for a Windows user SD made is a separate, per-account loosening
(`modify.account` *name* `ssh-key-on`), and `remote.ssh on` does not open it. See *Signing in
over ssh with a key* in [Accounts and Security: The Home Screen, ssh Keys and Passwords](01-accounts-and-security-8-home-screen-ssh-keys-passwords.html#signing-in-over-ssh-with-a-key-ssh-key-on-and-ssh-key-off).

> This document is separate so that it can be withheld. It links to nothing
> outside the administrator set. Where a page in another set is worth naming,
> it is named in words.

SD folds case, so a command may be typed in either case. Commands are shown
here in lower case.

## All four need SDSYS, including to report

Each of them begins by testing the administrator flag, and stops if it is not
set:

```
:ssh.server
Command requires administrator privileges
```

That was run from an ordinary account. **The test runs before the keyword is
read, so the reporting forms are refused too** — there is nothing softer
about asking one of these verbs to just report the current setting.

The reason is the work they do rather than the information they give. Each one
reaches Windows through SD's elevated helper, and a session that is not SDSYS
has no helper to reach it through. Reading the answer costs the same rights as
changing it: `Get-WindowsCapability` cannot report whether a Windows capability
is installed without administrator rights either.

**There is no route to this that does not already carry the flag.** Signing
in to Windows as SDSYS and starting `sd` elevated is the only way in, and it
sets the flag at session start; a session that reached an ordinary account by
`logto` never had it, and `logto sdsys` from there is refused unless the
session started in SDSYS — see
[SDSYS is the only administrator](01-accounts-and-security.html#read-this-before-anything-else-being-sdsys-is-the-whole-of-it)
in this set's own *Accounts and Security* chapter.

## Every one of them reports when given no keyword

```
ssh.server
remote.ssh
remote.api
append.sd.path
```

With no keyword each reports the current state and changes nothing. This is the
supported way to answer "how is this machine set up?", and for ssh it is the
only reliable way — see below.

## ssh.server

```
ssh.server {install | remove}
```

### Finding out whether a server is installed

**Windows 11 does not list the OpenSSH server in Settings → Apps, and it has
never appeared in Control Panel → Programs and Features.** Somebody looking
there concludes it was never installed, which is the wrong conclusion and an
easy one to reach.

It is a Feature on Demand, not a program. In Windows 11 it lives under
**Settings → System → Optional features**; in Windows 10 it was under
Settings → Apps, which is where anyone who learned this on Windows 10 will
look first.

The PowerShell route is not a fallback either, because `Get-WindowsCapability
-Online` needs administrator rights even to read.

So `ssh.server` with no keyword is the answer: it reports, changes nothing, and
works because it goes through SD's elevated helper.

```
The OpenSSH server is installed and running.

Who may reach it is a separate setting - use "remote.ssh" to see or change it.
```

### install

Where the server comes from depends on how SD was installed. When the installer
was given Microsoft's OpenSSH installer (an `ssh-server` folder beside it), it
keeps a copy in the SD folder, and `ssh.server install` uses that copy: a few
seconds, no network, and no question first.

Without that copy the server is Windows' own capability, and it comes from
Windows Update. It can take several minutes, and up to about an hour on a slow
machine or connection, with little on screen while it runs. The verb asks before
starting for that reason.

After the capability Windows needs a restart before the service exists, so no
SD account can sign in until the machine has been restarted. The server from the
OpenSSH installer normally starts at once.

### remove

`remove` asks first, and the question is not a formality. Accounts SD creates
sign in over ssh or over the API and are denied the console and Remote Desktop.
For an account that has only ssh — including at this keyboard, where it arrives
by `ssh localhost` — removing the server takes away its only way in.

A server that came from Windows' capability is staged behind a reboot. Windows
reports success while `sshd.exe` is still on disk and the service is still
running, so ssh continuing to work afterwards is expected and is not a fault.

A server that came from the OpenSSH installer is removed at once: the service
and `sshd.exe` are gone when the verb returns, and no restart is needed. The
verb says which of the two happened.

**One consequence is worth knowing before you remove it.**
`C:\ProgramData\ssh` is left in place, because neither removal deletes it. It
holds the host keys and `sshd_config`. That matters for one thing: running the
SD installer on this machine again. Setup compares `sshd_config` against the
copy the server ships, `sshd_config_default` — and that copy went with the
server, so Setup cannot tell whether the configuration has been edited and stops
rather than guess.

`ssh.server install` is not affected: it puts the server back and
`sshd_config_default` comes back with it. Remove the directory as well only if
you do not intend to run an ssh server on this machine again.

## remote.ssh

```
remote.ssh {on | off}
```

| | |
|---|---|
| `on` | other computers may connect over ssh, on every type of network |
| `off` | only this computer may connect |

It takes effect at once, needs no restart, and disconnects nobody.

**`off` does not stop the server.** It scopes the OpenSSH server's inbound
firewall rule to `127.0.0.1` rather than disabling it — every such rule:
`OpenSSH-Server-In-TCP`, and any displayed as `OpenSSH SSH Server ...` — and that
distinction is load-bearing: disabling the rule would also break `ssh localhost`,
which is how an SD account signs in at this keyboard. To remove the server
itself, use `ssh.server remove`.

**When the SD installer installed the ssh server, `off` also makes it listen on
this computer only** (`127.0.0.1` and `::1`, a block SD writes in `sshd_config`),
and `on` takes that block out. A server that was already there, or one added
later with `ssh.server install`, is not reconfigured: only its firewall rule is
narrowed. **On such a server, a network type on which Windows Firewall does not
filter (firewall off for it, or incoming allowed by default) still lets other
computers reach ssh after `off`**; `remote.ssh` with no word says so.

**`on` checks that the server really listens for other computers** (2.0-1). If
the server's own `sshd_config` (`C:\ProgramData\ssh\sshd_config`) holds a
`ListenAddress` line that keeps it on this computer only, `on` still opens the
firewall rule but says *Remote ssh access is NOT on* and names the file, and the
installer's closing page says *ssh access for other computers is NOT ENABLED*.
SD does not change that file for a server it did not install: remove the line,
restart the server (`Restart-Service sshd` in an elevated PowerShell), then run
`remote.ssh on` again.

If there is no ssh server, the verb says so and points at `ssh.server install`
rather than reporting a state it cannot have.

## remote.api

```
remote.api {on | local | off}
```

| | |
|---|---|
| `on` | SD listens on port 4247 on every address and other computers may connect, on every type of network |
| `local` | SD listens on `127.0.0.1:4247` only, and only this computer may connect |
| `off` | SD opens no API socket at all |

**There are two axes here and the verb sets both.** `APIPORT` in `sd.conf`
decides whether SD opens a socket at all, and `APILOCAL=1` beside it makes that
socket listen on the loopback address only; the firewall rule decides who may
reach it. `local` sets both narrow: a loopback listener and the rule shut, so
Windows never asks whether to let SD's listener through, as it did when
`local` still listened on every address.

**A move between `on`, `local` and `off` takes effect within ten seconds**
(2.0-1): SD moves its API socket without a restart, and no session ends. The
firewall part takes effect at once. `sd.conf` keeps the setting for SD's next
start.

**`restart` and `no.restart` are still accepted after the word**, and change
nothing; until 2.0-1 SD opened its socket only when it started, and they
answered whether to restart it.

If the listener is set but the firewall rule cannot be written, the verb says
which half succeeded and prints the two commands that set the rule by hand.
This is a real state and not a theoretical one: the setting and the rule are
different objects and either can fail on its own.

**A Windows firewall Block rule wins over SD's own rule, and SD reports one but
never removes it.** Windows makes such a rule when somebody presses Cancel at
its "allow this program through the firewall?" alert for `sdwind.exe`, and an
administrator or another tool may make one on purpose. While an enabled inbound
Block rule covers `sdwind.exe` (the program SD's API listens in) or TCP port
4247, other computers cannot connect, whatever `remote.api on` set. So
`remote.api on`, `remote.api` with no word, and the `tool.remote` page each name
the rule:

```
WARNING - the Windows firewall rule "<display name>" (<name>) BLOCKS the API,
so other computers cannot connect until it is disabled or removed
```

SD leaves the rule alone because it may be somebody's deliberate choice. To let
other computers in, an administrator disables or removes it in Windows Defender
Firewall with Advanced Security (`wf.msc`, Inbound Rules), or from an elevated
PowerShell with the name the warning gives:

```
Disable-NetFirewallRule -Name "<name>"
```

Doing so opens the API port to every computer the network lets reach this one,
subject to SD's own rule and SD's sign-in.

## Continued in

[Remote access and the machine: networks, the path and
tool.remote](05a-remote-access-networks-and-tool-remote.html) — the networks,
append.sd.path, tool.remote and what to do when a change fails
