# CRYPTO-01 / H13
- [x] Opt-in validated SSH policy candidate and explicit approval; keep stopped daemon stopped; sshd config 0600.
- [ ] Operator: inventory public keys using [workstation](https://github.com/AlbanAndrieu/ansible-workstation/pull/57); verify console access, backups, effective `sshd -T -C` and old/new client positive/negative tests. Apply on canary only; restore backup on failure. Compatibility with old OpenSSH (RequiredRSASize available) is mandatory, no fallback to weak crypto.
- [ ] Progressively require hybrid transport; migrate signatures separately; [central policy](https://github.com/AlbanAndrieu/nabla-compose/pull/542). Runtime NOT_RUN.
