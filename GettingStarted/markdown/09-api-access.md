Title: API access
Subtitle: The client API, the port it answers on, the SCRAM login, and what a remote session may reach.

The client API is a normal way for any account to use SD. A person running a
custom GUI program that talks to SD needs API access and may need nothing
else — no ssh, no terminal. **An account has it only if SDSYS gave it — a new
account has none, and `api` (or `both`) gives it:**

```
create.account user jane api
modify.account jane api
```

Your application code does not change. `SDConnect()` and `SDConnectLocal()`
take the same arguments and return the same things. **What changed is
underneath: the login protocol, the encryption of the connection, the port, the
identity a session runs as, and what it is allowed to open.**

> **SDSYS is the one exception: from another computer it has no API access
> until the administrator opens that door**, and then only from the addresses
> named — see [Reaching the port is not getting in](09a-api-access-what-a-session-may-do.html#reaching-the-port-is-not-getting-in)
> on the next page. **Every other account has no API access until SDSYS gives it** —
> `modify.account` *name* `api` (or `both`), or `api` at `create.account` — and
> an account that has not been given it is refused at the door.

**There is a second, narrower route for a client that only needs files.** An
account SDSYS gave `files-on` (and not `api`) can log in over the API but is
held to files: opening, closing, reading, writing, deleting, selecting, locking,
indices and file information. A request to call a subroutine, execute a
command, enter another account (`logto`), read a variable or use a sequential
file is refused with *"This login is for files only: request n is not
allowed"*, and the connection stays open. An account with `api` has the whole
API whether or not it also has `files-on`. This is the route SDNet's logins are
meant to use.

## The login is SCRAM-SHA-256

**A client that sends a password in clear is refused.** It gets *"Cleartext
login is no longer supported; this server requires SCRAM authentication"* and
the connection drops.

The API runs a challenge and response rather than sending the user name and
password as plain text: the server sets a puzzle only someone who knows the
password can answer, and **the password itself is never sent in any form.**

**The server also proves itself to you.** It finishes by returning a value
only the real server can compute, and the client refuses the connection if it
does not match. Another program that grabbed the port before SD started cannot
pretend to be SD in order to collect passwords.

**A client library that does not speak SCRAM is refused outright.** Use the
client library that comes with SD (see
[Client distribution](10-client-distribution.html)).

**An account that has no password set is refused, and the refusal reads as a
wrong password.** From the server's point of view there is no credential to
check; `modify.password` sets one.

**The password is never kept anywhere, by design** — SD stores only what the
challenge and response needs to check an answer.

**Programs using the `!sdclient` class are covered.** The class module BASIC
programs use to reach another SD server speaks the same login, so a program
that uses it needs no change.

**`SDConnectLocal()` connections are unaffected.** They send no password and
never did.

## The port

**The API port is 4247, and nothing can change it.** (OpenQM and ScarletDME
use 4243.) `sd.conf`'s `APIPORT` now only switches the API
on: any number above zero means on, and SD listens on 4247 whatever the number
is. A file that says `APIPORT=4243` keeps working and means 4247. A program that
names port 4243 must name 4247 instead; one that names no port needs no change.
The server accepts API connections on any network interface, unless
`remote.api local` has limited it to `127.0.0.1` (`APILOCAL=1` in `sd.conf`),
in which case only this computer can connect.

**The API listens on IPv4 only.** Both `127.0.0.1:4247` and `0.0.0.0:4247` are
IPv4 addresses, so a client connects to the server's IPv4 address (or a name
that resolves to one); an IPv6 address is refused by Windows before SD sees it.
ssh on port 22 is the computer's own server and takes IPv6 as well.

**`remote.api on` lets the connection in at this computer only.** A router's
port forward, a cloud provider's firewall, or a firewall other than Windows
Firewall can still stop it, and SD does not see them; test from another network
before you rely on it (2.0-1). *Remote access and the machine* in the
Administrator set has the list.

**If you tunnel, stop.** `ssh -L 4247:127.0.0.1:4247 user@host` still works
but is no longer what the design expects. Point the
client straight at port 4247 on the server.

**Reaching the port from another computer is off unless you tick the box during
installation.** To change it afterwards, from an elevated prompt:

```
powershell -ExecutionPolicy Bypass -File "C:\Program Files\SD\api-firewall.ps1" -Open
powershell -ExecutionPolicy Bypass -File "C:\Program Files\SD\api-firewall.ps1" -Restrict
```

**To turn the API off altogether**, comment out the `APIPORT` line in
`C:\ProgramData\SD\sd.conf` and restart SD. With no `APIPORT` set, SD creates
no socket at all — "no API" is a real state, not just a firewall rule.

> **Declining the API at install time leaves no listener at all.** The
> installer writes an `sd.conf` with no `APIPORT` line, so nothing listens and
> there is no firewall rule to open. The API box is unticked by default.
> `remote.api on` puts a listener back.

## The connection is encrypted

**Every API connection — the network port and the local one alike — is wrapped
in TLS 1.3 before SD sends anything**, and the login is bound to that encrypted
connection. A machine sitting between a client and the server cannot read the
traffic or log in on the client's behalf, even by pretending to be the server.

**The client libraries do this automatically.** `sdclilib`, `sdclient` and the
BASIC `!sdclient` class all negotiate TLS themselves. A program linked against
an *older* copy of the library cannot connect at all: the server waits for the
encryption handshake and closes the connection after ten seconds of silence.
Relink it.

**The client library remembers each server's certificate.** The first time a
client library connects to a server it keeps that server's certificate; after
that it connects only to a server that presents the same one. This is *first
use* trust: the first connection is taken on trust, and every later one is
checked, so a machine in the middle cannot pose as the server and collect a
login to guess the password from offline.

| | |
|---|---|
| **What is kept** | the SHA-256 of the server's whole certificate, as 64 lower-case hex digits |
| **Where** | `%USERPROFILE%\.sdcore\known_servers`, or the file named by the environment variable `SD_KNOWN_SERVERS`; one line per server, `host:port` and the digits. A different port is a different server |
| **When it is checked** | right after the secure connection is made and before anything is sent — no login byte, no password |

**A changed certificate is refused**, with *"The certificate of host:port has
changed since the first connection (pinned ..., now ...). No password was sent.
If the server was reinstalled, remove the line for host:port from ... and connect
again."* Nothing
updates the file by itself and nothing asks you; **removing the line is the
remedy**, and only if you know why the certificate changed. **A file that cannot
be opened or written refuses the connection** ("cannot pin the server: cannot
open ...") rather than connecting unchecked, so a program that runs with no user
profile, such as a service, needs `SD_KNOWN_SERVERS` set to a file it may write.

**A server whose certificate was replaced is a different server to a client that
knew the old one** — for instance SD installed on a fresh data folder. The
client refuses it until its line is removed.

**What this does not cover.** The very first connection is trusted, as with
`ssh`: a machine in the middle at that moment would be remembered in the
server's place. **Programs that reach another SD with the `!sdclient` class or
SDNet do not go through the client library and are not pinned.** Use long API
passwords that are not reused elsewhere.

**A low-privilege Windows account, `sdrelay`, appears in Computer Management.**
The small helper program that ends the encryption for each connection
(`sdtlsrelay.exe`, beside `sd.exe`) runs as `sdrelay`, an account with every
privilege stripped, at low integrity, unable to sign in interactively and in no
group. SD's service creates it and removes it. **Leave it alone**: if it is
deleted by hand, every API connection is refused until the service is
reinstalled.

## Continued in

[API access: what a session may do](09a-api-access-what-a-session-may-do.html)
— what an API session may do, and the client libraries
