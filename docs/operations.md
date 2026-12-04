# Operations

## Start and health

The container starts the upstream Vite server with `npm run dev` on port `4173`. Docker health checks the root page every 30 seconds. It does not use upstream's gateway-trusting Docker launcher; shared-network clients must configure keys through Unraid rather than Provider Settings.

A healthy root page proves that the web server answers; it does not prove every external provider is available. Verify layers individually in the UI.

## Logs

Use the Unraid Docker log view. Provider failures should be diagnosed without copying credentials into commands or support reports.

## Updates

Before changing the pinned upstream revision:

1. Read upstream release and security notes.
2. Record the running image ID.
3. Update both `GEV_COMMIT` and `GEV_ARCHIVE_SHA256` in `Dockerfile`.
4. Build and execute the validation plan.
5. Publish only the validated multi-architecture image.

There is no persistent application database to migrate or back up. Provider credentials remain in the Unraid template configuration. GhostMaps downloads and the TomTom daily-budget counter live in the disposable container layer; recreating the container removes them and resets that counter. The template retains its existing TomTom budget default of 40,000 tiles, while v0.4.0 upstream defaults to 6,000. Review the provider's quota before enabling it; neither limit is a billing cap.

## v0.4.0 optional settings

The template adds OpenAQ air quality and World News API Local News keys, both empty by default. World News API requires its prior written caching permission before use. Air quality reports KEY REQUIRED without OpenAQ; the former Canadian AQHI source is retired. Keyless GDELT conflict news is independent of the Local News key.

Typed chat reuses the configured OpenAI or Gemini key. Its separate per-client windows inherit `GEV_RATELIMIT_OPENAI_PER_MIN` and `GEV_RATELIMIT_GEMINI_PER_MIN`; advanced overrides are `GEV_RATELIMIT_OPENAI_CHAT_PER_MIN` and `GEV_RATELIMIT_GEMINI_CHAT_PER_MIN`. Optional model overrides are `OPENAI_CHAT_MODEL` and `GEMINI_CHAT_MODEL`. These are quota guards, not billing caps. Do not mount Codex credentials or enable OAuth preferences for this shared integration.

Nominatim is off by default. Set `NOMINATIM_URL` only for an endpoint you are authorized to use. Optional rail path/schedule packs are not built or persisted by this image. Other upstream advanced settings can be added as environment variables after reviewing their terms; this template is not an exhaustive provider inventory.

## Uninstall

Removing the container removes its transient caches. Removing the image reclaims image storage. The template file and Unraid's saved container configuration are separate and can be removed through Unraid when no longer required.
