# Macaroni Rockets Memory Forensics

A standalone Windows memory forensics and injection-detection tool. No driver, no installer, no
runtime dependencies: one signed executable.

Built by a Norton, and free as America. 

<a href="https://www.kickstarter.com/projects/free-edr/cybersecurity-for-everyone-beyond-the-snapshot"><kbd>&nbsp;<img src="https://macaronirockets.com/assets/img/kickstarter/kickstarter-logo-k-green.png" alt="" height="20" align="absmiddle">&nbsp; <strong>Support Us on Kickstarter</strong>&nbsp;</kbd></a>

<img src="assets/nvidia-inception-program-badge-rgb-for-screen.png" alt="NVIDIA Inception Program" height="56">

Macaroni Rockets LLC is a member of NVIDIA Inception and of the Microsoft AI Cloud Partner Program.

## What it does

It sweeps running processes for in-memory tampering and, when it finds something, writes a
self-contained evidence bundle to its own data root. It is meant to be copied onto a machine you
already suspect, run once, and have its output collected.

Detection covers process hollowing, module stomping, PE-less executable regions, image-path
masquerading and lookalike image names. A sweep that finds nothing says so; a sweep that finds
something and cannot write evidence says that too, rather than reporting a clean result.

## Running it

```
mredr-forensics <command>

  scan [seconds]       one injection sweep, printed to the console
  capture <pid>        write an evidence bundle for a pid
  process-json <pid>   process identity as JSON, no disk writes at all
  cmdline <pid>        read a pid's command line from its PEB
  redact-test          prove the credential redactor still behaves
  env-check            show which inherited environment variables were replaced
  install-service      install as a LocalSystem service
  uninstall-service    stop and delete the service
```

### Capture needs LocalSystem, and says so when it does not have it

Writing an evidence bundle requires the LocalSystem account. This is not a convenience check: the
capture directory is created with a restrictive DACL that grants full access to SYSTEM and read
only to Administrators, because bundles contain other processes' command lines.

Run as an elevated Administrator, capture **fails closed** and reports
`captured 0, droppedNoDir 1` rather than silently writing nothing. Use `install-service` to get a
LocalSystem context:

```
mredr-forensics install-service
sc start MrEdrForensics
```

Process coverage also depends on `SeDebugPrivilege`. Without it the sweep can only examine a
handful of processes, so prefer the service.

## Where output goes

```
C:\ProgramData\MacaroniRocketsForensics\captures\
```

Each finding becomes a timestamped directory containing `finding.json`, `process.json`,
`modules.json` and `netstat.json`. Credential-shaped values are redacted from both the message and
the detail fields; an examined process's own command line is preserved, because that is the
evidence.

## Requirements

* Windows 10 or 11, x64. There is no 32-bit build and will not be one: the tool reads fixed 64-bit
  PEB offsets.
* No Visual C++ redistributable. The runtime is linked statically on purpose, because a forensics
  tool that needs a prerequisite installed on the host is useless on the host that needs it most.

## Verifying what you downloaded

The release asset is Authenticode signed. Check it before you run it:

```powershell
Get-AuthenticodeSignature .\mredr-forensics.exe | Format-List Status, SignerCertificate
```

You should see `Status : Valid` and:

```
Subject      CN=Macaroni Rockets LLC, SERIALNUMBER=26084735, O=Macaroni Rockets LLC,
             L=Atlanta, S=Georgia, C=US
Issuer       CN=SSL.com EV Code Signing Intermediate CA ECC R2
Thumbprint   2222C9EAD1E5FFD13B19F644A34CEA7B281F68F8
Digest       sha384, timestamped by SSL.com Timestamping Unit 2026 E1
```

Per-release file hashes are published in the release notes.

## Licence and warranty

Provided as-is, without warranty. Run it on systems you are authorised to examine.
