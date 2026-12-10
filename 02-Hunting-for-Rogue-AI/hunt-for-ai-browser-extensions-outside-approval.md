# Hunt for AI browser extensions outside approval

> **TLP:CLEAR**

- **Published** 2026-12-09
- **Last updated** 2026-12-09

For a seven-day review, compare the current managed Chrome extension report with the approved extension list and last week's snapshot. Look for a verified AI extension installed outside its approved scope. Google's report covers enrolled browsers and can show extension IDs, installs, install type, requested permissions, and website access; new data can take up to 24 hours to appear. [Chrome app and extension usage report](https://support.google.com/chrome/a/answer/9902456)

## What to check

1. Confirm browser reporting is enabled and note when each browser last reported. Export the Apps & extensions usage report from the Google Admin console. A recently installed extension may be absent while reporting catches up. [Chrome app and extension usage report](https://support.google.com/chrome/a/answer/9902456)
2. Match the extension's stable ID, affected browser or profile, and installation policy to the approval list. Check its store listing or reviewed owner information to establish whether it provides AI features. Do not classify it from its name alone. The details page shows installed browsers and profiles, requested permissions, and requested website access. [Chrome extension details](https://support.google.com/chrome/a/answer/10836225)
3. For a verified AI extension outside approval, check the owner and change records. If you need to determine actual use, review approved service or network evidence separately. A requested website permission describes a capability, not proof that content was sent. [Chrome extension permissions](https://developer.chrome.com/docs/extensions/develop/concepts/declare-permissions)

## Made-up example

| What the report shows | What it means | Next check |
| --- | --- | --- |
| Extension A has a reviewed AI purpose and an approval for its browser group. | Expected installation. | Keep the approval reference. |
| Extension B has a reviewed AI purpose but no matching approval. | Possible approval gap. | Verify the browser, owner, and policy. |
| Extension C has no reliable product details. | AI classification is unknown. | Review the listing or owner before labeling it. |

An installation report does not establish when an extension was installed, whether someone used it, or whether data left the browser. Coverage is limited to enrolled browsers that report; keep stale or missing reports visible. [Chrome reporting limits](https://support.google.com/chrome/a/answer/9902456)

## References

- [Chrome app and extension usage report](https://support.google.com/chrome/a/answer/9902456)
- [Chrome extension details](https://support.google.com/chrome/a/answer/10836225)
- [Chrome extension permissions](https://developer.chrome.com/docs/extensions/develop/concepts/declare-permissions)

