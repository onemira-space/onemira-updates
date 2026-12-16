# OneMira C1 firmware updates

The [public feed](https://updates.onemira.com/firmware/bh1098/stable.json)
uses [schema v2](../schema-v2.json). Desktop apps read `release_notes`
from [stable.json](stable.json). Editing the GitHub release description
alone leaves the in-app message unchanged.

## Write the update prompt

- Write one to three short lines, one user-visible change per line. Start
  with the most helpful change. Use plain English for the current shared
  field. GitHub can also include translations with the same meaning.
- Example — “With a compatible app, you can switch from Bluetooth to USB
  while transferring recordings without starting over.”
- Use actual line breaks in the text passed to the publisher. Check that
  macOS and Windows show every line. The apps can replace the entire message
  with generic text when they detect engineering terms, or truncate it
  after three items.
- Keep build identifiers, diagnostics and internal acceptance records out
  of public copy. Keep required notices clear and actionable. An exception
  for one release never authorizes another.

## Publish or correct notes

1. Verify the previous public signature and record the current feed and
   GitHub asset identities. Review the final wording including any automatic
   notices. Confirm the intended update prompt without changing its policy.
2. For a wording correction, change only `release_notes`. Preserve the
   publication time, compatibility fields and both BLE and USB artifacts.
   Sign the exact final JSON bytes with the authorized Ed25519 publisher
   and commit [stable.json.sig](stable.json.sig) together with the feed.
   Update the matching GitHub release description within the authorized scope.
3. Wait for deployment. Verify the live [signature](https://updates.onemira.com/firmware/bh1098/stable.json.sig)
   over the downloaded feed, compare its notes with the approved copy and
   recheck the release assets. Complete the [release checklist](../../AGENTS.md).
