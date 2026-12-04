Title: Remote access and the machine: networks, the path and tool.remote
Subtitle: Which networks reach ssh and the API and how to close some, append.sd.path, the tool.remote screen, and what to do when a change fails.

This page continues [Remote access and the
machine](05-remote-access-and-the-machine.html).

## Every network, and how to close some again

**SD opens its port on every network.** When ssh or the API is turned on for
other computers (by the installer's box, `remote.ssh on` or `remote.api on`), SD
sets the firewall rule to any address and to every type of network Windows
knows — Domain, Private and Public (the rule's Profile is `Any`) — so a remote
worker or a travelling administrator reaches SD whatever Windows calls the
network the computer is on. The rules are the OpenSSH server's own for port 22
(see `remote.ssh` on [the previous page](05-remote-access-and-the-machine.html)) and SD's own `SD-API-In-TCP` for port 4247.

**Security suggestion: close the port on networks that should not reach it.**
If a type of network should not reach SD (Public, for a laptop on hotel or airport
networks, say), take that type off the rule yourself. See what type Windows calls
the network now, and which types each rule covers:

```
Get-NetConnectionProfile
Get-NetFirewallRule -Name SD-API-In-TCP | Format-List Name, Profile, Enabled
Get-NetFirewallRule -DisplayName 'OpenSSH SSH Server*' | Format-List Name, DisplayName, Profile, Enabled
```

Keep a rule off Public networks, in an elevated PowerShell (the rule keeps the
change across restarts):

```
Set-NetFirewallRule -Name SD-API-In-TCP -Profile Domain,Private
Get-NetFirewallRule -DisplayName 'OpenSSH SSH Server*' | Set-NetFirewallRule -Profile Domain,Private
```

Or in Windows Defender Firewall with Advanced Security (`wf.msc`): Inbound
Rules, the rule, Properties, Advanced, Profiles. Close ssh on every OpenSSH rule
the second command lists, or another one still lets other computers in.

**Or narrow it by address.** You may instead limit a rule to some remote
addresses (Properties, Scope, Remote IP address). `remote.ssh` and `remote.api`
then report the door as "ON for some addresses only" and name the addresses.
SD keeps that narrowing as it keeps the network types (below): an upgrade
leaves the rule as it is, and when the uninstaller keeps `sd.conf` with the API
on, the next install puts the API rule back on the same addresses (2.0-1).
Only `remote.api on` or `remote.ssh on` opens the rule to every address again.

**SD shows and keeps your choice.** `remote.ssh` and `remote.api` with no word
then report the door as "OFF on some networks" and name the types on which other
computers may still connect; the installation check (`check-install.ps1`) lists
it as information, with the command that reopens it. Both verbs also say where
Windows Firewall does not filter a type at all (so other computers reach SD
whatever its rule says) and where it blocks all incoming connections, and
`remote.ssh` names any Block rule that wins over SD's, as `remote.api on` does
(on the previous page). An upgrade keeps the choice: it does not change whom either rule admits.
The uninstaller leaves the OpenSSH rule as it is, and the API rule too when it
keeps `sd.conf` (2.0-1); it removes the API rule only with the configuration.
When it keeps `sd.conf` with the API on, the next install sets the API rule
again on the same types (if they could not be read, on every type, and the
closing page says so). **Only `remote.ssh on` or `remote.api on`, or ticking the installer's
box again, opens every type of network again.**

**"ON" means this computer lets the connection in; it says nothing of the
networks in between** (2.0-1). `remote.ssh` and `remote.api` read this computer's
listener and its Windows Firewall rules, and nothing else. For an administrator
who travels, or a remote worker outside the building, other things can still
stop the connection, and SD neither sees nor changes them:

- a router between the internet and this computer forwards nothing until a
  port forward for 22 or 4247 is set on it (and its address may change unless
  the provider fixes it);
- a cloud server has its provider's firewall (a security group or network
  firewall) in front of it, which must allow the port as well;
- a firewall other than Windows Firewall (part of a security suite, say) is not
  read: SD reports ON whatever it does. Allow the port there yourself.

Test from outside before you rely on it: `ssh <user>@<address>` from another
network, or a client's login to port 4247. Opening a port to the internet
exposes the login to everyone who finds it; prefer a VPN, or a rule limited to
your own addresses.

## append.sd.path

```
append.sd.path {on | off}
```

| | |
|---|---|
| `on` | put SD's program directory on the Windows system PATH |
| `off` | take it off |

This is what lets `sd` run from any directory rather than only its own.

**It is the system PATH, not the user's.** The value lives under
`HKLM\...\Session Manager\Environment`, so the change applies to every account
on the machine. A terminal that is already open keeps the PATH it started with;
open a new one to see the change.

Turning it off does not make SD unreachable. `sd` still runs from its own
directory or by full path, and `append.sd.path on` puts it back.

### Why this verb exists

It is not symmetry with the other three. The installer's PATH tickbox could set
this once and never again: nothing removed the entry except the uninstaller, so
clearing the box on a later run did nothing at all. An upgrade shows no tasks
page whatsoever, on the principle that an administrator who wants to make
further choices has command-line tools for them — and that left the PATH
setting with no way to be changed after the first install. This is that tool.

### Why it is not called set.path

Inside SD, *path* already means the **account's** path: `pathname` is a VOC
keyword, `where` prints the account pathname, and `@path` holds it. `set.path`
would read as setting that. `os.path` collides with the notion of a host
filesystem path. `append.sd.path` cannot be read as either.

## Everything that reaches SD from outside, on one screen: `tool.remote`

```
tool.remote
```

A full-screen page in SDSYS's VOC only (a window of 140 columns by 43 lines or more) of six views,
chosen with the keys `1` to `6`:

| View | What it shows and does |
|---|---|
| `1` doors | what `remote.api` and `remote.ssh` say with no keyword: **the machine's own answer**, read back from `sd.conf` and the firewall rules, not what the page meant. `A` changes the API (`on`, `local` or `off`) on a form and runs `remote.api ... no.restart`, so nothing is asked on the terminal. When the change needs a restart (to or from `off`), a box says why, that a restart signs out everyone using SD and ends this session too, and offers **Restart** or **Not now** (the default): Restart closes the page, clears the screen, says SD is restarting and restarts it (the window closes), Not now leaves the change for SD's next start; `S` changes ssh (`on` or `off`) at once. Each starts on `off`. Turning either **on** lets other computers reach this one, and its box says so; Run is the one step, with no word typed |
| `2` routes | every user account with the doors it has (`ssh`, `api`, `files`, `files-write`, `files-admin`) and the NET gate, and in words how it can be reached: a door is membership of its Windows group. It only shows: the switches are `tool.gates`'s |
| `3` servers | the SDNet servers of the `netservers` file: name, address, remote account and mode, the pin shortened, the local accounts that may use it. `X` deletes the one under the cursor (`delete.server`, which does not ask itself, so the box is the question). `N` asks every field, checks them the way `set.server` does and gives **the terminal to the verb**, whose `connect` step shows the key the server presents and asks whether to trust it |
| `4` connected | every session now by the door it came through: the user number, the kind (user, api, sdnet, phantom), the login user, the account and where it came from |
| `5` TLS | this machine's TLS identity as `settings.report` gives it: the certificate fields and the public-key hash another SD server pins. Never the private key |
| `6` remote administration | what `remote.sdsys` says with no keyword: the walls that remote administration for SDRADMIN stands behind, one line each (shut as delivered). `O` opens it (after its box; no word is typed) and gives **the terminal to the verb**, because the first opening makes the account and asks its Windows password twice; `F` shuts it. See Remote Administration over ssh. Below the report are two fields, **Local ssh users** and **Local API users**: the Windows users who may reach SDSYS from this computer, both empty as delivered. Up and Down choose a field; `U` adds a name to it (its box shows the warning; the name is not typed again), `X` removes a name chosen from the list, `C` clears the list. See [Reaching SDSYS from Your Own Login](22b-reaching-sdsys-from-your-own-login.html) |

**`A` ends no session.** A move between `on`, `local` and `off` takes effect within ten seconds: SD moves
its API listener without a restart.

`remote.api`, `remote.ssh`, `delete.server`, `remote.sdsys off` and `local.sdsys` with `add`, `remove` or `clear` run through the routine all the toolkit pages use, each only after a
box that shows the command and what it does was answered Run (**Cancel is what Enter chooses**); while the change runs the status line says
"Making the change (a few seconds)...";
`set.server` and `remote.sdsys on` are run by the verb itself on the terminal, after the same box. The verbs
ask for the administrator again and write their own audit lines; the page writes nothing. `F5` reads
everything again, `F1` explains the page and `Ctrl-Q` leaves. Opening the page writes the audit line
`tool start app=tool.remote`.

## When a change fails

All four report a failure rather than falling silent, and every failure message
names what did not happen and confirms that nothing was changed. Two status
values recur and mean different things:

| | |
|---|---|
| status 1 | Windows refused the change, or SD is not running elevated |
| status -1 | the helper could not be run at all |

`remote.api` adds status 2, which means `sd.conf` could not be read — missing,
unreadable, or carrying no `APIPORT` line to recognize.

**For a BASIC program that runs one of them**: `remote.api` and `remote.ssh`
set `@SYSTEM.RETURN.CODE` to 0 when the change was made and to a negative number
when it was refused or failed, as the account commands do. A change that took
effect also writes an audit record, `remote.api on`, `remote.api local`,
`remote.api off`, `remote.ssh on` or `remote.ssh off`.
