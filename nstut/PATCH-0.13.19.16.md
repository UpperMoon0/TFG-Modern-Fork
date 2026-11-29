# TFG 0.13.19-nstut.16 — Client startup and upgrade reconciliation

- Pin Player Animator for the Forge 1.20.1 client; verified its published JAR contains the missing IAnimation class and recorded its SHA-256.
- Reconcile stale Greate and Sophisticated Core JAR families on both sides, retaining the existing side-specific desired artifact and transaction backups.
- Replace the missing FancyMenu Modrinth texture reference in both title-screen layouts with the existing packaged button texture.
- Keep all existing gameplay and physics pins unchanged. The Valkyrien Skies sculk interface-mixin error and third-party resource/thread warnings need separate runtime validation; the supplied client log reached the title screen.
- Reject incomplete sparse-checkout manifest generation; retain every prior overlay destination and checksum, including both deep Wanderlite worldgen definitions. The unpublished .14 and .15 candidates are superseded; the parity regression uses the exact .13 ancestor commit, which is available in the CI bounded checkout.
- Manifest target regression tests and fork validation pass. Full client launch verification remains required.
