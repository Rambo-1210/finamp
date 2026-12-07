# Finamp Feature Gap Analysis

Status legend: **Present** = implemented; **Partial** = limited/indirect support;
**Missing** = no implementation in `lib/`. Based on `docs/ARCH_NOTES.md`,
`docs/FEATURES.md`, and source verification.

| Feature | Status | Evidence / file paths |
|---|---|---|
| WebDAV source | **Missing** | No matches in `lib/`; only Jellyfin base-URL handling in `lib/services/jellyfin_api.dart`, `lib/services/finamp_user_helper.dart` |
| Google Drive source | **Missing** | No matches in `lib/`; data layer is Jellyfin + local downloads (`lib/services/downloads_service.dart`) |
| Dropbox source | **Missing** | No matches in `lib/` |
| Subsonic source | **Partial** | Only Navidrome connection probe (port 4533 + `/jellyfin` retry) in `lib/components/LoginScreen/login_flow.dart:234-320`; no Subsonic API client |
| Parametric EQ | **Missing** | No EQ/audio-effect code; `Icons.equalizer_rounded` at `lib/screens/settings_screen.dart:178` is only the Volume Normalization icon |
| Gapless playback | **Present** | `lib/services/music_player_background_task.dart:306,387` (`isGaplessSupportRequired`, `prefetchPlaylist`) |
| Crossfade | **Missing** | Only play/pause volume fades (`audioFadeIn/OutDuration`) in `lib/services/music_player_background_task.dart`; no track-to-track crossfade |
| ReplayGain | **Present** | `lib/screens/volume_normalization_settings_screen.dart`; `_replayGainVolume` in `lib/services/music_player_background_task.dart`; `lib/services/finamp_settings_helper.dart` |
| Smart playlists | **Missing** | No smart/criteria-based playlist code; playlists are static (`lib/screens/playlist_edit_screen.dart`) |
| Casting | **Partial** | Apple AirPlay only via `flutter_to_airplay` in `lib/menus/output_menu.dart` and `lib/services/output_route_provider.dart`; no Chromecast/DLNA |
| Android Auto | **Present** | `lib/services/android_auto_helper.dart`; registered in `lib/main.dart:475` |
| CarPlay (context) | **Present** | `lib/services/carplay_helper.dart`; registered in `lib/main.dart:515` |

Notes:
- Multi-source plugins are architectural only; `ARCH_NOTES.md` lists five
  insertion points for a second source, but none is implemented.
- Subsonic "support" is a login reachability heuristic, not a media provider.
- AirPlay is OS-route casting; a general casting protocol is absent.
