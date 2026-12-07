# Security & Clean-Room Release Policy (`github.com/guma-robots`)

- **Clean-Room Release Controls (Phase 1)**: Repositories prepared under the Phase-1 clean-room pipeline (`unitree-sonic-quest3-teleop`, `unitree-layered-semantic-map`, `humanoid-motion-retarget-cluster`, and `.github`) are staged as parentless single-commit snapshots with empty `.git/hooks/`, zero internal remotes, zero Python bytecode caches, full Git object-store reachability (`git fsck --full --strict --no-reflogs --unreachable`), and fail-closed secret, IP, and PII scanning required prior to public publication.
- **Responsible Disclosure**: Report security issues in our open-source repositories via https://www.lllrobots.com/en/contact.html#rfq-form or `+86 400-160-6010`.
- **Physical Robot Safety**: Offline pre-flight validators never replace wired emergency stops, `unitree_mujoco` simulation dry-runs, or load-rated overhead gantries on physical Unitree humanoids.
