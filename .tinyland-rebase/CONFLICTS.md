# Rebase staging: `feat(pairing): add certificate-only authentication mode`

**Status: cherry-pick attempted, NOT applied — 4 conflict hunks, one of them semantic.**

This branch is *staging only*, produced during the 2026-07-30 GitLab retirement
migration. It carries no build or CI changes. Its purpose is to record exactly
where the Tinyland certificate-only-pairing patch collides with current upstream
so the deferred rebase/CI lane can pick it up with full information.

## What was attempted

| | |
| --- | --- |
| Patch | `aa27d8e9caa10f1460680904c0ddc000b9609f94` — `feat(pairing): add certificate-only authentication mode` (2026-01-11) |
| Fork base (merge-base with upstream) | `bdfadb1cdcc4146d9879a156f9617e509989293e` |
| Rebase target | `upstream/master` @ `546cb72e` "Update Windows, macOS, and AppImage dependencies" |
| Result | conflicts in `app/backend/nvhttp.cpp` (3 hunks) and `app/backend/nvhttp.h` (1 hunk) |

The unmodified patch is preserved next to this file as
`0001-feat-pairing-add-certificate-only-authentication-mode.patch`.
Reproduce the conflicts with:

```sh
git checkout -b rebase/attempt upstream/master
git am -3 .tinyland-rebase/0001-feat-pairing-add-certificate-only-authentication-mode.patch
```

## Root cause

Upstream has since introduced its own `m_UseTrueUid` mechanism, which occupies
**the same design space** as the fork's `m_CertOnlyMode`: both override how the
`uniqueid` query parameter is derived, replacing the historic hardcoded
`0123456789ABCDEF` placeholder. The patch cannot be replayed mechanically
because upstream now answers the same question a different way.

## Conflict inventory

### 1. `app/backend/nvhttp.cpp` — constructor initializer list (~line 29)

Upstream added `m_UseTrueUid(useTrueUid)`; the patch added `m_CertOnlyMode(false)`.
**Mechanical.** Both initializers can coexist.

### 2. `app/backend/nvhttp.cpp` — `NvHTTP::setServerCert` / computer refresh (~line 53)

The patch inserts `m_CertOnlyMode = computer->certOnlyAuth;`. Upstream deleted
the surrounding blank-line context the patch anchored to.
**Mechanical**, but the insertion point must be re-confirmed by eye.

### 3. `app/backend/nvhttp.cpp` — `uniqueid` query construction (~line 508) — **SEMANTIC**

Both sides rewrote this statement:

- **upstream**: `uniqueid=` is `m_UseTrueUid ? IdentityManager::get()->getUniqueId() : "0123456789ABCDEF"`
- **fork patch**: `uniqueid=` is `m_CertOnlyMode ? IdentityManager::get()->getCertificateFingerprint() : "0123456789ABCDEF"`

Resolving this requires a **product decision**, not a merge: how does
`CertOnlyAuth` interact with upstream's `useTrueUid` constructor argument? Is
cert-only mode a third state, does it subsume `useTrueUid`, or should the
certificate fingerprint become the value `getUniqueId()` returns in cert-only
mode? Do not guess — this is the client half of the mesh pairing handshake and
its Sunshine counterpart (`CertOnlyAuth=1` in `serverinfo`) must agree.

### 4. `app/backend/nvhttp.h` — member declaration (~line 201)

Upstream added `bool m_UseTrueUid;`; the patch added `bool m_CertOnlyMode;`.
**Mechanical.** Both members can coexist, subject to the decision in #3.

## Handoff

Conflicts 1, 2 and 4 are mechanical. Conflict 3 is the only real work, and it is
a design decision that should be made together with the Sunshine side — see
`tinyland-inc/sunshine` branch `rebase/upstream-v2026.516.143833`, where the two
matching server-side patches cherry-picked **cleanly**.
