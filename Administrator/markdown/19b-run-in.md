Title: run.in
Subtitle: The administrator's account-scoped run: one command from a fixed list, inside a registered account, and always back in SDSYS.

This page continues [The Master Files: Global
Changes](19a-the-master-files-global-change.html).

## Running one command inside an account: `run.in`

A program is compiled, cataloged and debugged in its own account: its VOC, its private catalog,
the files its I-types translate through. An account that is locked out of its own programs
(`bp-off`) cannot do any of that, so the administrator does it for the account.

```
run.in acme basic bp prog
run.in acme basic bp prog debugging no.query
run.in acme catalog bp prog local no.query
run.in acme decatalog prog
run.in acme delete.catalog prog local
run.in acme debug bp prog
run.in acme run bp prog
run.in acme compile.dict cust total
```

The verb is in the SDSYS VOC only and refuses anyone else ("Command requires administrator
privileges"). It runs **one** command from the list above, in a **registered** account (never
SDSYS itself, never a path), and **it is back in SDSYS when the command ends**. That includes a
command that aborts, a break and a run-time error in a program being debugged: the session is put back before anything else
happens and says so ("run.in: the command did not finish; the session is back in account acme").
Without this an administrator would be left in the account, with the command's reach, until typing
`logto sdsys` (the administrator's way back by hand; it is refused to every session that did not start in SDSYS).

### `run` and `debug`: the program runs as the account

`run.in acme run bp prog` runs one program of the account, and `run.in acme debug bp prog` debugs
it. Neither runs in your session. The SD service starts the program in **a separate SD session whose
Windows identity is the account's**:

- for a **user** account, the account's own Windows user, unelevated (if that user is a Windows
  administrator, its Administrators group is not used, as without "Run as administrator");
- for a **group** account, the local Windows account `sdrunin`, holding only that account's group
  and `sdusers`. The installer makes `sdrunin`; nobody can sign in as it, and uninstalling removes it.

In that session the account's own switches apply in full, `sh` and `os.execute` included, and its
`login` paragraph runs. Its edit gates are the account's, and it has none of the administrator's
rights. It holds one Windows privilege, SeChangeNotifyPrivilege ("Bypass traverse checking", which every
Windows sign-in holds); SD removes every other one. Programs such as `whoami` do not run without it. This is how you test a program as its users run it, including one that runs
operating system commands. The program uses your window's screen and keyboard (a resize of your window
while it runs does not reach it; for `debug` the debugger appears in your window), and you are back in
SDSYS when it ends. If it ends with a non-zero status, run.in says so: *run.in: the program in account
acme ended with status 1*. If the run cannot start, SD says why (messages 12759 for `run`, 12599 for
`debug`).

The account's own sign-on rules still apply. A suspended account is refused, as it is to its users.
The audit trail records `run.in begin account=acme command=run bp prog process=separate as=account`
and `run.in end account=acme command=run as=account status=0`.

> **Security warning.** The program can do whatever a session of that account can do, including changing that
> account's files. Its output goes to your elevated window as it writes it, as it would on Linux, so a program
> written to deceive can draw anything there. Do not type passwords or other secrets into it unless you trust its
> code. The debugger's AI command is not available for these runs: the program's text is not trusted in an elevated
> session.

### What it checks before it changes anything

The account, and the one name of `decatalog` and `delete.catalog`, are one plain word (a-z, 0-9,
dot, dash and underscore, a letter or digit first, at most 64 characters, and not a word SD reads as
an option); a file or program name is a record id that must exist in the account (below); each
option is on that command's own list and is given once; the first name of `basic`, `catalog`,
`debug`, `run` and `compile.dict` is a file in **that account's** VOC. **The command SD runs is built from those words and is never the
text you typed.** **`basic` is always given `no.catalog`**, so a `$catalog` directive in the
account's source (or in a file it includes, or in its `$BASIC.OPTIONS`) is not acted on: without
it, compiling the source as the administrator would catalog it as the administrator, in the global
catalog if the directive says `global`. To catalog a program of an account, say so:
`run.in acme catalog bp prog`. For the commands it runs in your session, `run.in` does not start
the account's `login` paragraph (it would run with the administrator's rights), and it does not nest.

**File and program names may be in any case.** For `basic`, `catalog`, `debug`, `run` and
`compile.dict`, the file and the program (or item) must exist in the account. Each is looked up as
typed, then in lower case, then in upper case, so `run.in acme basic BP MAINPROG` compiles a QM
program kept under its upper-case name. A name with a space, a quote, a backslash or a control
character is refused, and so is a missing one: *run.in: MAINPROG is not in BP in account acme;
nothing was run*. A file whose data has a trigger is refused before the name is looked up in it.
For `run` and `debug` the names may hold letters, digits and `. _ - $ % # & + = ,` only.

