# Troubleshooting

Format: **Symptom → Cause → Fix → Status**. Real error text is recorded verbatim when available.

## T-01: Root filesystem too small for planned deployment (2026-12-06)
- **Symptom:** root LV `/dev/ubuntu-vg/ubuntu-lv` was 120 GiB.
- **Cause:** default install sizing, not planned around Sunbeam's control plane, which stores its data on root.
- **Fix:** LV expanded online to 150 GiB. Filesystem ~148 GiB, ~129 GiB free.
- **Status:** ✅ resolved

## T-02: No stable 2026.1 channel for the `openstack` snap (2026-12-06)
- **Symptom:** Snap Store lists `2026.1/beta` and `2026.1/edge`, but not `2026.1/stable`.
- **Cause:** stable channel not yet published. Older stable tracks don't support Ubuntu 26.04.
- **Fix:** pending. Re-check official docs, then choose stable or a documented pre-release channel.
- **Status:** 🔄 open
