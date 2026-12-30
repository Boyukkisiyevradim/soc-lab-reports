# Linux ACL (Access Control List) Lab

**Environment:** Kali Linux
**Tools:** setfacl, getfacl, chmod, useradd, usermod, su

## Summary

Four practical exercises demonstrating fine-grained Linux file permissions
using ACLs, beyond what standard owner/group/other (chmod) permissions can
express. Each task sets up a scenario, applies the ACL, and verifies
behavior by actually switching to each test user and attempting the
restricted actions.

## Key Concept

Standard Linux permissions only control three parties: owner, group,
others. ACLs allow granting permissions to *specific* named users or groups
on top of that. The evaluation order is:
**owner → named user → group → others**, meaning a named-user ACL entry
always overrides group permissions — even if that user is a member of the
group.

## Task 1 — Per-user permissions

File owned by root (permissions 600). Added ACL so one user gets
read+write, a second user gets read-only, with no owner change.

```bash
setfacl -m u:test:rw-,u:test1:r-- report.txt
```

Verified: `test` can read and write, `test1` can only read, all other users
have no access.

## Task 2 — Group-based permissions

Three groups (`developers`, `managers`, `security`) given different access
levels on the same file:

```bash
setfacl -m g:developers:rw-,g:security:r--,g:managers:rw- project.txt
```

Verified with one test user per group — developers/managers could
read+write, security could only read, and a user in no group (`nobody`) was
denied entirely.

## Task 3 — Named-user override (the key ACL rule)

Demonstrates that a named-user ACL entry takes precedence over group
membership — even for a user *in* the permitted group.

```bash
setfacl -m g:developers:rw-,u:test:--- confidential.txt
```

Result: `test` (a `developers` group member) is fully blocked despite group
membership, because the named-user entry (`---`) is evaluated before the
group entry. A second group member with no individual override (`test1`)
retains normal group access.

## Task 4 — Directory traversal control

A user needs to read one specific file deep in a directory tree, but must
not be able to list directory contents or create new files.

```bash
setfacl -m u:test:--x /acl-lab/private
setfacl -m u:test:--x /acl-lab/private/reports
setfacl -m u:test:r-- /acl-lab/private/reports/report.txt
```

Execute-only (`--x`) on directories allows traversal (`cd` into a known
path) without read (`ls` listing) or write (file creation) permission.
Verified: user could `cat` the file by full path, but `ls` and `touch` on
the parent directories both returned Permission denied.

## Results

All four tasks passed verification by actually switching users (`su`) and
testing read/write/list behavior directly, rather than only inspecting
`getfacl` output — confirming the ACL rules behaved as designed in
practice, not just on paper.

## Full Report

[Download the original PDF](./Linux_ACL_Hesabat.pdf)
