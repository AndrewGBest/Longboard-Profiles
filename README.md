# Crumpet Browser Profiles

Shared website profiles for [Crumpet Browser](https://github.com/OnCrumpet/Crumpet-Browser),
the web browser for TVs, plus the list of verified sites.

Part of [Crumpet](https://github.com/OnCrumpet). Crumpet Browser was called Longboard until
0.4.0, and this repository moved here from `AndrewGBest/Longboard-Profiles`; a Longboard
still in use reads the list at the old address, which GitHub sends on here.

**Status: early.** A handful of profiles so far (see `profiles/`), each
written from an outline of the live site. Crumpet Browser is released and fetches
this catalogue at most once a day, so what is merged here reaches people's
TVs within a day. The format (version 1) may still gain keys.

Most sites need no profile: Crumpet Browser's generic mode drives them as they
are. A profile is for the finishing touches.

## What is here

| Path | What |
|---|---|
| `profiles/<domain>/` | One folder per website: `profile.json`, `outline.txt` (the evidence), `NOTES.md` (what was tested) |
| `index.json` | Built from the above by `npm run index`: every profile with the checksum of its file, plus the verified sites. This is the file Crumpet Browser downloads, at most once a day; it then fetches each profile listed and checks it against its checksum |
| `verified-sites.json` | Websites a person has reviewed and found to carry non-malicious advertising. Crumpet Browser starts with ad blocking off on these; the person can still switch it on |
| `template/profile.json` | Copy this to start a profile |
| `scripts/` | The checks that run on every pull request, and the index builder |

A profile is data, not a program. It says where things are on one website so
Crumpet Browser's highlight moves sensibly. It cannot run code. The format is
described in
[PROFILES.md](https://github.com/OnCrumpet/Crumpet-Browser/blob/main/docs/PROFILES.md).

## Adding or fixing something

See [CONTRIBUTING.md](CONTRIBUTING.md). In short: one folder per site, open a
pull request, the checks must pass, a maintainer reviews it.

Run the checks yourself with Node 22 or newer, and rebuild the index after
changing a profile or the verified list:

```
npm run index
npm run check
```

The check fails if `index.json` is out of date.

## Licence

Everything here is released under CC0-1.0: free for anyone to reuse, for any
purpose, with no conditions.

This project is independent. It is not affiliated with any website listed
here. Site names are used only to say which website a file is for.
