# ValidButWrong — Gemara onboarding evidence

**What this is.** A friction log produced with agent assistance on the first pass, from one newcomer journey through Gemara's
official onboarding: the tutorial *Write and validate your first control
catalog*, the FAQ, and the Control Catalog Guide, starting from
https://gemara.openssf.org/. The top finding (F-01) is worked into a
ready-to-propose documentation before/after: the tutorial never tells a
newcomer that "valid" means schema-valid only, so a catalog whose
assessment requirement contradicts its own objective still validates —
expected validator behaviour, unclear tutorial scope. Eight entries in
total: 0 blocking, 7 slowing, 1 cosmetic.

**When and with what.** Run 16 December 2026, 15:05–15:15 UTC+8.
Gemara schema v1.6.0 (`github.com/gemaraproj/gemara@v1.6.0`), CUE v0.15.4.
The tutorial installs CUE with `go install`; this machine had no Go
toolchain, so the official prebuilt CUE v0.15.4 linux/amd64 release binary
was used instead — that detour is itself friction entry F-02. The binary
actually run is stated separately from the CUE version the documentation
displayed on recheck, which was inconsistent across pages and readings
(see F-02).

**Reproduce it.** Every entry in `FRICTION-LOG.md` carries the exact
command and output. The YAML files are in `work/`; validate any of them
with:

```console
cue vet -c -d '#ControlCatalog' github.com/gemaraproj/gemara@v1.6.0 work/<file>.yaml
echo $?
```

**Claim boundaries.** This is one newcomer journey, not a usability study.
It was an agent pre-run: each friction entry is written so the applicant
can reproduce it personally before citing it, and entries he cannot
reproduce should be dropped. No professional GRC experience is claimed.
Published as applicant evidence on 16 December 2026; not posted as an issue or PR, and not sent to mentors.
