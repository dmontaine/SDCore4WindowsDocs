Title: Upgrading and uninstalling
Subtitle: Replacing an existing installation, and taking SD off the machine.

This page continues [Installing SD Core for Windows](01-installation.html).

## Upgrading

**Installing a new release over an existing one updates your database.**

| Replaced | Kept, and not touched |
|---|---|
| the catalog and compiled programs | your accounts and their passwords |
| the BASIC source | the private catalog |
| the messages and include records | which Windows users are linked to which SD accounts |
| the VOC templates and library routines | anything you added to an account's VOC (the installer adds the release's new commands; see below) |
| the SDSYS `BP` programs | your print queue and held reports |
| terminfo, the license, the contributor list | everything under your own accounts, and `sd.conf` |

Anything SD created while it was running is left as it is, except that each
account's VOC is brought up to the release, as the next paragraphs say.

**The dictionaries are brought up to date for you.** Upgrading reapplies the
dictionary definitions the release ships: it adds and updates the entries SD
ships and leaves alone any you added. If that step cannot run, the installer
says so at the end rather than finishing quietly, and `upgrade-dicts.log` in
`C:\ProgramData\SD` says what happened.

**Every account's VOC is brought up to date for you.** The installer runs
`update.accounts all`, which walks every registered account, so a command this
release adds can be typed in accounts that already existed.
**Your files are converted to case-insensitive record ids for you.** Every
file `create.file` makes now treats ids as one whatever the
case (see [Lower case](11-lower-case.html)), and an upgrade keeps your existing
files, which were built case sensitive. So the upgrade walks every registered
account, **naming each one as it goes** (*Account fred*), reads each file its VOC
names first, and converts it only if no two of its ids differ only by case, so a
conversion cannot lose a record. **`nocase-upgrade.log`** in `C:\ProgramData\SD`
holds the whole walk. A file is **left exactly as it was** and named in the log when:

- it holds two ids that differ only by case (rename or delete one of each pair);
- it has alternate key indexes (*File has indices, so convert it by hand*);
- it lies outside its account's directory, or under SDSYS (the log says how many,
  and each is converted by its owner with `configure.file no.case`);
- its work file could not be made or cleared (the file is named, so it can be
  found).

**SDSYS's own files are left as they are**: the walk does not go into SDSYS at all.
When any file was left, the installer's closing box says so
(*Some files were not converted to case-insensitive record ids*, with the log's
name) and the step ends with a warning, not a failure; a file that could not be read
or rebuilt is a failure and the box says so. Whatever was left keeps working: ids are
still found typed in any case.

**The parameters SD no longer has are taken out of a kept `sd.conf` for
you.** SD refuses to start on a name it does not recognize, so when you install
over a kept `sd.conf`, the installer removes each line that names a parameter
this release dropped (`APILOGIN`, `CODEPAGE`, `CREATUSR`, `EXCLREM`,
`FILERULE`, `FIXUSERS`, `GDI`, `INVCASE`, `JNLDIR`, `JNLMODE`, `PORTMAP`,
`RINGWAIT` and `TXCHAR`) before anything starts SD, and writes which to the
installer's own setup log. A configuration file you copy in by hand from an
older installation needs the same done to it; see *Configuration* in the
Administrator set.

To refresh one account by hand afterwards, `update.accounts` in that account
updates it and offers the rest.

Two limits are worth knowing before you rely on it.

> **The VOC update removes only what is on SD's deletion list.** A record
> that a release withdraws is taken out of an account only if it is on the
> list and is still the record SD shipped, and a copy is saved first
> (`restore.voc` puts it back). Anything else the update leaves alone, and a
> record you marked `[locked]` is kept — a locked verb excepted.

> **A record you have customized can be held back on purpose.** Put `[locked]`
> in field 1 after the type code and the update leaves that record alone,
> naming it in a message so you know what was withheld — and therefore which
> corrections this release made that you have not taken. Verbs are the
> exception: a locked verb is updated anyway, and you are told which. The
> administrator documentation covers it under *Accounts and security*.

### An upgrade keeps what accounts could do with the shell and the operating system

