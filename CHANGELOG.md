# Changes to RHEL8STIG

## Based on STIG V2R8

### 2026 December - Audit binary syver 0.16.0, role fixes

- **The audit binary is now syver v0.16.0, replacing goss v0.5.0.** [syver](https://github.com/krameff/syver)
  is the signed continuation of the krameff goss fork and reads the same goss audit content
  unchanged. `audit_bin_version` pins the v0.16.0 release and its published checksums, `audit_bin`
  is now `/usr/local/bin/syver`, and the download URL lowercases the architecture to match syver's
  asset names. `audit_bin_url` is now built from the new `audit_bin_release_url`. A full audit run
  gives the same result for every test under syver v0.16.0 as under goss v0.5.0
- **`audit_bin_verify_signature` (default false) verifies the release before the download.** It
  fetches the release `SHA256SUMS`, its signature and the signing key from `audit_bin_release_url`,
  verifies the signature with gpg from the base OS against `audit_bin_signing_key_fingerprint`, and
  checks that the signed file lists the pinned checksum. gpg 2.2 on RHEL 8 verifies the Ed25519
  release key, including under the FIPS crypto policy; a host booted in FIPS mode is untested
- **The sshd settings could stay non-compliant in `sshd_config` while the play reported them set.**
  The fourteen tasks that write a value there (RHEL-08-010040, RHEL-08-010200, RHEL-08-010201,
  RHEL-08-010500, RHEL-08-010520 to RHEL-08-010522, RHEL-08-010550, RHEL-08-010830, RHEL-08-020330,
  RHEL-08-020350, RHEL-08-040161, RHEL-08-040340 and RHEL-08-040341) each had one of these gaps:
  - `lineinfile` rewrites only the last line its pattern matches, and the pattern also matched
    the commented defaults, so an earlier active line kept its value, and sshd uses the first one.
  - Several patterns required a space after the keyword, so `PermitRootLogin=yes` or an indented
    line was not matched.
  - RHEL-08-010201's pattern ended in a stray `'`, so it never matched.
  - A value written at the end of a file that ends in a `Match` block applied only to that block.
  - RHEL-08-010040 and RHEL-08-040341 changed the file without restarting sshd.
  - RHEL-08-040340 only changed an existing `X11Forwarding yes` line.

  Each task now first comments out every active line, in the sections that apply to every
  connection, whose value differs from the one the role sets. That is the lines above the first
  `Match` block and those after each `Match all`, which prelim counts. It accepts `=` and
  leading blanks. The task then writes the value before the first other `Match` block, and
  notifies the sshd restart. A `Match` block's own override is left alone, and a second run
  changes nothing. On planted files, `sshd -T` now reports all fourteen values compliant where
  the old tasks left up to four non-compliant or failed
- **RHEL-08-010120 never found an account to lock.** Its scan was `grep -v ":$6$"` in double
  quotes, so the shell expanded `$6` and the pattern removed every line; with
  `rhel8stig_disruption_high` on, no account was locked and the play reported `ok`. It now uses
  `grep -vF ':$6$'`. The lock skips `root`, `ansible_user` and the `SUDO_USER` running the play,
  so the role cannot lock out its own connection. The warning names RHEL-08-010120
- **RHEL-08-010460 removed only `/etc/ssh/shosts.equiv`.** The check text searches the whole file
  system with `find / -name shosts.equiv`. The task now runs that search and removes every file
  found, as RHEL-08-010470 already does for `.shosts`
- **Collected audit output could go missing without a warning, and the `copy` method never
  worked.** The fetch ran with `changed_when: true` and `failed_when: false`, so a file that was
  not transferred still reported success and the `FETCH_AUDIT_FILES` warning never fired. The fetch
  now runs with the play's privilege inside a `block`. Any failed file, including one of the two,
  raises the warning from `rescue` and the run continues. The `copy` method passed `flat`, which
  `ansible.builtin.copy` does not accept, and read the source from the controller. It now copies
  on the managed node with `remote_src`
- **`defaults/main/main.yml` is laid out by task file, and every setting is described.** After
  the role-wide sections (metadata, scope and risk, host environment, run behavior, audit, prelim),
  there is one section per task file in the order `tasks/main.yml` runs them. Each lists its rule
  toggles in task order, then the settings that file reads, each with what it sets and the STIG
  limit where there is one. Seven toggles that sat under the wrong CAT heading, such as
  RHEL-08-010275 and RHEL-08-040010, now sit with their own task file. No variable is renamed, and no
  value changes; a parsed comparison of the old and new files confirms it, across all 369
  toggles and 138 settings
- RHEL-08-010430's task names began with a space, so tools that match the `MEDIUM |` prefix
  missed the control. The space is removed
- **The RHEL 8.1 and earlier faillock controls fought over the same lines.** RHEL-08-020010 wrote
  its `pam_faillock.so preauth` line with two spaces before `fail_interval`, while the six controls
  sharing that line wrote one, so every run rewrote it twice. RHEL-08-020014's `account` regexp was
  missing a backslash (`requireds+`) and never matched, and RHEL-08-020016 matched only the role's
  own column spacing. With RHEL-08-020010 disabled, on authselect-spaced files 020014 added a second
  `account` line and 020016 added new `preauth` and `authfail` lines beside the old `deny=` ones.
  All seven now render the same line and match on `\s+`
- **RHEL-08-020011 and RHEL-08-020013 appended a second setting** to `/etc/security/faillock.conf`
  when the existing one was written `deny=4` or `#deny = 3`, leaving the old value beside the new.
  They now use the `(?i)^#?\s*<key>\s*=` form the other `faillock.conf` controls already use
- **RHEL-08-030610 left custom audit rules files readable by group and others.** The loop's third
  item was the whole list of files found in `/etc/audit/rules.d/`, so the `file` task received a
  list as its path, reported `ok`, and changed nothing; only `rules.d/audit.rules` and
  `auditd.conf` were set. The loop now covers `auditd.conf` and every `*.rules` file in `rules.d`.
  On planted `0644` files the old task left `custom.rules` and a second rules file unchanged; the
  new one sets both to `0600`
- Tags and names now match the V2R8 XCCDF where they did not: 30 tasks gain the second CCI the
  benchmark lists (for example CCI-004066 on fourteen password controls between RHEL-08-020110 and
  RHEL-08-020280), the `/dev/shm` missing-mount warning (RHEL-08-040120 to RHEL-08-040122) carries
  its CCI, SRG, `SV-` and `V-` tags, RHEL-08-010690 its SRG, and RHEL-08-030610 the benchmark's
  SRG-OS-000063-GPOS-00032. The names of RHEL-08-010379, RHEL-08-010383 and RHEL-08-010384 keep the
  benchmark's quotes

- **RHEL-08-010370 and RHEL-08-010371 left GPG checking off when a line was spaced or indented, and
  checked only the last line of each repository file.** The tasks matched `gpgcheck=` and
  `localpkg_gpgcheck=` only at the start of a line with no space before `=`, so `gpgcheck = 0` or an
  indented `gpgcheck=0` (which dnf reads as a continuation of the line above and turns GPG checking
  off) stayed in place while a second line was appended. For repository files, `lineinfile` replaced
  only the last `gpgcheck` line in each file, so the other sections of a multi-section file kept
  their value, and a section with no `gpgcheck` was never given one. Each control now sets every
  active line that is not `1` (`localpkg_gpgcheck`: `1`, `true` or `yes`) to `1` at any indentation,
  adds the key where it is missing (to `[main]`, or to each repository section), and leaves enabled
  lines as they are. On Rocky 8 with those lines planted, the old tasks left dnf's effective
  `gpgcheck` off and both controls failing the audit; the new ones turned it on and fixed both,
  check mode wrote nothing, and a second run changed none of them

- **Task labels now match what each task does.** Six tasks or blocks labeled PATCH, and ten tasks
  inside them, only audited or warned: RHEL-08-010019, RHEL-08-010270, RHEL-08-010320,
  RHEL-08-010351, RHEL-08-010690 and RHEL-08-010720. They are now labeled AUDIT, or WARN where they
  only warn. The RHEL-08-040010 task that disables the EPEL repository was labeled WARN and is now
  PATCH. Only the label in each task name changed

- **RHEL-08-010740 and RHEL-08-010741 acted on system directories when a host had no interactive
  users** (ansible-lockdown/RHEL8-STIG#413). Both matched each account's UID with `is search()`
  against the joined list of interactive UIDs, so an empty list matched every account, including `/`
  and `/usr/bin`; one user also matched longer UIDs such as 10001, and two or more matched none.
  Both now need the UID to be at least `min_int_uid` and an exact member of the list. RHEL-08-010741
  no longer regroups a whole home directory: it changes only files whose group the owner is not a
  member of, so files in a shared group the owner belongs to keep their group

- **RHEL-08-010275 broke BIND when enabled** (ansible-lockdown/RHEL8-STIG#406). It wrote an INI
  `[options]` section into `/etc/named.conf`, which `named-checkconf` rejects, and set the file's
  group to `root`. It now adds the `include "/etc/crypto-policies/back-ends/bind.config";` line
  inside the `options` block, validates the file with `named-checkconf`, keeps the file's group, and
  reloads named only when it is running. It stays behind `rhel8stig_disruption_high`

- **Ten daemon settings were written without restarting the daemon**
  (ansible-lockdown/RHEL8-STIG#422). RHEL-08-030010, RHEL-08-030040, RHEL-08-030060, RHEL-08-030061,
  RHEL-08-030090, RHEL-08-030730, RHEL-08-030731, RHEL-08-020290, RHEL-08-030741 and RHEL-08-030742
  now notify rsyslog, auditd, sssd or the time service. RHEL-08-030730 also removes any other
  `space_left` value, so a file no longer ends with both `space_left = 75` and `space_left = 25%`.
  RHEL-08-010020 set the FIPS policy with `changed_when: false`, so the reboot it needs was never
  flagged; it now reports the change and flags the reboot

- **RHEL-08-040120, RHEL-08-040121 and RHEL-08-040122 never ran** (ansible-lockdown/RHEL8-STIG#423).
  They looked for `/dev/shm` in the Ansible mount facts, which leave out tmpfs mounts, so a host
  whose `/dev/shm` lacked `noexec` stayed that way and the play reported no mount. They now read
  `/dev/shm` with `findmnt`, write one `/etc/fstab` entry carrying every enabled option, and remount
  when the live options lack one. RHEL-08-040123 now remounts `/tmp` rather than `/var/tmp`

- **Five tasks passed shell syntax to `command`** (ansible-lockdown/RHEL8-STIG#415). RHEL-08-040140
  enabled USBGuard over an empty `rules.conf`, because `usbguard generate-policy >
  /etc/usbguard/rules.conf` wrote nothing; it now generates the policy only when `rules.conf` is
  missing or empty, writes it, and restarts USBGuard, keeping an existing policy. RHEL-08-030601
  never saw a missing `audit=1`, and now also adds it to `GRUB_CMDLINE_LINUX` in `/etc/default/grub`
  as the fix text asks. RHEL-08-040010 failed the play when `rhel8stig_epel_required` was set and
  EPEL was absent. RHEL-08-010680 read `dns` from any `nsswitch.conf` line and printed its fix
  instead of running it; it now reads only the `hosts:` line and empties `/etc/resolv.conf` behind
  `rhel8stig_disruption_high`, warning otherwise. The home directory discovery failed silently, so
  RHEL-08-010770 never ran; it now works, also with `rhel8stig_auto_mount_home_dirs`

- **The audit log tasks broke on a tab or extra spaces in `log_file`**
  (ansible-lockdown/RHEL8-STIG#427, ansible-lockdown/RHEL8-STIG#409). Each of RHEL-08-030070 to
  RHEL-08-030120 and RHEL-08-030660 parsed `auditd.conf` itself with `cut` or `awk`, so
  `log_file<TAB>=<TAB>...` failed the play at RHEL-08-030080. One discovery now reads the last
  active `log_file` at any spacing and falls back to `/var/log/audit/audit.log`. RHEL-08-030070 set
  `o-x,go-rwx`, which left the owner's execute bit; it now sets `a-x,go-rwx`

- **RHEL-08-030640 set the owner instead of the group** (ansible-lockdown/RHEL8-STIG#411), so an
  audit tool group-owned by another group stayed that way. It now sets `group: root`

- **Remote logging sent audit records in plaintext** (ansible-lockdown/RHEL8-STIG#417).
  RHEL-08-030710 and RHEL-08-030720 wrote their TLS directives after the forwarding line, where
  rsyslog ignores them, and the default `@` forwarded over UDP. The directives now go before the
  forwarding line, misplaced ones are moved, each change is checked with `rsyslogd -N1`, and rsyslog
  restarts (RHEL-08-030720 restarted auditd). `rhel8stig_remotelog_server` now defaults to empty,
  which skips forwarding with a warning, the `10.10.10.10:9999` placeholder line written by earlier
  releases is removed, and `rhel8stig_remotelog_server_protocol` defaults to `@@`, the TCP form the
  check text greps for

- **RHEL-08-030603 changed `AuditBackend` without restarting USBGuard**
  (ansible-lockdown/RHEL8-STIG#432), and created `usbguard-daemon.conf` on hosts without USBGuard.
  It now edits the file only when it exists and restarts USBGuard only when it is running

- **The AIDE controls missed their database and failed their own check**
  (ansible-lockdown/RHEL8-STIG#428, ansible-lockdown/RHEL8-STIG#414). The `aide.conf` template ran
  only when both RHEL-08-040300 and RHEL-08-040310 were enabled; either one now writes it.
  `Build_aide_db` was notified only by tasks that never report a change, so a missing database and
  `rhel8stig_aide_db_recreate` did nothing; installing AIDE, a missing database or the recreate flag
  now builds it. The check failed the play on return codes 2, 3 and 6, which mean only that files
  changed, and its warning never ran; it now accepts 0 to 7 and records the warning. The age-based
  rebuild and `rhel8stig_aide_db_file_age` are removed

- **The password age and inactivity controls raised stricter values and missed accounts**
  (ansible-lockdown/RHEL8-STIG#433, ansible-lockdown/RHEL8-STIG#426). RHEL-08-020200 replaced a
  stricter `PASS_MAX_DAYS`; it now keeps any value from 1 to
  `rhel8stig_login_defaults_pass_max_days` (60). RHEL-08-020210 skipped locked accounts and accounts
  with an empty, zero or negative maximum; it now covers root and every interactive UID with one of
  those values. V2R8 also hard-coded 60 in the account task; it now uses the variable.
  RHEL-08-020260 left 135 or a missing value and raised 14 and 0 to 35; it now reads the last active
  `INACTIVE` and sets the new `rhel8stig_user_inactive_days` (35) only when the value is missing,
  not a number, or higher

- **RHEL-08-020300 left conflicting `dictcheck` settings** (ansible-lockdown/RHEL8-STIG#434). It
  replaced only the last match in `pwquality.conf` and never read `pwquality.conf.d`, and failed
  when the main file was missing. It now removes `dictcheck` from the snippets and conflicting lines
  from the main file, then sets the line, creating the file if needed

- **RHEL-08-020090 wrote the certmap keys to the wrong sections** (ansible-lockdown/RHEL8-STIG#425).
  Its `lineinfile` loop was not scoped to a section, so it kept the old maprule, rewrote another
  certmap's matchrule and never wrote `domains`. It now sets each key in `rhel8stig_sssd_certmap`
  with `ini_file` and restarts sssd. The `rhel8stig_sssd_matchrule` default drops its leading `=`; a
  leading `=` in an override is still stripped

- **The GNOME screensaver controls failed or overwrote the file** (ansible-lockdown/RHEL8-STIG#408,
  ansible-lockdown/RHEL8-STIG#424). RHEL-08-020082 nested its `lineinfile` inside a `copy` key, so
  every run with `rhel8stig_gui: true` failed. RHEL-08-020031 used `copy`, which removed every other
  key from `00-screensaver`. RHEL-08-020031, and the missing-key paths of RHEL-08-020030 and
  RHEL-08-020060, now set their key with `ini_file`, and RHEL-08-020082 creates `locks/session`

- **RHEL-08-020352 never removed a umask** (ansible-lockdown/RHEL8-STIG#412). It looped over a
  variable that does not exist. It now removes every umask statement other than 077 from the users'
  initialization files, skipping `.bash_history`, as the fix text says

- **RHEL-08-010690 failed with an undefined variable and was off by default**
  (ansible-lockdown/RHEL8-STIG#416). It now runs with its own toggle and warns with each search path
  outside the user's home directory, without editing files. `rhel8stig_change_user_path` is removed

- **The library directory controls failed or listed the wrong directories**
  (ansible-lockdown/RHEL8-STIG#429, ansible-lockdown/RHEL8-STIG#430). RHEL-08-010331 parsed `ls`
  output and failed on any finding; it now finds group- or other-writable directories with the check
  text's `find`, without `-L`, and applies `go-w` when `rhel8stig_disruption_high` is true, warning
  otherwise. RHEL-08-010351 listed contents by UID rather than directories by group; it now warns
  with each directory not group-owned by root

- **A warning now names the IPv6 controls skipped on a host with IPv6 on**
  (ansible-lockdown/RHEL8-STIG#431), when `rhel8stig_ipv6_required` is false. `rules/tag.py`, an
  ansible-lint rule nothing loaded, is removed (ansible-lockdown/RHEL8-STIG#420). These reports came
  from @karlg100, thank you

- **`/boot/efi` stayed without `nosuid` and `nodev` (RHEL-08-010572, RHEL-08-010580).** Both tasks
  skipped a vfat `/boot/efi`, and the RHEL-08-010572 task rebuilt the fstab entry from the live
  mount options. Both now add the option to the existing `/boot/efi` line in `/etc/fstab` and
  remount it, so the device and the other options stay as written

- **RHEL-08-010770 and RHEL-08-020180 left root out.** Root's initialization files now get
  `g-wx,o-rwx`, and root gets a minimum password age of 1 day even when its password is locked. SCC
  fails both controls on root

- **The GRUB password check accepted any value except the shipped default.** It now also requires
  the `grub.pbkdf2.sha512.<rounds>.<salt>.<hash>` form that `grub2-mkpasswd-pbkdf2` prints, so a
  placeholder stops the play before RHEL-08-010140 and RHEL-08-010150 write an unusable `user.cfg`

- **The EC2 pipeline is one workflow on `pull_request`, and every action is pinned by SHA.**
  `devel_pipeline_validation.yml` and `main_pipeline_validation.yml` are replaced by
  `lockdown_workflow.yml`, which covers `devel`, `benchmark*`, `main` and `latest`. It triggers on
  `pull_request` instead of `pull_request_target`, so code from a fork no longer runs with the
  repository's secrets (ansible-lockdown/RHEL8-STIG#418), and the EC2 job runs only for pull
  requests from this repository that Dependabot did not open. Actions use exact versions
  (`checkout@v7.0.1`, `upload-artifact@v7.0.2`, `configure-aws-credentials@v6.3.3`, which was on
  `@main`), `.github/workflows/actions.lock` pins each to a commit SHA, and Repo QA runs
  `gh actions-lock --verify` and reads the ansible-lint and yamllint versions from
  `.pre-commit-config.yaml`. Dependabot checks the actions weekly; its minor and patch updates, and
  the pre-commit.ci autoupdate, merge into `devel` once the required checks pass. A new `badge` job
  publishes the pipeline result for the target branch, the Tofu destroy step runs unless
  `ENABLE_DEBUG` is `true` (ansible-lockdown/RHEL8-STIG#421), and the first-time contributor
  greeting is gone. The README's three pipeline badges now read the per-branch badge files and
  link to `lockdown_workflow.yml`

- **A host already on plain `FIPS` kept failing RHEL-08-010290 and RHEL-08-010291
  (ansible-lockdown/RHEL8-STIG#407).** RHEL-08-010020 set `FIPS:STIG` only when the policy did not
  contain `FIPS`, so a host on plain `FIPS` stayed there, and on RHEL 8 that back end still offers
  CBC ciphers and `hmac-sha1` to SSH. The two SSH tasks matched `-oMACS=MACs=...` against the
  back end, so their edit never applied and they reported ok; an edit there would not last anyway,
  because `update-crypto-policies` rewrites the file. `combined_crypto_policy_config` is now
  `FIPS:STIG` (it was `FIPS`, so with `rhel8stig_disruption_high` true the crypto policy handler,
  which RHEL-08-010270 notifies when the policy is not fully applied, set a `FIPS:STIG` host back to
  plain `FIPS` and brought CBC and `hmac-sha1` back to SSH), RHEL-08-010020
  sets it whenever the policy differs, and sets it again when `STIG.pmod` changes. A host on another
  subpolicy, such as `FIPS:OSPP`, now moves to `FIPS:STIG`. RHEL-08-010290 and RHEL-08-010291 now
  compare the back end with `rhel8stig_ssh_macs` and `rhel8stig_ssh_ciphers` and warn on a
  difference, or reinstall the crypto policies when `rhel8stig_disruption_high` is true.
  Subpolicies in `rhel8stig_additional_fips_crypto_subpolicies_list` are appended after `STIG`

- **The banner passed to the audit did not match the banner the role writes.** The audit settings
  file carried its own copy of the banner, with the colon after "conditions" missing, so the
  RHEL-08-010040 and RHEL-08-010060 audit tests could not pass. It is now `rhel8stig_logon_banner`
  split into its paragraphs, each with its whitespace collapsed, which for the default banner are
  exactly the DISA paragraphs whether or not `rhel8stig_workaround_for_disa_benchmark` is set

### 2026 November - Community Updates

- **Check mode changed the system.** RHEL-08-010020 ran `update-crypto-policies --set` and
  RHEL-08-020210 ran both `chage` calls with `check_mode: false`, so a `--check` preview switched
  the crypto policy and reset password aging on accounts. Those three tasks now honor check mode;
  the AUDIT reads that feed them keep `check_mode: false`. RHEL-08-010140 and RHEL-08-010150 set
  `diff: false`, as `--diff` printed the GRUB2 password hash. The audit is skipped with a warning
  under `--check`, since the binary and content are only downloaded in a real run and the
  pre-audit assert failed before any remediation
- **RHEL-08-040090 rewrote and reloaded the firewall on every run, and failed on a fresh host.**
  Copy mode read only `/etc/firewalld/zones/<zone>.xml`, which does not exist until that zone is
  changed, so a fresh host stopped at the copy. Where it did exist, every run copied it over the
  amended zone, amended it again, reloaded firewalld and set the default zone. The new zone is now
  written in one step from the source, falling back to `/usr/lib/firewalld/zones`, with
  `target="DROP"` and the custom short name, replacing any target the source carried. The default
  zone is set in `firewalld.conf`, firewalld reloads only when the zone or the default changed, and
  the branch for Ansible older than 2.10 is removed. With copy mode off, the allow list reached the
  loop as a single item, so no service or port was applied and the zone was left `DROP` with nothing
  allowed, not even `ssh`. Each entry is now applied: `<port>/<proto>` or a port range is a port,
  anything else a service name, so hyphenated services such as `dhcpv6-client` work.
  Reported in ansible-lockdown/RHEL8-STIG#387, thank you @karlg100
- **RHEL-08-010580 failed once every mount had `nodev`.** The `grep --invert-match 'nodev'` in its
  mount discovery exits 1 when nothing is left, and with `pipefail` that failed the play, including
  on the run after the control had remediated the host. Exit 1 is now accepted as nothing to fix.
  Reported in ansible-lockdown/RHEL8-STIG#397, thank you @joeknock90

### 2026 October - Community Updates

- **the molecule workflow now gates on idempotence.** It previously ran
  `create -> converge -> verify -> destroy`, deliberately skipping the idempotence step because
  converge #2 was a known non-zero-change run. Every cause is fixed in this release: the mount
  controls rebuilding `opts` from `defaults`, the 46 audit-rule controls forcing a change through a
  debug task, RHEL-08-040290 rewriting an already-correct Postfix setting, the harness setting the
  root password with an unpinned salt, and the audit stage carrying no exclusion tag. Measured from
  a cold `destroy` plus `converge`: `ok=191 changed=75 failed=0`, then idempotence
  `ok=170 changed=0 failed=0`. A second converge changing anything is now a regression rather than
  an expected outcome. Note this must be run from an ansible-core 2.16 environment; see
  `molecule/default/README_Molecule+Ansible216.md`

- **79 task names did not match the benchmark title.** The text after `PATCH |` or `AUDIT |` is what
  an operator sees in playbook output and what a reviewer matches against the STIG, and it had
  drifted across 38 controls. Some were wording the benchmark has since revised, such as
  RHEL-08-010151 reading `emergency or rescue modes` where V2R8 says `rescue mode`, and
  RHEL-08-010200 reading `are terminated at` where it says `terminate after`. Others were spacing,
  including RHEL-08-010170 reading `RHEL8` rather than `RHEL 8`. Names now carry the benchmark title
  with its quotation marks removed; the severity prefix, the `PATCH`/`AUDIT`/`WARN` verb and the
  trailing step qualifiers are preserved. No task logic, tag, condition or module argument is touched

- **RHEL-08-040120, RHEL-08-040121 and RHEL-08-040122 were one task that discarded existing mount
  options.** The three were folded into a single `ansible.posix.mount` whose `opts` were built as
  `defaults` plus a ternary per control, replacing whatever `/dev/shm` already had rather than
  adding to it. Being one task also meant disabling any one toggle still re-applied the other two,
  and the task remounted on every run. They are now three tasks, each gated on its own toggle and on
  the option not already being present, each preserving `item.options` from
  `ansible_facts['mounts']`. A warning covers the case where there is no `/dev/shm` mount at all.
  Community pull request ansible-lockdown/RHEL8-STIG#386 fixed the equivalent pattern in `RHEL-08-010xxx.yml`; this one is in a
  different file and was untouched by it

- **the benchmark facts template failed when the post-remediation audit had not run.** It rendered
  `audit_summary = {{ post_audit_results }}` with no guard, and that variable is set only by
  `tasks/post_remediation_audit.yml`. The block around it is gated on `create_benchmark_facts` alone,
  so any host where the audit had not run failed outright. The template now omits the line rather
  than failing when the variable is undefined

- **the molecule idempotence gate could not pass.** Running the pre- and post-remediation audits
  executes goss and the fetch step moves the resulting files, so they report changed on every pass.
  The exclusion tag is applied where the audit stage is imported rather than on the individual
  commands, and includes `Show Audit Summary` because the `audit_results` default interpolates
  `pre_audit_results`, which only the audit stage sets

- **audit configuration could not be overridden from inventory.** `vars/audit.yml` was loaded with
  `include_vars`, which sits at precedence 18 and outranks inventory group vars, play vars and host
  vars, so any value a user set for `audit_git_version` or the other audit settings was silently
  discarded. `defaults/main.yml` is now the directory `defaults/main/`, the audit settings move to
  `defaults/main/audit.yml` at defaults precedence, and the `include_vars` task is removed. This also
  fixes `audit_bin` being undefined when `setup_audit` is false, since that file no longer loads
  behind a toggle
- the benchmark version string moves from `v2r8` to the dotted `v2.8.0`, paired with a new
  `benchmark_v2.8.0` branch on RHEL8-STIG-Audit. `benchmark_v2r8` is left in place and unchanged, so
  anything still pinned to the old string keeps resolving. The benchmark revision is unchanged; this
  is a version string format change, not a release upgrade
- the Repo QA workflow pin moves from checker release 2.8.1 to 2.8.4. 2.8.1 resolves the role's
  defaults as the single path `defaults/main.yml` and exits 1 when absent, so the directory split
  above would fail the workflow before any check ran
- `.qa_baseline.json` regenerated against 2.8.4; it was produced by 2.8.1 and did not cover what the
  newer checker reports. It now carries 7 findings rather than 13: three `complexity[tasks]`
  warnings on task files that were already oversized, and four audit-template warnings that name the
  goss variable keys the bridge emits rather than variables it references. No finding was baselined
  that could be fixed instead
- `templates/ansible_vars_goss.yml.j2` renamed to `templates/lockdown_audit.yml.j2`, matching the
  sibling roles in the STIG RHEL Fleet. This was the one checker finding that was a real defect rather than a
  false positive, so it is fixed rather than baselined
- the parent company name is Quantum Sky, not Tyto Athene. Renamed in `LICENSE`, `meta/main.yml` and
  the `company_title` in `vars/main.yml`
- `.pre-commit-config.yaml`: gitleaks `v8.30.0` to `v8.30.1` and ansible-lint `v26.4.0` to `v26.9.0`,
  with the workflow's installed ansible-lint raised to match so CI and the local hook agree
- **`collections/requirements.yml` modernized to the Galaxy form without losing its safety.** It
  cloned each collection from GitHub with `type: git` and an exact tag, which needs git at install
  time and froze the role on releases that are now nine patch versions old. It now uses the Galaxy
  form the rest of the STIG RHEL Fleet uses, but with an upper bound rather than an open floor:
  `>=11.4.0,<12.0.0` for community.general and `>=2.26.0,<3.0.0` for community.crypto.

  The bound is load-bearing. This role manages RHEL 8 targets over `/usr/libexec/platform-python`
  3.6, the only interpreter on RHEL 8 and Rocky 8 carrying the dnf Python bindings, and
  community.general 12.0.0 and community.crypto 3.0.0 rewrote their modules to open with
  `from __future__ import annotations`, a SyntaxError there. Ansible copies module source to the
  target and executes it, so this fails on the managed node rather than the controller. An open
  floor as used elsewhere in the STIG RHEL Fleet would resolve to community.general 13.5.0 today and break
  every run.

  Verified by installing from the file: it resolves to community.general 11.4.9 and
  community.crypto 2.26.9, nine patch releases newer than the previous exact pins. Verified the
  boundary too: 11.4.9 carries the breaking import in 0 of its 575 modules, 12.0.0 carries it in
  574, and all three modules this role uses - `ini_file`, `pamd` and `sefcontext` - are clean at
  11.4.9 and break at 12.0.0


- **RHEL-08-040290 rewrote an already-correct Postfix setting on every run**
  (ansible-lockdown/RHEL8-STIG#391). The control ran `postconf -e` unconditionally with
  `changed_when: true`, giving `main.cf` a new inode and mtime each pass. It now reads the current
  value with `postconf -h` and only writes when it differs, comparing an exact normalised list
  rather than a substring
- **RHEL-08-010570, 010571 and 010572 discarded existing mount options** (ansible-lockdown/RHEL8-STIG#385). Each built `opts`
  as `defaults` plus a ternary, replacing whatever the mount already had. On /home that removed
  `noexec` on every repeat run. They now preserve `item.options` and are guarded on the option not
  already being present
- **RHEL-08-010590 wrote stale mount options back.** RHEL-08-010570 remounts /home with
  `state: mounted`, so `ansible_facts.mounts` is stale by the time 010590 reads `item.options`. It
  re-gathers mount facts first, so it no longer undoes the `nosuid` that 010570 just set
- **46 audit-rule controls forced a change on every run** (ansible-lockdown/RHEL8-STIG#392). Each used a `debug` task with
  `changed_when: true` notifying a handler that rewrote `99_auditd.rules`. They now set a
  `rhel8stig_audit_rules_requested` fact, and a single task at the end of the file applies the
  template when any control requested it. The `Update auditd` handler is removed, its work having
  moved into that task
- **RHEL-08-030360 never applied at all.** It was a `debug` with a `notify` but no `changed_when`,
  and a debug task reports ok rather than changed, so the notify never fired and its `init_module`
  audit rule was never written. The conversion above fixes it as a side effect
- RHEL-08-030655 writes `50_cron.rules` with `lineinfile` rather than the shared template, so it is
  not part of that conversion. It now notifies `Restart auditd` directly, the handler that survives
- the benchmark facts task is excluded from molecule idempotence testing (ansible-lockdown/RHEL8-STIG#382); it templates a file
  whose `Benchmark_run_date` is recomputed on every run

These correct the same defects as the community pull requests merged into the public `devel` branch
(ansible-lockdown/RHEL8-STIG#383, ansible-lockdown/RHEL8-STIG#386, ansible-lockdown/RHEL8-STIG#389, ansible-lockdown/RHEL8-STIG#390), applied here to the V2R8 content.
Thank you @karlg100 for the issues and pull requests.


- **molecule now runs on the self-hosted runner**, the same one the pipeline workflows already use,
  rather than a GitHub-hosted one. Those pipelines are AWS and tofu runs that need no container
  runtime, so the workflow probes for a usable Docker daemon with `docker info` and installs one
  from the distribution's repositories only when that probe fails. A provisioned runner pays a
  single extra command. The runner must still permit privileged containers with `cgroupns: host`
  and a `/sys/fs/cgroup` bind mount, which no workflow step can grant
- **`actions/setup-python` cannot resolve an interpreter on that runner.** It reads a tool cache or
  `actions/python-versions`, and a self-hosted Rocky host has neither, so it fails with
  `The version '3.12' with architecture 'x64' was not found for rocky 10.2` and the suite never
  reaches molecule. The workflow now selects the interpreter the runner already ships and installs
  into a job-scoped virtualenv, leaving the shared runner's system Python alone. The destroy step
  is guarded on molecule being present, so a failure before the virtualenv exists no longer
  surfaces as a misleading `command not found`

- **the pre-remediation audit checks named goss where the role means any audit binary.** The task
  tests `audit_bin`, which is configurable, but the register, the assert message and two task names
  all said "goss". `prelim_goss_available` is now `prelim_audit_bin_available` and the wording
  refers to the audit binary. Deliberately unchanged: the `goss_template` tag, which is published
  and would break `--tags goss_template` for anyone using it, and `goss.yml`, which is a real
  filename
- **the README pointed at the old goss organisation while the role already downloaded from the
  fork.** `audit_bin_url` has fetched the binary from `github.com/krameff/goss` for some time, but
  the `[goss]` link in `README.md` still sent readers to `github.com/goss-org/goss`, so the
  documented source and the real one disagreed. The link now matches what the role actually uses

- **RHEL-08-010382 never removed a blanket sudo grant.** Its regexps `ALL ALL=(ALL) ALL` and
  `ALL ALL=(ALL:ALL) ALL` left the parentheses unescaped, so they were regex groups that never match
  the literal line, and the control reported ok while the grant stayed. They now escape the
  parentheses, tolerate any whitespace and anchor to the start of the line, so commented lines and
  `root` or `%wheel` grants are untouched
- **RHEL-08-040171 never cleared an existing Ctrl-Alt-Delete binding.** Its audit ran
  `grep -r logout /etc/dconf/db/local.d/*` through `ansible.builtin.command`, where the glob does not
  expand, so the edit branch never ran; had it run, it used grep's `file:line` output as a path. It
  now lists the matching files and edits each. It also never notified `Dconf update`, so the setting
  did not reach the dconf database, and that handler only ran with
  `rhel8stig_always_configure_dconf`. The handler now runs whenever dconf is installed; every other
  task notifying it is already gated on that toggle, so only this control changes behavior
- **RHEL-08-020090 wrote a `matchrule` without the `<SAN>` the fix text gives.**
  `rhel8stig_sssd_matchrule` is now `=<SAN>.*EDIPI@mil`, and the task replaces any existing
  `matchrule` line rather than matching on the value, which would have appended a second line on a
  host carrying the old one
- **Four display-only tasks reported a change on every run.** The three `RHEL-08-040030` findings
  messages and the reboot-skipped warning are `debug` tasks that only print, yet carried
  `changed_when: true`. They now carry `changed_when: false`
- three controls carried a wrong tag in place of their benchmark ID: RHEL-08-020331 had the stale
  `V-244540` rather than `V-268322`, RHEL-08-010800 the truncated `V-23032` rather than `V-230328`,
  and RHEL-08-040132 `SV-230520r958804_ruleule` rather than `SV-230520r958804_rule`
- **Repo QA now runs on the self-hosted runner** with the interpreter the runner ships, in a
  job-scoped virtualenv, the same change molecule already made. The pipeline workflows move from
  `actions/checkout@v6.0.2` to `@v7`

## 2026 August - Contributing guide and README refresh

- replaced `CONTRIBUTING.rst` with `CONTRIBUTING.md`, carrying the current Ansible-Lockdown
  contributing guide. It adds the approved-contributor model for pull requests, keeps issues open to
  everyone, and retains the DCO 1.1 text and the GPG plus Signed-off-by requirements
- `README.md`: added a Contributing section pointing at `CONTRIBUTING.md`, and refreshed the
  Community Contribution section, which still described the previous open pull request workflow and
  so contradicted the new guide
- `README.md`: removed the decorative emoji from headings, and switched the social badge from
  `twitter.com` to `x.com`

## STIG V2R8 - 2026 August - Molecule CI, Repo QA CI and lint hygiene

- added `.github/workflows/molecule.yml`: runs the `default` scenario end to end (create, converge, verify, destroy) on pull requests to `latest` and `benchmark*`, pushes to `latest`, a weekly schedule and manual dispatch. `idempotence` is deliberately not run - a second converge of this role is a known non-zero-change run, so gating on it would be red for reasons that are not regressions. Goss audit JSONs are uploaded as a build artifact for inspection but do not gate the job; the gate is converge finishing `failed=0`
- the Molecule workflow pins `ansible-core>=2.16,<2.17` and `molecule>=24,<26` on purpose and must not be raised: the scenario targets `/usr/libexec/platform-python` (3.6), the only interpreter on Rocky 8 / RHEL 8 carrying the `dnf` Python bindings, and Ansible 2.19+ emits an `AnsiballZ` wrapper opening with `from __future__ import annotations`, a `SyntaxError` on 3.6. A newer pin produces a workflow that looks correct and fails on the first `dnf` task
- added `.github/workflows/repo_qa.yml`: runs the Ansible-Lockdown QA checker as a pass/fail gate on the same triggers. The checker is checked out at a pinned tag rather than pip-installed, because several of its checks load unpackaged helpers from its `scripts/` directory at run time. `--strict` is required for the gate to have teeth - most findings in this role are WARN severity and would otherwise exit 0. Spelling and grammar checks are skipped
- added `.qa_baseline.json` recording the 13 findings that exist today, so the gate fails on new findings only. It is keyed per finding on file plus description, so a new finding inside an already-baselined check still fails
- `molecule/default/molecule.yml`: the container platform is now `${MOLECULE_DOCKER_PLATFORM:-linux/arm64}` instead of a hardcoded `linux/arm64`, so the same scenario runs unchanged on an Apple Silicon workstation and on amd64 CI runners
- removed 13 `# noqa` directives that suppress nothing (32 -> 19). Each was verified empirically rather than by inspection: every directive was stripped, ansible-lint re-run, and only the directives whose rule actually fires in that file restored. ansible-lint output is identical rule for rule before and after. Removed: `no-changed-when` x2 (handlers/main.yml), `command-instead-of-module` x3, `jinja[invalid]` x1 and `template-instead-of-copy` x2 (tasks/Cat_2/RHEL-08-010xxx.yml), `command-instead-of-module` x1 (tasks/Cat_2/RHEL-08-040xxx.yml), `yaml[line-length]` x1 (tasks/post_remediation_audit.yml), `name[template]` x2 and `yaml[line-length]` x1 (tasks/pre_remediation_audit.yml). The surviving 19 all fire
- `molecule/default/README_Molecule+Ansible216.md`: the per-environment override table listed `audit_git_version` as a settable host var defaulting to `benchmark_v2r7`. It is neither - `vars/audit.yml` sets it from `benchmark_version` via `include_vars`, which outranks host vars, so a `host_vars` entry is inert, and the derived value is now `benchmark_v2r8`. Corrected, with the `--extra-vars` override documented. The scenario summary row was likewise still listing the removed `audit_git_version` host var and the hardcoded platform
- `CHANGELOG.md`: the V2R8 molecule entry pointed at `molecule/default/README.md`, which has never existed in this repo. Corrected to `README_Molecule+Ansible216.md`
- `collections/requirements.yml`: pinned `community.general` to 11.4.0, `community.crypto` to 2.26.0 and `ansible.posix` to 2.2.2. All three previously resolved to git HEAD. This is a run-time fix for real RHEL 8 hosts, not only for CI: `community.general` 12.0.0 and `community.crypto` 3.0.0 rewrote their modules to open with `from __future__ import annotations`, a `SyntaxError` on the target's `/usr/libexec/platform-python` (3.6), so `community.general.pamd`, `ini_file`, `sefcontext` and `community.crypto.openssh_keypair` all fail on the managed node. The same major releases raised `requires_ansible` to `>=2.17`, which this role cannot use for the same Python 3.6 reason, so one version boundary covers both

## STIG V2R8 - 2026 July - Benchmark V2R8 Upgrade + sibling parity

- V2R8 benchmark bump (366 -> 369 rules; +3 added, 0 removed, no severity changes), derived by diffing the V2R7 vs V2R8 XCCDF and cross-checked against the DISA V2R8 revision history
- benchmark_version bumped v2r7 -> v2r8 in defaults/main.yml; README banner + DISA zip URL updated to V2R8 / 01 July 2026
- Added RHEL-08-040221 (`net.ipv4.conf.all.log_martians=1`), RHEL-08-040222 (`net.ipv4.conf.default.log_martians=1`) and RHEL-08-040287 (`net.ipv4.conf.default.rp_filter=1`) as sysctl blocks in tasks/Cat_2/RHEL-08-040xxx.yml + toggles in defaults/main.yml; tags per V2R8 XCCDF (CCI-002385/002386, SRG-OS-000420-GPOS-00186, NIST800-53R4_SC-5)
- RHEL-08-010490: SSH private host key file mode tightened to 0600 (was 0640) + title; RHEL-08-030610: audit-config file mode tightened to 0600 (was 0640)
- RHEL-08-040172: Ctrl-Alt-Del burst drop-in renamed to end in `.conf` (template git-mv'd + src/dest updated) per V2R8
- RHEL-08-010371: `localpkg_gpgcheck` value set to `1` per the V2R8 fix text
- Title reconciliation to the V2R8 XCCDF: RHEL-08-040220 ("must not allow IPv4 ICMP redirect messages"), RHEL-08-010120 (FIPS 140-2 -> 140-3), RHEL-08-010296 (added "DOD-approved" and "SSH client connections"), RHEL-08-010490 (0600)
- 12 SV-* rule-revision tags updated to their V2R8 revisions (RHEL-08-010120, 010296, 010371, 010430, 010490, 020060, 030610, 040137, 040172, 040220, 040285, 040286) via context-aware replacement anchored to the rule ID
- No-logic-change (V2R8 rev/check-text refinements already satisfied): RHEL-08-020060 (10-minute idle already enforced), RHEL-08-010430 (ASLR already written to /etc/sysctl.d/), RHEL-08-040285 (all.rp_filter=1 already, the default part split into the new 040287), RHEL-08-040137 (deny-all + permissive=0 present; V2R8 denial-logging is fapolicyd default behavior), RHEL-08-010120 check-command update is audit-side only
- Modernization to sibling-role parity: added `rhel8stig_shell_executable` (/bin/bash) in vars/main.yml and applied `set -o pipefail` (first block line) + `args: executable` across the shell tasks that require a shell (92 pipefail, 99 args:executable) for reliable pipe-failure propagation on ansible-core 2.19+
- Audit binary source migrated goss-org -> krameff and bumped goss v0.4.8 -> v0.5.0 (new AMD64/ARM64 checksums) in vars/audit.yml; wired `validate_certs: "{{ audit_bin_validate_certs }}"` on the audit-binary `get_url` (the var was previously inert)
- Migrated `ansible_facts` dot/bare fact access to bracket notation (`ansible_facts['<key>']`) across tasks, templates, vars and handlers (prelim.yml left on dot-access to avoid a single-quote collision); migrated 2 handlers to `ansible.builtin.systemd_service`; deduped register `discovered_user_list` -> `discovered_grub_existing_users` in tasks/main.yml
- molecule: removed the inert `audit_git_version` pins (the audit branch now derives from `benchmark_version` via vars/audit.yml, single source of truth; override with `--extra-vars`), added a container-aware `molecule/default/verify.yml` (also validates the 040172 `.conf` rename), and corrected the `audit_output_destination` fetch path

## STIG V2R7 - 2026 May QA updates

- meta/main.yml: set author to `Ansible-Lockdown Team`; bumped `min_ansible_version` to `2.16.1`
- CONTRIBUTING.rst: rebranded to "Ansible-Lockdown Projects"
- README: refreshed requirements list (`Python 3.10+`, `Ansible 2.16+`, `python3-dnf`, `python3-libselinux`); migrated Twitter badge to X; tidied banner date
- Renamed `Changelog.md` to canonical `CHANGELOG.md`
- defaults/main.yml: documented category toggles (`rhel8stig_cat1`/`cat2`/`cat3`)
- Workflows: dropped dead schedule clause from `export_badges_private`; aligned indent in `devel_pipeline_validation`
- handlers/main.yml: cleaned `Restart auditd` name (moved `noqa` off the name to fix notify matching); removed duplicate AIDE listen block (six handlers were defined twice); corrected `warn_control_id` for AIDE check warning from a RHEL-9 ID to `RHEL-08-010360`
- templates/resolv.conf.j2: guarded `rhel8stig_resolv_domain` against null to avoid Ansible 2.19+ trap
- defaults/main.yml: set `rhel8stig_boot_superuser` default to `root` to match audit baseline
- defaults/main.yml: header documentation improvements - WARNING block on variable precedence, expanded comments for CAT toggles / disruption_high / skip_reboot / setup_audit / run_audit / get_audit_binary_method / audit_content; reorganized audit section (audit_max_concurrent grouped with run_audit); exposed `audit_bin_validate_certs` and commented `audit_bin_url_username`/`audit_bin_url_password` placeholders for self-hosted Goss
- Task naming format fixes: RHEL-08-010015 + 010455 had no PATCH segment; 040200 had doubled `HIGH | HIGH |` prefix. All restored to canonical `<SEV> | RHEL-08-NNNNNN | PATCH|AUDIT | <title>` format.
- Register-order canonicalization: moved `register:` to last position (after changed_when/failed_when/check_mode/no_log) per Lockdown convention in 8 task blocks - tasks/prelim.yml:289, tasks/Cat_2/RHEL-08-030xxx.yml:52/157/1411, tasks/Cat_2/RHEL-08-010xxx.yml:2346, tasks/Cat_2/RHEL-08-040xxx.yml:139/386/1974.
- Task name titles aligned verbatim to V2R7 XCCDF for 10 controls where the title shortened the XCCDF syscall list or used outdated wording (16 task-name occurrences total): 030200 (lremovexattr -> setxattr/fsetxattr/lsetxattr/removexattr/fremovexattr/lremovexattr), 030361 (rename -> rename/unlink/rmdir/renameat/unlinkat), 030420 (truncate -> truncate/ftruncate/creat/open/openat/...), 030480 (chown -> chown/fchown/fchownat/lchown), 030490 (chmod -> chmod/fchmod/fchmodat), 030610 (file permissions -> ISSM verification), 020014 (added "until released by admin"), 020080 (generic GUI settings -> session lock-delay override), 010201 (timeout interval -> 10-minute unresponsive), 010291 (DoD encryption -> DOD-approved encryption ciphers).
- Added molecule/default scenario (rockylinux/rockylinux:8-ubi-init, arm64) with `setup_audit: true` + `run_audit: true` + container var preset. Targets `/usr/libexec/platform-python` (the only Python on Rocky 8 / RHEL 8 with `dnf` Python bindings) and requires the `ansible216` venv (Ansible 2.16 is the last release that supports Python 3.6 as a managed-node interpreter). See `molecule/default/README_Molecule+Ansible216.md`.
- vars/is_container.yml: extended container exclusions with 31 controls that cannot work in a Docker container (kernel sysctls 010372/010375/010376/010430/010671/040281/040282/040283; net sysctls 040209-040286; kdump service 010670; interactive-user home-dir family 010720/010730/010731/010740/010741/010750). Closes container-environment failures during molecule converge.
- handlers/main.yml: `Restart_systemd_login` handler now gated by `when: not system_is_container` (systemd-logind is masked in containers).
- Molecule full converge verified: ok=199 changed=75 failed=0 on first pass; ok=191 changed=5 failed=0 on idempotency pass; goss audit pass rate 63.3% PRE -> 83.0% POST (60 controls remediated); zero audit regressions between converges.
- vars/is_container.yml: extended exclusions with 11 more controls that fundamentally can't be remediated/audited in containers: 010030 (LUKS/cryptsetup), 010420 (dmesg NX kernel buffer), 030655 (auditctl - audit kernel subsystem), 040101 (firewalld runtime), 040110 (NetworkManager wifi), 040160 (sshd service runtime state), 010385 (state:absent on /etc/pam.d/sudo - minimal images lack the file), 020270/020320/040090/040400 (manual-check controls). Audit POST pass rate now 87.1% (was 83.0% pre-fix).
- Final verification QA findings: fixed 5-digit ID typo `RHEL-08-20150` -> `RHEL-08-020150` in tasks/Cat_2/RHEL-08-020xxx.yml task name (tag and toggle were already correct); removed 9 stale toggle entries from vars/is_container.yml (020039/020040/020041/020070/010560/030210/030220/030230/030240 - none exist in V2R7 XCCDF or defaults/main.yml); added `when: not system_is_container` gate to `Restart firewalld` handler (matches pattern used by Restart_systemd_login, Restart auditd, etc.).
- tasks/prelim.yml `PRELIM | Find all sudoers files` task: added `rhel8stig_010455` to the `when:` clause (was gated only on `rhel8stig_010380 or rhel8stig_010381`). When `disruption_high: true` is set and 010455 fires but the prelim was skipped, the downstream `loop: prelim_sudoers_files.stdout_lines` errored with `'dict object' has no attribute 'stdout_lines'`. Surfaced only when molecule was run with `disruption_high: true` and 010380/010381's `using_password_auth` gate was false. Audit pass rate +0.3pp (010455 SELinux sudo sub-test now passes).
- molecule/default/molecule.yml + converge.yml: replaced hardcoded user-specific `audit_output_destination` path (`/Users/frederickw/...`) with portable `{{ lookup('env', 'MOLECULE_PROJECT_DIRECTORY') }}/../_temp_fetched_audits/`; aligned `rhel8stig_disruption_high: true` in converge.yml vars to match molecule.yml host_vars; added `fetch_audit_output` + `audit_output_destination` to converge.yml so direct-run (`ansible-playbook converge.yml`) behaves the same as molecule-driven runs.
- molecule/default: flipped `audit_git_version: 2026_MAY_QA_V2R7` -> `benchmark_v2r7` in both molecule.yml and converge.yml, removed POST-MERGE TODO comments (RHEL8-STIG-Audit PR #65 merged the QA branch into benchmark_v2r7). Molecule converge against the merged audit branch verified identical to pre-merge QA branch: ok=185 changed=72 failed=0 on converge 1, ok=181 changed=6 failed=0 on idempotency, audit POST pass rate 87.4%, zero C1->C2 regressions.
- Fixed 3 AUDIT-named tasks that violated the read-only contract by actually modifying state (renamed AUDIT->PATCH): 010370 "Dnf Default" sub-task (uses lineinfile to write gpgcheck=1), 010700 "Set permissions" sub-task (uses file: to set owner on world-writable dirs), 040209 "Remove conflicting instances" sub-task (uses lineinfile state:absent to strip conflicting sysctl entries). Naming bugs only; behavior unchanged.
- defaults/main.yml: reverted `rhel8stig_boot_superuser` default `root` -> `bootloader_admin`. The recent change to `root` made the role hard-fail on real RHEL 8 hosts because the assertion at `tasks/main.yml:60-74` requires the value NOT match any existing `/etc/passwd` entry; `root` always exists on real systems. Container test wasn't catching it because `is_container.yml` gates `rhel8stig_010141`/`010149` off, skipping the assertion. Audit-side default flipped to match (see RHEL8-STIG-Audit commit afe5bbf).

## STIG v2r7

### Benchmark upgrade V2R7 (01 Apr 2026)

- Updated benchmark_version to v2r7 in defaults/main.yml
- Updated README to reference V2R7 release
- Updated SV-* revision tags for 26 rules with new revision numbers
- Promoted 6 rules from CAT2 to CAT1 (medium -> high severity):
  - RHEL-08-010275 (SV-279931) - DOD-approved encryption in bind package
  - RHEL-08-010280 (SV-279930) - IP tunnels FIPS 140-3 cryptographic algorithms
  - RHEL-08-010290 (SV-230251) - SSH server MACs FIPS 140-2 validated algorithms
  - RHEL-08-010291 (SV-230252) - SSH server DOD-approved encryption ciphers
  - RHEL-08-010296 (SV-272482) - SSH client MACs FIPS 140-3 validated algorithms
  - RHEL-08-010297 (SV-272483) - SSH client ciphers FIPS 140-3 validated algorithms
- Demoted 1 rule from CAT1 to CAT2 (high -> medium severity):
  - RHEL-08-040010 (SV-230492) - EPEL repository packages

## STIG v2r6

### May26 Alignment
- fixed meta references
- added check mode
- removed old unused items
- no log added
- company naming aligned
- var naming aligned

### Feb 2026 QA

- Updated benchmark version
- Lic Year update
- Branding update on .j2's
- Updated discovered vars tasks naming to be unique
- Updated .github workflows to standard
- Fixed handler typo `rRstart sssd` -> `Restart sssd` in Cat_2/RHEL-08-020xxx (020016)
- Fixed goss audit variable mismatch RHEL_08_010381 mapped to wrong toggle (010380 -> 010381)
- Fixed goss audit variable mismatch RHEL_08_030690 mapped to wrong toggle (030090 -> 030690)
- Removed deprecated `verbosity` option from `.ansible-lint`
- Fixed 8 double-space grammar issues in Cat_2 task names
- Removed unused regex variables from `vars/main.yml` (rhel8stig_regexp_quoted_params, rhel8stig_replace_quoted_params, rhel8stig_service_started)
- Renamed 5 non-standard register variables to `discovered_*` prefix convention in `prelim.yml`
- Verified all 366 rules against V2R6
- Aligned defaults/main.yml and goss template with RHEL8-STIG-Audit vars/STIG.yml
- 010180 - removed from defaults and goss template (no remediation task existed; originally merged into 010700)
- 040060 - removed rule toggle from defaults and goss template (no remediation task existed; rhel8stig_epel_required retained under 040010 where it is used)
- 040342 - removed from defaults, goss template, and remediation task in Cat_2/RHEL-08-040xxx.yml (not in V2R6; KEX handled by crypto-policies); rhel8stig_ssh_kex variable removed

### CAT1
- 010015 - new control - crypto-policies
- 010020 - new requirements - rewrite - Crypto FIPS
- 010270 - new - Crypto FIPS
- 040010 - rsh-server changed to EPEL
- 040172 - updated to drop in file

### CAT2
- 010275 - new - bind - crypto
- 010280 - new - ipsec - crypto
- 010287 - removed
- 010293 - removed
- 010294 - removed
- 010295 - removed
- 010296 - updated
- 010297 - updated
- 010350 - changed to root owner
- 010455
- 010572 - ignore vfat
- 010580 - ignore vfat
- 010630
- 010640
- 010660 - removed
- 010670
- 010671 - dropin file
- 010672 - not required if kdump disabled
- 010673 - not required if kdump disabled
- 010674 - not required if kdump disabled
- 010675 - not required if kdump disabled
- 020000 - removed as duplicate of 020270
- 020060 - 10 min timeout
- 020360 - new - shell session TMOUT 10 min inactivity
- 030655 - new - audit cron scripts/executables (added in v2r4, aligned for v2r6)
- 040282 - dropin file
- 040285 - dropin file

### CAT 3

- 010472 - new - rng-tools package installed
- 020340 - removed

## 5.0.0 STIG v2r4

RuleIDs updated for listed controls after changes

- RHEL-08-010330, RHEL-08-010340, RHEL-08-010350
- Added “/usr/lib64” to Check and Fix Text paths.
- RHEL-08-010380 - Updated sudoers “NOPASSWD” Check Text command.
- RHEL-08-010381 - Updated Check Text command to split the search for “NOPASSWD” and “!authenticate”
- RHEL-08-010382 - Updated sudoers “ALL” Check Text command.
- RHEL-08-010741 - Updated finding text.
- RHEL-08-030610 - Adjusted to change rules.d file thanks to @platymatt
- RHEL-08-030655 - Added requirement to audit any script or executable called by cron as root or by any privileged user.
- RHEL-08-040030 - Updated Check command.
- RHEL-08-040310 - Updated the Discussion to include “aide.conf” monitoring explanation and updated the Check to require the SA to review the “aide.conf” manually.
- QA Linting Fixes
- Revamp 08-01010
- Removed boot_partition premlim var

## STIG v2r3

Complete lint update
Updated handlers to start with upper case
separated controls to group numbers
removed conditionals if pkg - to give OK instead of skipped
separated many control to their own task
Added warning list to end of play
Renamed control variables to correct format
auditd logic updated
sssd prelim warning now added to warning summary
bootloader - 010020 UUID logic updated
010423 fixed and 010660 updated
audit alignment
mount logic rewrite
- RHEL-08-101030 - Moved to CAT1
- RHEL-08-010296 - Added Client ssh MACs control.
- RHEL-08-010297 - Added Client ssh Cipher control.
- RHEL-08-010455 - Added requirement.
- RHEL-08-020103 - removed
- RHEL-08-020104 - removed

## STIG v2r2

RuleIDs updated for listed controls after changes in control

- RHEL-08-010030 - moved from CAT2 to CAT1 control
- RHEL-08-010130 - hashing round increase min from 5000 to 100000
- RHEL-08-010290 - MAC reordered
- RHEL-08-010291 - Ciphers reordered
- RHEL-08-010292 - RuleID
- RHEL-08-010680 - RuleID

## 4.0.0 STIG v2r1

RuleIDs updated for all controls
Nist Control ID associations added

- RHEL-08-010350 - command updated
- RHEL-08-010472 - Not Applicable if fips
- RHEL-08-020035 - version 8.7+
- RHEL-08-020039 RHEL-08-020040 RHEL-08-020041 RHEL-08-020042, RHEL-08-020070 - TMUX removed
- RHEL-08-020220, RHEL-08-020221 - remember not required for PAM
- RHEL-08-020320 - Updated Check and Fix
- RHEL-08-030603, RHEL-08-040139, RHEL-08-040140, RHEL-08-040141 - Rules updated Ok if no USB peripherals
- RHEL-08-040284
- RHEL-08-040370
- RHEL-08-010001 - removed as not a NIST value

Min OS version updated to 2.10

workflow updates

## 3.3 STIG V1R14

- #232 - thanks to  @eday87 @BJSmithIEEE
- #298 thanks to @mikefrompsu
- #299 thanks to @cpu010100
- thanks to @dglinder
  - #301
  - #302
- ansible config update

- Added gui discovery option
updated ruleids

- CAT I
  - RHEL-08-020330 - cat1
- CAT II
  - RHEL-08-010040
  - RHEL-08-010070
  - RHEL-08-010200
  - RHEL-08-010201
  - RHEL-08-010423
  - RHEL-08-010520
  - RHEL-08-010521
  - RHEL-08-010522
  - RHEL-08-010550
  - RHEL-08-010830
  - RHEL-08-020350
  - RHEL-08-040161
  - RHEL-08-040340
  - RHEL-08-040341

## 3.3 - STIG V1R13 - 24th Jan 2024

- updated audit variables
- workflow updates
- #277 thanks to @BJSmithIEEE
- #278 thanks to @prestonSeaman2
- #299 thanks to @derekbentson
- removed dependency on jmespath
- updated 010120 prelim and idempotency

## 3.2 - STIG V1R13 - 24th Jan 2024

- Audit updated
  - moved audit into prelim
  - updates to audit logic for copy and archive options

ruleid updated

- 010001
- 020250
- 020290
- 040090

CAT II

- 020035 - updated rule and added handler for logind restart
- 040020 - /bin/false update and ruleid update
- 040080 - /bin/false and ruleid
- 040111 - /bin/false and ruleid

CAT III

- 040021 - /bin/false and ruleid
- 040022 - /bin/false and ruleid
- 040023 - /bin/false and ruleid
- 040024 - /bin/false and ruleid
- 040025 - /bin/false and ruleid
- 040026 - /bin/false and ruleid

## 3.1 - STIG V1R12 - 25th Oct 2023

ruleid updated

- 010020
- 010471
- 030741
- 030742
- 040400

- added SSH validation
- added ansible_facts for variable usage

- AUDIT
  - Audit_only ability now added to run standalone audit
    - audit_only: true
  - Related Audit repo updated to improve tests audit binary(goss updated to latest version)

## 3.0.3 - Stig V1R11 - 26th July 2023

- updates to collections since galaxy updated
- updates to audit

- #229 thanks to @JacobBuskirk

## 3.0.2 - Stig V1R11 - 26th July 2023

- workflow and pipeline updates
- links updates in documentation
- #222 thanks to @BJSmithIEEE
- #226 thanks to @jmalpede
- lint config updates
- lint updates
- precommit added and configured

### 3.0.1 - Stig V1R11 - 26th July 2023

Issues:

- [#207](https://github.com/ansible-lockdown/RHEL8-STIG/issues/207)
- [#208](https://github.com/ansible-lockdown/RHEL8-STIG/issues/208)
- [#209](https://github.com/ansible-lockdown/RHEL8-STIG/issues/209)
- [#210](https://github.com/ansible-lockdown/RHEL8-STIG/issues/210)
- [#211](https://github.com/ansible-lockdown/RHEL8-STIG/issues/211)
- [#212](https://github.com/ansible-lockdown/RHEL8-STIG/issues/212)

### 3.0.0

Controls updated

- CAT2:
  - 010030 - ruleid
  - 010200 - ruleid
  - 010201 - ruleid
  - 010290 - ruleid and SSH MACS updated
  - 010291 - ruleid and SSH Ciphers updated
  - 010770 - ruleid
  - 020035 - new control idlesession timeout new var idlesessiontimeout
  - 020041 - ruleid and tmux script update
  - 030690 - ruleid and protocol options added
  - 040159 - ruleid
  - 040160 - ruleid
  - 040342 - ruleid and SSH KEX algorithms updated

- CAT3
  - 010471 - ruleid

- audit variables updated, new version
- tidied up the end of the playbook ordering with reboot taking place(if set and enabled) prior to audit now.

## 2.9.2

- #216 check that sudo user has a password check improvement
  - thanks to manish on discord for highlighting this

## 2.9.1

- Issue #204 address
  - tidy up of prelim
- update to allow against container
  - vars/is_container.yml updated and aligned
- prelim fqcn

## 2.9.0 Stig V1R10 27th April 2023

- Added new controls
  - RHEL-08-10019
  - RHEL-08-10358
- updated control IDs
  - RHEL-08-10360
  - RHEL-08-10540
  - RHEL-08-10541
  - RHEL-08-10544
  - RHEL-08-10800
  - RHEL-08-20040
  - RHEL-08-20100
  - RHEL-08-20101
  - RHEL-08-20102
  - RHEL-08-20103
  - RHEL-08-20220
  - RHEL-08-20221
  - RHEL-08-20270
  - RHEL-08-30070
  - RHEL-08-40150

- OracleLinux tested and added

## Release 2.8.6

- [#194](https://github.com/ansible-lockdown/RHEL8-STIG/issues/194) thanks to @JacobBuskirk
- [#196](https://github.com/ansible-lockdown/RHEL8-STIG/issues/196) thanks to @jmalpede

- [#195](https://github.com/ansible-lockdown/RHEL8-STIG/pull/195) thanks to PoundsOfFlesh
- [#197](https://github.com/ansible-lockdown/RHEL8-STIG/pull/197) thanks to PoundsOfFlesh

## Release 2.8.5

- updated to /var/log mount check
- added commnets for /mnt and removeable media on Azure systems

## Release 2.8.4

- ansible version updated to 2.10.1 minimum
- updated to ansible user check for passwd rule 010380
  - thanks to discord community member PoundsOfFlesh
- update readme layout and latest audit example
- changed disruptive back to false to allow users to control the settings

## Release 2.8.3

- improvements to openssh configs and seperated tasks

## Release 2.8.2

- updates to pamd logic thanks to @JacobBuskirk for highlighting

 Also following issues/PRs

- #168
- #169
- #170
- #171
- #172
- #177
- #178
- #179
- #180
- #181

## Release 2.8.0

- updates to workflow
  - ami
  - update to actions to latest versions
  - update_galaxy workflow added
- README alignment
- ansible.cfg added showing how tested
- audit template updated
- moved warnihg statements arounf for reboot

- RULEID reference updated
- 010510 rule no longer required
- 010671 improvement
- 020040 loop added
- 040090 - var typo fixed
- 040342 new control for FIP_KEX Algorithms
  - new FIPS_KEX_ALGO variable

## Release 2.7.0

- lint updates
- Benchmark 1.8 Updates
  - New RULEID for the following, plus additional notes if needed
    - CAT1
      - RHEL-08-010000
    - CAT2
      - RHEL-08-010040
      - RHEL-08-010090
      - RHEL-08-010200 - Updated keep alive count max to 1
      - RHEL-08-010201
      - RHEL-08-010360
      - RHEL-08-010372 - Updated to include find and remove for conflicting parameters
      - RHEL-08-010373 - Updated to include find and remove for conflicting parameters
      - RHEL-08-010373 - Updated to include find and remove for conflicting parameters
      - RHEL-08-010374 - Updated to include find and remove for conflicting parameters
      - RHEL-08-010375 - Updated to include find and remove for conflicting parameters
      - RHEL-08-010376 - Updated to include find and remove for conflicting parameters
      - RHEL-08-010383
      - RHEL-08-010384
      - RHEL-08-010430 - Updated to include find and remove for conflicting parameters
      - RHEL-08-010400
      - RHEL-08-010500
      - RHEL-08-010510
      - RHEL-08-010520
      - RHEL-08-010521
      - RHEL-08-010522
      - RHEL-08-010550
      - RHEL-08-010671
      - RHEL-08-010830
      - RHEL-08-020330
      - RHEL-08-020090
      - RHEL-08-020104
      - RHEL-08-020110
      - RHEL-08-020120
      - RHEL-08-020130
      - RHEL-08-020140
      - RHEL-08-020150
      - RHEL-08-020160
      - RHEL-08-020170
      - RHEL-08-020190
      - RHEL-08-020221
      - RHEL-08-020230
      - RHEL-08-010280
      - RHEL-08-020300
      - RHEL-08-020350 - Updated CCI
      - RHEL-08-020352
      - RHEL-08-040127 - Added tasks to deal with different versions of RHEL8
      - RHEL-08-040161
      - RHEL-08-040209 - Updated to include find and remove for conflicting parameters
      - RHEL-08-040210 - Updated to include find and remove for conflicting parameters
      - RHEL-08-040220 - Updated to include find and remove for conflicting parameters
      - RHEL-08-040230 - Updated to include find and remove for conflicting parameters
      - RHEL-08-040239 - Updated to include find and remove for conflicting parameters
      - RHEL-08-040240 - Updated to include find and remove for conflicting parameters
      - RHEL-08-040249 - Updated to include find and remove for conflicting parameters
      - RHEL-08-040250 - Updated to include find and remove for conflicting parameters
      - RHEL-08-040259 - Updated to included find and remove for conflicting parameters
      - RHEL-08-040260 - Updated to include find and remove for conflicting parameters
      - RHEL-08-040261 - Updated to include find and remove for conflicting parameters
      - RHEL-08-040262 - Updated to include find and remove for conflicting parameters
      - RHEL-08-040270 - Updated to include find and remove for conflicting parameters
      - RHEL-08-040279 - Updated to include find and remove for conflicting parameters
      - RHEL-08-040280 - Updated to include find and remove for conflicting parameters
      - RHEL-08-040281 - Updated to include find and remove for conflicting parameters
      - RHEL-08-040282 - Updated to include find and remove for conflicting parameters
      - RHEL-08-040283 - Updated to include find and remove for conflicting parameters
      - RHEL-08-040284 - Updated to include find and remove for conflicting parameters
      - RHEL-08-040285 - Updated to include find and remove for conflicting parameters
      - RHEL-08-040286 - Updated to include find and remove for conflicting parameters
      - RHEL-08-040340
      - RHEL-08-040341
      - RHEL-08-040400 - New control
    - CAT3
      - RHEL-08-020340 - Updated CCI
