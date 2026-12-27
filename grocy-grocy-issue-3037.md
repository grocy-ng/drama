# grocy/grocy #3037: Bug: Modals don't support Night mode

- URL: https://github.com/grocy/grocy/issues/3037
- Author: KaKi87 (https://github.com/KaKi87)
- State (cached): closed (reason: completed), locked: True
- Created: 2026-12-22T01:56:03Z
- Closed: 2026-12-22T09:03:00Z by berrnd
- Updated (cached): 2026-12-25T17:25:07Z
- Labels: invalid/unreproducible/missing-feedback
- Comments: 5
- ID / node: 7171968395 / I_kwDOBURtVs8AAAABq3uNiw

## Body

Hi,

It seems modal don't support the *Night mode* :

| <img width="1042" height="673" alt="Screenshot_2026-12-22_02-50-08" src="https://github.com/user-attachments/assets/05f6d7a0-defe-4be8-ba1b-eb3c51bc7bbb" /> | <img width="1042" height="473" alt="Screenshot_2026-12-22_02-51-09" src="https://github.com/user-attachments/assets/c567682c-2757-4ff8-b63d-fbe3ea8c8bc3" /> | <img width="1042" height="428" alt="Screenshot_2026-12-22_02-51-17" src="https://github.com/user-attachments/assets/77f9f4cb-80d7-41be-a202-d34e3ffdbb0e" />
| --- | --- | ---
| <img width="1042" height="428" alt="Screenshot_2026-12-22_02-51-29" src="https://github.com/user-attachments/assets/dcc72dc2-b3dd-40b4-b503-7aa16d500976" /> | <img width="1042" height="567" alt="Screenshot_2026-12-22_02-51-42" src="https://github.com/user-attachments/assets/ea64146a-1293-4e17-b6f8-e8c1cf6bbfa3" /> | <img width="1042" height="424" alt="Screenshot_2026-12-22_02-51-51" src="https://github.com/user-attachments/assets/169ae705-1381-4af5-aa56-4db2cad3e816" /> | <img width="1042" height="768" alt="Screenshot_2026-12-22_02-52-00" src="https://github.com/user-attachments/assets/c3b8aacc-faa0-436c-bd73-1a0e1dcf150a" />
| <img width="1042" height="619" alt="Screenshot_2026-12-22_02-52-11" src="https://github.com/user-attachments/assets/8faddc3d-d8f7-4205-b77c-82007d9d43a4" />

I don't know if it's a generality (I don't know of I checked them all), and if only modals are affected, but this is what I noticed so far.

Thanks

## Comments (from cached timeline)

### berrnd — 2026-12-22T09:03:00Z — https://github.com/grocy/grocy/issues/3037#issuecomment-7944540304

Please triple check again (and especially your Browser if using "Use system setting" for "Night mode") before taking my spare time on something:

https://github.com/user-attachments/assets/ab74a98e-0e6f-495e-9e0c-a6d687355c7d

### KaKi87 — 2026-12-24T02:42:30Z — https://github.com/grocy/grocy/issues/3037#issuecomment-8017956834

So, *On* turns modals dark, but *Use system setting* doesn't, that's still abug then :)

### berrnd — 2026-12-24T08:43:38Z — https://github.com/grocy/grocy/issues/3037#issuecomment-8026977327

> but Use system setting doesn't

Again, no:

https://github.com/user-attachments/assets/d0cf34f8-4c7c-483c-8424-7ee651df66d2

> that's still abug then

If it evidently works everywhere, except on your side, it can't be a bug. Again: Please triple check what your Browser does here (you even haven't mentioned any environment details). Unless you can provide a 100% reproducible example (as mentioned on the issue template), I can't help and it's only about wasting spare time, which I don't like that much.

### KaKi87 — 2026-12-25T16:59:37Z — https://github.com/grocy/grocy/issues/3037#issuecomment-8071721536

I'm using Vivaldi on Pop OS COSMIC, prefers-color-scheme returns dark, no other app with dark mode support has any issues, please stop the aggressivity, I didn't do anything to you.

### berrnd — 2026-12-25T17:24:59Z — https://github.com/grocy/grocy/issues/3037#issuecomment-8072223125

> Vivaldi

Unsupported based on what's clearly mentioned in README: https://github.com/grocy/grocy#platform-support

> please stop the aggressivity

I'm just pointing out without flowery words that not providing reproducible examples (as mentioned on the issue template), not providing any real details (as also mentioned on the issue template) and now obviously not even having a look at README is straight up wasting my spare time. And since I hate that, we're now done here. Merry Christmas.

## Timeline events

- 2026-12-22T01:56:05Z — labeled by KaKi87 label=bug
- 2026-12-22T09:02:51Z — unlabeled by berrnd label=bug
- 2026-12-22T09:02:51Z — labeled by berrnd label=invalid/unreproducible/missing-feedback
- 2026-12-22T09:03:00Z — commented by berrnd
- 2026-12-22T09:03:00Z — closed by berrnd state_reason=None
- 2026-12-24T02:42:30Z — commented by KaKi87
- 2026-12-24T08:43:38Z — commented by berrnd
- 2026-12-25T16:59:37Z — commented by KaKi87
- 2026-12-25T17:24:59Z — commented by berrnd
- 2026-12-25T17:25:07Z — locked by grocy reason=None

## Recovery provenance

- Source: OctoDroid (com.gh4a 4.6.15) OkHttp cache on this device, `cache/api-http/`
- Issue: `c5fe4b848b5cfa28370f22e7cb2f2251.0/.1`, `GET https://api.github.com/repos/grocy/grocy/issues/3037`, HTTP 200, fetched 2026-12-25T17:38:33Z, ETag `W/"a0caf31f67a4d9e01a7c77ff7bea1df6499cffc23607d51c2969f751477db694"`, Last-Modified 2026-12-25T17:25:07Z
- Timeline: `dd95a7fbc18aca6489b5d3bec9507239.0/.1`, `.../issues/3037/timeline?page=1&per_page=100`, fetched 2026-12-25T17:38:33Z
- Reactions (same cache): `[]` (0)
- Live check 2026-12-26: GitHub API returns `410 Gone — "This issue was deleted"`