### `basic`, `catalog`, `decatalog`, `delete.catalog` and `compile.dict`: the command does not run as the administrator

These five run in your session. The account's files, VOC and programs are written by the account's user, so nothing in them is
trusted. For the command itself the administrator flag is **off**, only the edit gate the command
needs is on (`bp-edit` for `basic`, `catalog`, `decatalog` and `delete.catalog`, `dict-edit` for
`compile.dict`), and `sh` and `os.execute` are off whatever the account's own switches say.
Everything is put back when the command ends, the flag last. So `run.in acme catalog` with a
`global` request is refused, as it would be for the account.

**The words must be SD's own.** The command word and every option word (`no.catalog` included)
must be, in that account's VOC, exactly the entry SD ships: the record of the same name in
`newvoc`, its type letter and everything after the description. An account that has changed or
removed one (its own `basic`, say) is refused before anything happens, and before anything is
kept or changed: *run.in: basic is not SD's own entry in the VOC of account acme (it is missing or
was changed there); nothing was run*. Put SD's own entry back in that account's VOC and try again:
`update.accounts` does it, since it adds a shipped entry that is missing and rewrites one that differs
from the record of the same name in `newvoc` (it asks first where the type letter differs, and keeps an
entry whose description says `[LOCKED]` unless it is a verb). **An account whose VOC has no `no.catalog` keyword** (one made before the keyword
existed and not updated since) is refused for `basic` until its VOC has it.

**On Windows that is not the whole of it.** An SDSYS session's own Windows token is elevated for the
whole session, and turning SD's flag off does not change it. So anything of the account's that ran
during the command, and any file it read, would have the elevated administrator's reach. So, once
it is in the account and before the command runs, `run.in` also refuses:

* **a file the command writes that lies outside the account**: the named file's data and dictionary,
  the `.out` file of `basic` and `catalog` (a Q pointer there is refused outright), and the private
  catalog a `$private.catalogue` record names, for `catalog`, `decatalog` and
  `delete.catalog`. A path must be relative, with no `..`, no `@` token and no drive, and what of
  it exists is asked of the kernel (which resolves it as an open would). A VOC entry could
  otherwise point the compile's output at SDSYS's own files, which this session can write. `run.in:
  bp.out in account ACME names a path outside the account; nothing was run`.
* **a file the command opens that has a trigger**: the VOC, the named file and its dictionary, the
  `.out` file and the private catalog. The account's VOC is looked at first. A trigger is a program found in the account's own catalog,
  and it would run in this session. `run.in: bp in account ACME has a trigger; nothing was run`. Edit such a file in the account it lives in, or take the trigger off first.
* **a `$execute` line in the source it compiles.** The compiler runs the command a `$execute`
  directive names while it compiles; under `run.in` it refuses it instead, and the compile fails
  with `$execute is refused in a compile started by run.in: it would run a command from the
  administrator's session`.

And while the command runs:

* **an include file or a dictionary outside the account.** A `$include` (or `include`), `$dict` or
  `file` that leads outside the account's own directory, through a pointer in its VOC, fails the
  compile: `... is outside the account: a compile started by run.in reads include records and
  dictionaries in the account and syscom only`. SD's own `syscom` headers are still found.
* **a Q-pointer out of the account.** A Q-pointer, or the *account*`:`*file* form, leads only into
  the account the command runs in.
* **`logto`.** `logto is refused while run.in is running a command in account acme`.

Each refusal writes `run.in refused account=ACME reason=...` to the audit trail (a refused word
also gives `word=`, and a refused file `file=`).

**What it does not cover:** a source that includes a record from another of the account's own files
reads that file too, and a read trigger on that file would run. The files a command reads by a name
in the source are not listed in advance.

### The audit trail

It adds no authority: the administrator can already `logto` into any registered account. What it
adds is the way back and a shorter list. Every use writes `run.in begin account=… command=…` and `run.in end account=…` (or
`run.in revert account=… reason=abort`) to the audit trail, and a refusal writes `run.in refused …`
with the reason.

## What it does not do

* **It does not change what a pointer points at from another account.** A pointer record is the
  account's own record and is edited like any other; its target is edited in the account it lives
  in, SDSYS's included.
* **It does not remove a catalog entry when it deletes a program.** The entry is the account's;
  `run.in` *account* `delete.catalog` or `decatalog` removes it.
* **It does not see a change made outside SD** any differently from SD itself: the page reads the
  accounts' files when it is asked to, so a change made in Windows is simply there at the next read.
