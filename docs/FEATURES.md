# Finamp — User-Facing Features

Finamp is a Jellyfin music client for Android, iOS and desktop. Features are grouped by area;
each entry names the primary implementation file.

## Onboarding & Server Connection
- Server login: discovery, URL entry, credentials, user selection — `lib/screens/login_screen.dart`
- Advanced login (custom headers, auth tweaks) — `lib/screens/advanced_login_options_screen.dart`
- Quick Connect remote device authorization — `lib/menus/quick_connect_authorization_menu.dart`
- Client certificate authentication — `lib/menus/client_certificate_authentication_menu.dart`
- Server sharing / invite management — `lib/menus/server_sharing_menu.dart`
- Saved users and logout — `lib/services/finamp_user_helper.dart`, `lib/components/SettingsScreen/logout_list_tile.dart`

## Library Browsing & Discovery
- Tabbed library: Home, Albums, Artists, Playlists, Tracks, Genres — `lib/screens/music_screen.dart`
- Customizable Home sections and quick-action buttons — `lib/components/HomeScreen/home_screen_content.dart`
- Album detail and track list — `lib/screens/album_screen.dart`
- Artist detail, discography and appearances — `lib/screens/artist_screen.dart`
- Genre browsing — `lib/screens/genre_screen.dart`
- Search plus sort/filter controls — `lib/screens/music_screen.dart`, `lib/components/MusicScreen/sort_and_filter_row.dart`
- Grid/list view style and music library selection — `lib/screens/view_selector.dart`, `lib/components/MusicScreen/item_card.dart`
- Instant mix, mix builder and radio mode — `lib/components/menuEntries/instant_mix_menu_entry.dart`

## Playback
- Full player screen with artwork, metadata chips and padding controls — `lib/screens/player_screen.dart`
- Queue viewing, reordering and track removal — `lib/components/PlayerScreen/queue_list.dart`
- Shuffle, repeat and playback-order modes — `lib/components/PlayerScreen/player_buttons_playback_order.dart`
- Playback speed/pitch control — `lib/menus/speed_menu.dart`
- Sleep timer — `lib/menus/sleep_timer_menu.dart`
- Audio output route selection — `lib/menus/output_menu.dart`
- Gapless playback, buffering and background audio — `lib/services/audio_service_helper.dart`
- Mini "now playing" bar — `lib/components/now_playing_bar.dart`
- Keep screen on while playing — `lib/services/keep_screen_on_helper.dart`

## Downloads & Offline
- Downloads overview, progress and errors — `lib/screens/downloads_screen.dart`
- Active download monitoring — `lib/screens/active_downloads_screen.dart`
- Download locations (multiple/custom directories) — `lib/screens/downloads_location_screen.dart`
- Download engine with sync and repair — `lib/services/downloads_service.dart`
- Offline mode switch and offline-only browsing — `lib/components/MusicScreen/offline_mode_switch_list_tile.dart`
- Restore the last queue on startup — `lib/screens/queue_restore_screen.dart`

## Playlists & Favorites
- Create/edit playlists and reorder tracks — `lib/screens/playlist_edit_screen.dart`
- Add tracks to playlists — `lib/components/AddToPlaylistScreen/add_to_playlist_button.dart`
- Favorite toggle on items and player — `lib/services/favorite_provider.dart`, `lib/components/favorite_button.dart`
- Create a playlist from the current queue — `lib/components/menuEntries/create_playlist_from_current_queue.dart`

## Lyrics
- Synchronized lyrics display — `lib/screens/lyrics_screen.dart`
- Lyrics display preferences — `lib/screens/lyrics_settings_screen.dart`

## Reporting & Integrations
- Playback history browser and offline-listen sharing — `lib/screens/playback_history_screen.dart`
- Jellyfin Playback Reporting (online and offline) — `lib/screens/playback_reporting_settings_screen.dart`, `lib/services/offline_listen_helper.dart`
- Discord Rich Presence — `lib/services/discord_rpc.dart`
- PlayOn scrobbling — `lib/services/playon_service.dart`
- Android Auto browsing/voice search — `lib/services/android_auto_helper.dart`
- CarPlay support — `lib/services/carplay_helper.dart`
- Desktop tray, media keys, MPRIS and Windows SMTC — `lib/services/tray_service.dart`, `lib/components/Shortcuts/global_shortcut_manager.dart`, `lib/services/audio_service_smtc.dart`, `lib/services/dbus_manager.dart`
- App quick actions/shortcuts — `lib/services/quick_actions_service.dart`

## Audio Quality & Streaming
- Transcoding and bitrate limits — `lib/screens/transcoding_settings_screen.dart`, `lib/components/TranscodingSettingsScreen/bitrate_selector.dart`
- Volume normalization / ReplayGain — `lib/screens/volume_normalization_settings_screen.dart`
- Buffer duration, foreground service and queue-on-startup — `lib/screens/audio_service_settings_screen.dart`
- Multichannel downmix and audio fade behavior — `lib/services/audio_service_helper.dart`

## Appearance & Customization
- Theme, accent color, dynamic color and AMOLED black — `lib/screens/layout_settings_screen.dart`, `lib/services/theme_provider.dart`
- Content view types (grid/list/compact) — `lib/screens/content_view_type_settings_screen.dart`
- Tab visibility and ordering — `lib/screens/tabs_settings_screen.dart`
- Home screen section/quick-action editing — `lib/screens/home_screen_settings_screen.dart`
- Player layout customization — `lib/screens/player_settings_screen.dart`, `lib/screens/customization_settings_screen.dart`
- Album/artist/genre display options — `lib/screens/album_settings_screen.dart`, `lib/screens/artist_settings_screen.dart`, `lib/screens/genre_settings_screen.dart`
- Quick settings tile — `lib/screens/quick_settings_screen.dart`
- App language selection — `lib/screens/language_selection_screen.dart`

## Interaction & Accessibility
- Gestures, swipe actions, fast scroll, auto-expand player — `lib/screens/interaction_settings_screen.dart`
- Accessibility (text scaling, semantic labels, vibration) — `lib/screens/accessibility_settings_screen.dart`

## Network
- Auto-offline, local/public server addresses and active network display — `lib/screens/network_settings_screen.dart`, `lib/services/network_manager.dart`

## Diagnostics & Support
- Log viewing, verbosity, export and share — `lib/screens/logs_screen.dart`
- In-app feedback / issue reporting — `lib/services/feedback_helper.dart`
