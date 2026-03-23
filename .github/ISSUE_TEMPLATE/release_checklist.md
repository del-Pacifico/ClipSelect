# 🚀 Release Checklist – ClipSelect

> This checklist must be completed before merging into `main` or publishing a new version.

---

## 📦 Release Information

- **Version:** (e.g., 2.08.51 → 2.08.52)
- **Release Type:**
  - [ ] Patch (bug fixes)
  - [ ] Minor (new features, non-breaking)
  - [ ] Major (breaking changes)
- **Branch:** (e.g., `dev → main`)
- **Release Date:** (YYYY-MM-DD)

---

## 🔍 Scope Validation

- [ ] All related issues are completed and linked
- [ ] Scope matches planned release (no hidden changes)
- [ ] No unintended features included

---

## 🧪 Functional Validation

- [ ] Core features working correctly:
  - [ ] Image detection
  - [ ] Download flow
  - [ ] Gallery extraction
  - [ ] Bulk download
  - [ ] Hotkeys
- [ ] Edge cases validated (empty DOM, broken images, lazy loading, etc.)
- [ ] No regression detected from previous version

---

## 🌐 Browser Compatibility

- [ ] Chrome (latest)
- [ ] Edge (latest)
- [ ] Brave (latest)
- [ ] Chromium-based (>= v93)

---

## ⚙️ Performance & Stability

- [ ] No memory leaks (listeners, intervals, observers cleaned)
- [ ] No console errors in normal flow
- [ ] Performance acceptable on image-heavy pages
- [ ] No blocking operations in UI thread

---

## 🛡️ Error Handling & Logging

- [ ] All critical flows wrapped with try/catch
- [ ] Console logs are meaningful and professional (English)
- [ ] User-facing errors handled via toast (no silent failures)
- [ ] No sensitive data exposed in logs

---

## 🧩 MV3 Compliance

- [ ] No persistent background scripts (Service Worker only)
- [ ] No orphan listeners or timers
- [ ] Proper use of `chrome.storage` (async-safe)
- [ ] Permissions are minimal and justified

---

## 📁 Code Quality

- [ ] Code follows project conventions
- [ ] No dead code or commented legacy blocks
- [ ] Functions are modular and readable
- [ ] No duplicated logic (DRY principle applied)

---

## 🧾 Documentation

- [ ] README.md updated (if applicable)
- [ ] Technical docs updated (`/docs`)
- [ ] Feature behavior clearly documented

---

## 📝 CHANGELOG (REQUIRED)

- [ ] CHANGELOG.md updated
- [ ] Entries follow format:
  - Added
  - Fixed
  - Changed
  - Removed
- [ ] Version and date are correct

---

## 🔐 Security & Permissions

- [ ] No unnecessary permissions added
- [ ] No external unsafe scripts
- [ ] CSP compliance verified (if applicable)

---

## 🧪 Pre-Release Testing

- [ ] Manual test completed
- [ ] Test scenarios documented
- [ ] Critical flows validated twice

---

## 📦 Build & Packaging

- [ ] Version updated in `manifest.json`
- [ ] Icons and assets included
- [ ] No debug-only code shipped
- [ ] Extension loads correctly as unpacked

---

## 🔁 Rollback Plan

- [ ] Previous stable version identified
- [ ] Rollback steps documented
- [ ] Known risks documented

---

## ✅ Final Approval

- [ ] PR reviewed and approved
- [ ] No unresolved comments
- [ ] Ready for merge to `main`

---

## 🎯 Post-Release (Optional but recommended)

- [ ] Tag created in repository
- [ ] Release notes published
- [ ] Monitoring for user issues (first 24h)

---

> 🚨 A release must NOT proceed if any critical checkbox is incomplete.