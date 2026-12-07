# Finamp Architecture Notes (read-only snapshot)

## Jellyfin auth & token storage
- `lib/services/finamp_user_helper.dart`: manages current user (Isar `FinampUser` id=0), builds `Authorization` header via `jellyfin_api.getAuthHeader(...)`; caches user, exposes Riverpod `finampCurrentUserProvider`; migrates legacy Hive users.
- `lib/services/jellyfin_api_helper.dart`: Chopper/Jellyfin client wrapper; holds temp baseUrl during login; `authenticateViaName`/`authenticateWithQuickConnect` save `FinampUser` (public/local address, accessToken, serverId, views) through `FinampUserHelper`; `logoutCurrentUser()` calls API then removes user; builds request URLs/paths from selected base URL.
- `lib/services/jellyfin_api.dart`: Chopper API definitions (`AuthenticateByName`, `AuthenticateWithQuickConnect`, logout, items, playback info, etc.); interceptor injects auth headers and resolves base URL (temp or current user); redirect/auth handling.
- `lib/models/finamp_models.dart`: `FinampUser` persisted model (Isar collection + HiveType legacy) stores tokens/addresses/preferences/customHeaders/currentView; `FinampSettings` also stores device/client-cert/redirect flags.

## Stream URL resolution
- `lib/services/music_player_background_task.dart` (`_queueItemToAudioSource`, `_trackUri`): maps queue item -> local file `Uri.file(...)` when `downloadedTrackPath` exists; else builds Jellyfin URL (`Items/<id>/File` for direct play, `Audio/<id>/main.m3u8` for transcode) with query params (codec/container/sampleRate/bitrate/maxAudioChannels/playSessionId/ApiKey when needed). Uses `FinampUserHelper` baseURL/token headers.
- `lib/services/jellyfin_api_helper.dart`: `getTrackDownloadUrl()` builds download/stream URLs; also provides playback-info/reporting endpoints used around playback.
- `lib/services/data_source_service.dart`: listens for offline/transcode/baseURL setting changes; decides queue reload behavior (auto/manual prompt) when source changes.

## Audio pipeline (media_kit, audio_service, queue)
- `lib/main.dart`: initializes logging/DB/Hive/Isar/providers; registers singletons (`JellyfinApiHelper`, `DownloadsService`, `MusicPlayerBackgroundTask` audio handler, `QueueService`, `AudioServiceHelper`, `PlaybackHistoryService`, etc.); wires startup/shutdown.
- `lib/services/music_player_background_task.dart`: `audio_service` `BaseAudioHandler` wrapping `just_audio` `AudioPlayer` (`just_audio_media_kit` backend deps in `pubspec.yaml`); manages play/pause/seek/speed/loop/shuffle, fades/volume normalization, queue-to-player source mapping, media notifications, Android Auto/CarPlay hooks, playback state stream.
- `lib/services/queue_service.dart`: app-level queue domain (previous/current/next-up/queue, shuffle/order/loop/speed persistence, saved queue restore, radio/autoplay hooks); syncs with audio handler sequence/index; emits queue/current-track streams for UI; persists queue state in Hive (`Queues`).
- `lib/services/audio_service_helper.dart`: high-level actions (shuffle all, instant mix, play random/surprise me, start playback requests) by fetching items then delegating to `QueueService`.
- `lib/services/media_state_stream.dart` / `progress_state_stream.dart`: expose combined player state for UI.

## Data layer (Isar + Hive)
- Isar (`lib/main.dart` `Isar.open`): schemas `DownloadItem`, `IsarTaskData`, `FinampUser`, `DownloadedLyrics` in DB `finamp_db.isar`; also opened in background isolate for API/download work.
- Hive (`lib/main.dart` + `lib/hive_registrar.g.dart`): boxes `FinampSettings`, `Queues` (`FinampStorableQueueInfo`), `OfflineListens`, `CachedThemes` (+ migration boxes for legacy users/theme/locale). Settings/user/download metadata migrated from older Hive layouts.
- `lib/models/finamp_models.dart`: central persisted/domain models (settings, user, queue items/sources, download models, offline listen, theme cache, etc.) with Hive/Isar/JSON annotations.
- `lib/models/jellyfin_models.dart`: Jellyfin DTOs/enums/IDs.
- `lib/services/finamp_settings_helper.dart`: settings accessors/mutations over Hive settings box + provider invalidation.

## State / DI
- DI: `get_it` singleton registry (`lib/main.dart`) for API helper, downloads, queue/audio services, user helper, Isar, Riverpod `ProviderContainer`, platform helpers.
- State: Riverpod (`flutter_riverpod`) for settings/user/providers/UI state (`lib/services/*_provider.dart`, `finamp_settings_helper.g.dart`, `music_providers.dart`, `current_album_image_provider.dart`, etc.); `ProviderContainer` bridged into GetIt for service-layer reads/listens.
- UI navigation: `go_router` routes in `main.dart`.

## flutter_rust_bridge usage
- No `flutter_rust_bridge` / `frb_generated` / Rust bridge usage found in `lib/` or `pubspec.yaml` dependency list (only normal Flutter/Dart deps present).

## Downloads
- `lib/services/downloads_service.dart`: orchestrates download lifecycle (queue/sync/repair/delete, status/count streams, background_downloader integration, task queue, permissions/path handling); uses Isar download records.
- `lib/services/downloads_service_backend.dart`: `IsarTaskQueue`/`IsarPersistentStorage` for `background_downloader`, task serialization (`IsarTaskData`), sync node/download execution helpers.
- `lib/models/finamp_models.dart` (+ related download models): `DownloadItem`/stub/state/path/profile metadata persisted in Isar/Hive-era structures.
- Playback uses downloaded files preferentially via `QueueService`/`MusicPlayerBackgroundTask` extras (`downloadedTrackPath`, offline checks).

## 5 best places to plug in a second media source
1. `lib/services/music_player_background_task.dart` (`_queueItemToAudioSource`/`_trackUri`): single choke point for resolving a playable `AudioSource`; add source-aware resolver (Jellyfin/local/second source) behind same queue item contract.
2. `lib/services/queue_service.dart`: owns queue construction, source metadata (`QueueItemSource*`), save/restore, next-up/radio behavior; add source IDs/names and source-aware reload/start rules here.
3. `lib/services/jellyfin_api_helper.dart` + `lib/services/finamp_user_helper.dart`: isolate Jellyfin-specific auth/URL/item fetch behind an abstraction; introduce parallel account/client manager or media-provider interface.
4. `lib/services/audio_service_helper.dart` (and browse/play entrypoints like `lib/components/global_snackbar.dart` actions, screens calling it): central "fetch items then startPlayback" layer; route by source instead of assuming Jellyfin library/view IDs.
5. `lib/services/downloads_service.dart` / `downloads_service_backend.dart` + `lib/models/finamp_models.dart`: extend download identity/path/metadata to include provider namespace; keeps offline playback and sync compatible with multiple origins.