**A new account now starts with `sh` and `OS.EXECUTE` off** (the `sh-on` and
`os-on` switches), and so does the right to save a change to a VOC, a program file
or a dictionary (`voc-on`, `bp-on`, `dict-on`). But accounts made before those
switches existed have always had all of it, so when you kept your accounts the
installer copies the old `os.users` list into the switches, **once**, and switches
the three edit switches on for every user account in the register whose field is
blank; group and other accounts are left off on purpose; ssh and the API are left as
they were. Turn any of them off for an account whenever you like with
`modify.account` *name* `sh-off` / `os-off` / `voc-off` / `bp-off` / `dict-off` —
**a later install does not turn them back on.** Accounts you make after the
upgrade start with everything off. The Administrator set's *Installation* page
has the details, including what to do if the installer says it could not carry
them forward.

**The installer makes the `shared` account** (a group account whose data files
every account can open by file name; see [Accounts](05-account-types.html#the-shared-account)),
just after the account for the installing user and before the accounts you kept are
brought up to the release. If you kept your accounts, the one you had is kept. Every
account, new or existing, can read the `shared` account's files and none can write them,
until SDSYS says otherwise with `shared-read-off` and `shared-write-on`; nothing is
written to your existing accounts for that.

**The installer stops, before it changes anything, if an account named `shared`
already exists that is not SD's own.** The name is reserved. It names the account's
register record, and you rename that account by hand and run the installer again.

### Setup refuses a data folder that has a system folder and no accounts

If `C:\ProgramData\SD` holds a `sdsys` folder but its account register
(`sdsys\accounts`) has no account in it, an earlier install or removal did not
finish, and installing over it would make no accounts and report success. Setup
stops before it copies anything and says so: *"The data folder ... has a system
folder and no accounts, so an earlier install or removal did not finish."*
**To correct it, delete `C:\ProgramData\SD`, or restore it from a backup, and run
setup again.** A machine with no data folder, and a folder with at least one
account, are not affected.

A plain delete can stop on `C:\ProgramData\SD\ai\keys`: that folder is locked to
the AI service and SYSTEM, so even an administrator is refused. Take ownership
first, in an **elevated** PowerShell:

    takeown /f C:\ProgramData\SD /r /d y
    icacls C:\ProgramData\SD /grant *S-1-5-32-544:(OI)(CI)F /t /c /q
    Remove-Item C:\ProgramData\SD -Recurse -Force

`*S-1-5-32-544` is the Administrators group.

## Uninstalling

It is the standard Windows uninstall — Settings ▸ Apps, or `unins000.exe`.

**The default does not touch your accounts, the database or the
configuration.** Inno removes only what it installed and only removes a
directory if it is empty, so everything the running system created is invisible
to it.

**Removing the data is a separate, opt-in prompt** that defaults to keeping it,
and says exactly what it destroys and where. **A silent uninstall never
deletes the database**, whatever the prompt would have offered.

**The administrator's scheduled jobs: their tasks are removed by every
uninstall, and their definitions stay with a kept database.** Every SD task in
Task Scheduler goes, since a task left behind would name a program that is gone.
The definitions (`C:\ProgramData\SD\sd-jobs`) are in the data folder, so a
**Keep** leaves them and a **Delete** takes them with the folder. **A reinstall
over a kept database schedules them again.** Windows lets only SDSYS register a
task that runs as SDSYS, so the installer does it as SDSYS: it starts one
Windows task as SYSTEM, `sdsvc.exe -restore-kept`, which runs a fixed script as
SDSYS. The script gives each kept definition to the same checking step as
`set.job` itself, so a definition that is damaged or edited is refused rather than
trusted, and a job that is already scheduled is replaced, not doubled. The closing
page says how many were scheduled again. **If any could not be, the closing page
says so at the top, in bold red, with the exact steps**: sign in to Windows as
SDSYS, start SD Core and, at the colon prompt, type one line for each definition,
such as `set.job change nightly backup-all daily 02:30`, with that job's own name,
job and schedule. A definition that is damaged is shown as
`set.job change nightly <job> <schedule>`: put in the job and the schedule it
should have.

**The access groups stay with the accounts you keep.** An interactive uninstall
removes `sdsshonly`, the group that denies the console and Remote Desktop to
accounts confined to SD, because it would otherwise go on denying them after SD
is gone. The six groups that say which account may use ssh (`sdssh`), the API
(`sdapi`), files (`sdfiles`, `sdfileswrite`, `sdfilesadmin`) and the AI
(`sdaiusers`) are kept when the database and the Windows accounts are kept, so a
reinstall finds them and leaves every account's ssh, API, files and AI access as
it was. They go with the accounts, if you choose to remove those, and where no
database is left; a silent uninstall keeps them. A machine whose groups were
already gone gets them made again: ssh for every member of `sdusers`, and no one
for the API, files or the AI, as the closing page says.

**An install that finds no database empties these six groups.** With no database
there are no SD accounts, so anyone still in a group (left by a silent
uninstall, or by deleting the database by hand) holds access no SD account gave
them. The install takes every member out, then applies only what you ticked for
your own account. An upgrade, and a reinstall over a kept database, leave the
groups exactly as they were.

**Remote administration is closed by every uninstall, and a reinstall over a kept
database opens it again if it was on.** The uninstaller shuts it (the SDRADMIN
account, its `sshd_config` block and its broker task) and, when it was on, notes
that in the registry key beside the API's note, which only an administrator can
write. The reinstall reads that note as SDSYS, through the same SYSTEM task as
the jobs, and opens it again only if no one but SYSTEM, Administrators and
TrustedInstaller can write the note and it says exactly `on`. The note is
deleted whatever it said, so nothing planted there can wait for a later install,
and an uninstall that leaves no database removes it too. **If it could not be
opened again, the closing page says so at the top, in bold red, with the exact
steps**: sign in to Windows as SDSYS, start SD Core and, at the colon prompt, type
`remote.sdsys on`.

**The PATH of a reinstall is as you had it.** Every uninstall takes SD's
program folder off the system PATH. When the folder was not on the PATH, the
uninstaller notes that in the same registry key as the API's note (value `Path`,
the word `off`), and the reinstall leaves SD off the PATH; `append.sd.path on`
puts it back. A folder that was on the PATH leaves no note, and the reinstall puts
it on the PATH as on a new machine. The install
removes the note, and so does an uninstall that leaves no database.

**The uninstaller does not remove OpenSSH.** It may predate SD or be in use by
something else. It does restore `sshd_config`, keeping the original as
`sshd_config.before-sd` — but it deliberately does **not** widen the firewall
rule back, because restoring it would mean opening a port on the way out.

**When you keep the configuration (`sd.conf`), the uninstaller leaves the SD
Core API's own firewall rule as it is** (2.0-1); when the configuration is
deleted, the rule goes with it. With SD Core removed nothing listens on port
4247, so a kept rule lets nothing in until SD Core is installed again. The
uninstaller also notes whether it let other computers in (one value in the registry,
`HKLM\SOFTWARE\SD\SetupNotes`, which only an administrator can write). If it did,
and `sd.conf` is still there with the API switched on, the next install sets
that open rule again (updating the kept rule, or making it if it was removed in
between), on the same types of network it had (an administrator may
have closed some, as *Remote access and the machine* in the Administrator set
describes; types that could not be read come back as every type), and says so on
the closing page. **An API that was closed
stays closed.** The note is removed by that install, and by any uninstall that
leaves no `sd.conf`; a silent uninstall keeps `sd.conf` and so keeps the note.
Change the setting at any time with `remote.api`.

**A reinstall over a kept `sd.conf` does not ask who may reach ssh.** The
"let other computers connect to this one over ssh" boxes are not shown. An ssh
server that was already here keeps its firewall rule exactly as it was: open
stays open, closed stays closed, and so do the types of network it is open on. A server the install adds itself is
reachable from this computer only, as on a new machine; `remote.ssh` changes it
afterwards. The "Install the OpenSSH server" box is still shown, and ssh is
still limited to SD's accounts.

**What changed since the previous release**, and what an upgrade might break,
is in the *Changes* document that comes with the release: every addition,
change and removal, listed by section.

## Continued in

[Your first thirty minutes](02-first-run.html) — install to a second user
signing in, in eight steps.

[Differences from W1.0-0](01b-differences-from-w1-0-0.html) — everything
that changed since the previous release, and what an upgrade might break.
