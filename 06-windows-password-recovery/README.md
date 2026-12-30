# Windows 10 Offline Password Recovery — Methods & Remediation

**Environment:** VMware virtual machine (isolated lab), target account "Cyber"
**Context:** Defensive security training — understanding attacker techniques
that rely on physical access, in order to recommend countermeasures.

## Summary

This lab demonstrates three distinct offline password recovery / access
control bypass methods against a Windows 10 account, performed in a
controlled, isolated virtual environment with no production impact. The
goal is defensive: understanding exactly how physical-access attacks work
is a prerequisite for recommending and validating the controls that stop
them (BitLocker, BIOS/UEFI password, boot order restrictions).

All three methods share the same underlying principle: when a machine is
booted from external media (a Windows installation ISO) into WinPE
(Windows Preinstallation Environment), the main OS disk is not locked and
its system files are directly readable/writable — which is exactly why
physical access is one of the most powerful attack positions, and why
disk encryption and boot security are non-negotiable controls.

## Method 1 — Utilman.exe Replacement

Replacing the accessibility "Ease of Access" binary (`utilman.exe`) at the
lock screen with `cmd.exe`, so that clicking the accessibility button
launches a SYSTEM-privileged command prompt instead — bypassing the need
to know any password.

## Method 2 — Sticky Keys (sethc.exe) Exploit

Same principle as Method 1, but hijacking the Sticky Keys shortcut
(5× Shift press) by replacing `sethc.exe` with `cmd.exe`, enabling instant
SYSTEM-level command access directly from the lock screen via a keyboard
shortcut.

## Method 3 — Offline Registry (SAM Hive) Edit

A "cleaner" method that modifies no `.exe` files at all. The SAM
(Security Account Manager) registry hive is loaded offline via WinPE's
Registry Editor, and the disabled-by-default built-in Administrator
account (RID 500) is re-enabled by flipping a single flag byte — leaving
no modified system binaries behind.

## Remediation (the actual point of this exercise)

- **BIOS/UEFI password + boot order lock** — prevents booting from
  external USB/ISO media in the first place.
- **BitLocker (full-disk encryption)** — even if an attacker boots into
  WinPE, the OS disk's contents (including the SAM database) are
  unreadable without the encryption key.
- Post-engagement cleanup demonstrated: restoring modified system files
  from backup (`.bak`) and re-disabling the built-in Administrator account.

## Why this matters for SOC / Blue Team work

Physical-access attacks bypass almost every network-based control (EDR,
SIEM, firewall) because they occur before the OS — and therefore the
monitoring agent — is even running. This is precisely why physical
security policy (locked server rooms, BIOS passwords, full-disk encryption
on every endpoint) is treated as a foundational control rather than an
optional extra in any mature security program, and why this exercise
focuses as much on the fix as on the method.

## Full Report

[Download the original PDF](./Windows10_Password_Bypass_Hesabat.pdf)
