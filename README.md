# nearestsky.com

The website of the Nearest Sky iPhone app: the home page, the privacy policy and the support
page, plus the app's remote search settings. Every push to `main` publishes the site with GitHub
Pages (`.github/workflows/pages.yml`), usually within a minute or two.

```
index.html                  https://nearestsky.com/
privacy/index.html          https://nearestsky.com/privacy/   (the app's privacy policy link)
support/index.html          https://nearestsky.com/support/   (App Store support URL)
config/search-policy.json   https://nearestsky.com/config/search-policy.json   (SEARCH_POLICY_URL)
assets/                     icon sizes, Apple's official App Store badge (unmodified), three
                            store screenshots, share.jpg (the link preview image, og:image)
```

The workflow publishes only the files and folders listed above: a new top-level folder must be
added to its "Assemble the site" step.

The hourly rain and snow map is not here: it is published at data.nearestsky.com by the
`nearest-sky-hints` repository.

## Keep the privacy policy true

The privacy policy describes the release configuration. Version 1.0 has plain travel links with
no affiliate ids. Open-Meteo is used only when the air-quality filter is offered, and usage
sharing is off. The affiliate version of the policy (Travelpayouts, "Ad" labels) is in commit
617e18c, ready for the update that adds partner ids. Update the policy (and its date) before
shipping a build that changes any of these, for example one that sets
`USAGE_STATS_URL`.

## The search settings (remote levers)

The app reads `config/search-policy.json` at launch and keeps it for 6 hours, so a change reaches
every device within about 6 hours, without an app update. A file it cannot read is ignored: the app
keeps the last good copy for up to 7 days and then uses the settings built into it. The publish
workflow refuses a file that is not valid JSON.

| To | Set |
| --- | --- |
| Pause all searching (for example when the WeatherKit quota runs out) | `"paused": true` and a `"pauseMessage"` for readers, such as `"Searching is paused for a few hours. Please try again later."` |
| Spend fewer WeatherKit calls per search (30 → 18) | `"active": "frugal"` |
| Set the calls per search exactly (6 to 40) | `"overrides": { "capPerSearch": 20 }` |
| Lower the calls one device may make per day | `"overrides": { "dailyDeviceCap": 150 }` |
| Stop using the rain and snow map | `"overrides": { "usesWeatherHints": false }` |
| Turn the affiliate links into plain links (no partner ids, no "Ad" label) | `"affiliateLinks": false` |
| Stop the app asking for App Store ratings (the "Rate Nearest Sky" link in Settings stays; app 1.1 and later) | `"reviewPrompt": false` |
| Leave one travel partner out | `"disabledPartners": ["kiwi"]` (ids: `aviasales`, `kiwi`, `tripcom`, `omio`, `skyscanner`, `appleMaps`, `rome2rio`) |

Set since 2026-11-30: `"disabledPartners": ["tripcom", "omio"]`. Without partner ids their links
cannot prefill the search: Trip.com needs its own numeric city id, and Omio needs a `/links/<id>`
from an Omio affiliate account. Rome2Rio still offers trains and buses.

Undo a lever by putting the original value back (the file as first published is
`{"active": "standard", "overrides": {}, "paused": false, "pauseMessage": null, "affiliateLinks": true, "disabledPartners": []}`).
App versions older than a key ignore it.

## Setup (once)

1. Settings → Pages: source **GitHub Actions**; custom domain `nearestsky.com`; **Enforce HTTPS**
   once offered.
2. DNS at the registrar: the apex `nearestsky.com` gets A records `185.199.108.153`,
   `185.199.109.153`, `185.199.110.153`, `185.199.111.153` and AAAA records `2606:50c0:8000::153`,
   `2606:50c0:8001::153`, `2606:50c0:8002::153`, `2606:50c0:8003::153` (remove any parking or
   forwarding record); `www` is a CNAME to the GitHub user's `github.io` host. The `data`
   subdomain belongs to the `nearest-sky-hints` repository; leave it as it is.
3. Check: `https://nearestsky.com/privacy/` shows the policy (not a parking page), and
   `https://nearestsky.com/config/search-policy.json` returns the JSON above.
