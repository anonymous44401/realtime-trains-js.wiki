[Back to all releases](https://github.com/anonymous44401/realtime-trains-js/wiki/Release-Notes)

---

Release notes for beta and release candidate releases can be found in the [release notes](https://github.com/anonymous44401/realtime-trains-js/releases) section in the repository. You can also find draft release notes for the next update on this page. The release notes on this page will be updated regularly, as changes are committed.

Code changes can be found at the bottom of this page.

Check out the [roadmap](https://github.com/anonymous44401/realtime-trains-js/wiki/Roadmap) to see what's coming to `realtime-trains-js` in the future.

---

# Version 2027.1.0 

## DRAFT Release Notes

**Version 2027.1.0** (Launched xx/01/2027).

This release introduced `realtime-trains-js` for the first time.

Check out the [source code](https://github.com/anonymous44401/realtime-trains-js/tree/v2027.1.0) for this release.

### Code Changes:

- **New features**
  - Added `getDepartures()`
  - Added `getService()`
  - Added `lookup()`

- Code Enhancements
  - None

- Error Handling
  - None

- Performance Improvements
  - None

- Refactoring
  - None

### Wiki Changes:

- Added the wiki

### Other Changes:

- None

## Bugs

- Please report any bugs by creating an issue

### Fixes:

- None

### Awaiting Allocation:

- None

## Other associated releases

<!-- - [Version 2027.2.2](https://github.com/anonymous44401/realtime-trains-js/releases/tag/v2027.2.2) -->
<!-- - [Version 2027.2.2 [RELEASE CANDIDATE 1]](https://github.com/anonymous44401/realtime-trains-js/releases/tag/v2027.2.2-rc.1) -->

- [Version 2027.2.2 [BETA 2]](https://github.com/anonymous44401/realtime-trains-js/releases/tag/v2027.2.2-beta.2)
- [Version 2027.2.2 [BETA 1]](https://github.com/anonymous44401/realtime-trains-js/releases/tag/v2027.2.2-beta.1)

## Changes to Code

Here we'll show where code implementation have changed and how to work around changes. Full documentation will be updated when the full, stable release is out.

## Beta Versions

`rtt._VERSION` can be used to get the current version of `realtime-trains-js`, which you can use when reporting issues or asking for help.

```js
import { RealtimeTrainsJs } from "lib/index.js"; 

const rtt = RealtimeTrainsjs("<YOUR_TOKEN>");

console.log(rtt._VERSION);
```

Example version and breakdown of Beta build numbers

```
#                 Beta version (1)
#                       v
2027.1.0b1 [BETA] (B2710101)
#                   ^^^^ ^^
#    version (2027.1.0)   |
#                         |
#                   beta build (01) -- build 99 will be the Beta release on GitHub.
#                                      Other builds are changes after commits
#

```
