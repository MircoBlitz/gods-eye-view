# Upstream evidence

Source assessed against God's Eye View `v0.4.0`, commit `1bfcd6603025ec744aefcaa75e7ef824ea7f084d`. Source inspection is not a runtime test; see [test results](test-results.md) for actual validation.

| Packaging decision | Upstream evidence |
|---|---|
| Moving Node 24 Alpine base | `package.json` requires `>=24.14.0 <25` or Node 26; the base tracks Node 24 patch updates |
| Run `npm run dev` | The script runs Vite, whose standalone server owns the client and required provider proxies |
| Do not use the upstream Docker launcher | `scripts/docker-start.mjs` adds the Docker gateway to trusted Provider Settings peers for upstream's loopback-bound personal-install setup; shared-LAN packaging must not grant that trust |
| Listen on port 4173 with `HOST=0.0.0.0` | The standalone configuration reads these settings; `build/allowedHosts.js` still enforces explicit host admission |
| Keyless first start | README documents Esri/OSM, live feeds, and Panoramax/KartaView Street Level without a provider key |
| Environment-based credentials | Standalone Vite loads provider environment variables; Provider Settings keeps local socket/Host/Origin admission checks |
| Explicit LAN hostnames | `build/allowedHosts.js` rejects wildcard/suffix entries; `GEV_ALLOWED_HOSTS` permits named hosts |
| Public client credentials | `build/vite.js` injects Google Maps, Cesium ion, and Mapillary client values into the browser; `SECURITY.md` documents restrictions |
| Separate Google server key | `server/providers/places/google-key.js` prefers `GOOGLE_MAPS_SERVER_API_KEY` for server requests and otherwise falls back to the browser key |
| Optional Gemini and Ontario keys | Their provider modules keep permanent keys server-side; neither is required for startup |
| Typed chat | `server/providers/common/textChat.js` requires same-site Origin, keeps API keys server-side, bounds bodies to 512 KB and calls to 60 seconds; chat has separate rate-limit windows inheriting provider caps |
| OpenAQ and Local News | `OPENAQ_API_KEY` and `WORLDNEWSAPI_KEY` are optional server-side keys; missing keys are explicit states. World News caching requires the operator's prior written provider permission |
| Search privacy and defaults | Release notes remove the Omnibar's private-text heuristic; `NOMINATIM_URL` is opt-in, while Photon and bundled place packs remain available |
| Optional rail packs | The release documents 28 out-of-box feeds; Renfe long/medium distance and KTMB need optional locally built path/schedule packs, not built by this image |
| Request boundaries | `src/localRequestGate.mjs` and provider admission reject foreign Origin, cross-site metadata, and forwarded requests on cost-bearing routes |
| No persistent application volume | Shared packaging has no application database; GhostMaps downloads and TomTom budget state are disposable container-layer files |
| Preserve the existing TomTom template default | The template keeps its existing 40,000-tile budget; v0.4.0 upstream defaults to 6,000. This is an intentional retained configuration, not a billing cap |
| Reviewed release archive | GitHub's tag-ref API returns `v0.4.0` directly as the recorded commit; downloaded commit-archive SHA-256 is `4da8aa49f2d3ee3dd8e31e6f6dd3e9f86fdcce223b1ac95d28a44259b086c718` |
| Retain the Unraid image build | v0.4.0 has an official Dockerfile and Compose setup, but the inspected release, README, Compose and CI identify no published application-image reference; Compose builds from source and bind-mounts the checkout. This is not an exhaustive registry search |

Primary sources: [v0.4.0 release notes](https://github.com/bilawalsidhu/gods-eye-view/releases/tag/v0.4.0) and [v0.4.0 tree](https://github.com/bilawalsidhu/gods-eye-view/tree/v0.4.0). License and dataset qualifications remain in [third-party notices](../THIRD_PARTY_NOTICES.md) and upstream `DATA_SOURCES.md`.

The server is an exploratory development/preview service, not a hardened authenticated multi-user deployment.
