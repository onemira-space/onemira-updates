# Publishing OneMira updates

Apply this checklist to releases and corrections. Work only on the products
and channels the publisher authorized. Keep unrelated feeds byte-identical.

1. Compare each product with its last public version. Draft short, specific
   notes about what users can do or what now works better. Mention required
   app support. Avoid internal test results, unexplained terminology and
   alarming or absolute claims. Preserve required warnings and explain any
   action users need to take.
2. Check the text shown by the app as well as the GitHub release description.
   Follow the [C1 guide](firmware/bh1098/README.md) for firmware. For desktop
   releases, review both languages in the app release source and verify the
   actual macOS and Windows release surfaces. Keep locale and platform
   differences accurate.
3. Review update eligibility and prompt behavior separately. Copy edits
   must preserve versions, upgrade policy, URLs and artifact hashes.
4. Use the authorized signing and publication workflow. Never commit signing
   keys or private test data. Keep published binaries immutable.
5. Fetch the public feeds from https://updates.onemira.com after deployment.
   Verify applicable signatures, compare downloaded artifacts with approved
   sizes and SHA-256 hashes, and check the public notes and unrelated feeds.
   Report any mismatch or pending deployment before claiming completion.
