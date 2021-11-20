# Purpose

This portion of the guide will highlight the available options within the preferences of the app. It will also show you how to enable plugins to enhance your user experience. The keyboard shortcut for quick access to either preferences or plugins is **⌘ ,**.


***

# Preferences

## General ⚙

The general section contains various settings that allow you to make modifications. Some of these have predetermined options within a dropdown menu, while others have toggle buttons.

1. **Show cursor**: this allows you to hide or display the mouse cursor within your recordings.
2. **Highlight clicks**: this is dependent on the show cursor option to be turned on. It will highlight clicks made during a recording by surrounding the cursor with a circle (as seen below).

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://github.com/genesis-writing/Kap/blob/04b428d4ed7e931792347708624153c0fb7be1e9/wiki_images/1-clickcursor_general_preferences.jpg" alt="Cursor surrounded by circle" width="100"/>

3. **Keyboard shortcuts**: you can set up keyboard shortcuts to help you get to Kap’s toolbar instantly. You can choose from a set of predetermined options or create one from scratch. The example below shows a shortcut created using a custom keyboard button sequence (e.g. **⌘ ⌥ X**).

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://github.com/genesis-writing/Kap/blob/04b428d4ed7e931792347708624153c0fb7be1e9/wiki_images/2-togglekap_general_preferences.png" alt="Three buttons used for a keyboard shortcut" width="300"/>

4.** Loop exports**: you can infinitely loop export files when supported with this plugin.
5. **Audio recording**: this allows you to record audio from an input device. Please note, enabling this may provide a prompt to grant Kap access to the microphone. Once you have completed this, you will then have the ability to select an input device such as your Mac’s microphone or a headset.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://github.com/genesis-writing/Kap/blob/04b428d4ed7e931792347708624153c0fb7be1e9/wiki_images/3-kap_audio_recording_access.png" alt="System requesting access to microphone for Kap app" width="400"/>

6. **Capture frame rate**: you can change the FPS with this option, keep in mind increased FPS impacts performance and file size. Predetermined options are 30 FPS or 60 FPS.
7. **Allow analytics**: sends anonymous usage stats to the developer to help improve Kap.
8. **Start automatically**: toggle to launch Kap upon the system’s startup.
9. **Save to**: this allows you to choose the destination folder for recording exports.
10. **Lossy GIF compression**: enabling this ensures a smaller file size. Keep in mind that this may result in minor quality degradation.

## Plugins ⊞

The plugins section contains extensions that add new functions to Kap. Some are straightforward; others require additional configuration. Each plugin allows you to open its config file or view it on GitHub.

### Discover

This section contains a list of available plugins which a user can enable with a toggle button.

1. **Azure**: this allows you to upload recordings to Azure (Blob) Storage. It requires a storage account name and key.
2. **Camera**: this shows a camera while completing a screen recording. It involves the configuration of a device to display, such as a system webcam.
3. **Cloudinary**: this allows you to share recordings on Cloudinary. It requires a cloud name, API key, and API secret.
4. **Do-not-disturb**: this will silence notifications while recording.
5. **Fanfou**: this allows you to share GIF exports on Fanfou. It requires a consumer key, consumer secret, OAuth token, and OAuth token secret.
6. **Gfycat**: this enables the sharing of GIF exports on gfycat. It requires an API key and API secret.
7. **Gifski**: this allows you to create high-quality GIF exports using Gifski.
8. **Giphy**: this enables the sharing of GIF exports on GIPHY. It requires an API key.
9. **Hide-clock**: this will hide the menu bar clock or Dato app while completing a screen recording.
10. **Hide-desktop-icon**s: this allows you to hide your desktop icons while recording. It requires the configuration of the wallpaper that will display when recording the desktop.
11. **Imgur**: this enables the sharing of GIF exports on Imgur. It requires a client ID.
12. **kDrive**: this allows you to upload a screencast to an Infomaniak drive. It requires a kDrive path.
13. **Key-cast**: this shows keys you press while completing a screen recording in the final export. You can configure the size of the UI, how long it remains on the screen, its position, and key combinations.
14. **Nextcloud**: this allows you to upload a screencast to a Nextcloud Instance. It requires a Nextcloud URL and path.
15. **Now**: this enables the sharing of exports on Now. It requires a Now token.
16. **Playback-speed**: this allows you to speed up or slow down recordings. You can even configure the slow-down percentage.
17. **Progress bar**: this adds a progress bar to screen recordings. You can configure the bar’s height, location, and colour.
18. **Recording-name**: this allows you to create meaningful names for recordings. You can configure a template for each file name.
19. **Recording-time**: this displays the time elapsed while recording. You can hide the hour digits until required.
20. **Reverse**: this allows you to reverse recordings.
21. **S3**: this facilitates sharing on Amazon S3. It requires a region, access key, secret access key, S3 path, and base URL.
22. **Soundflower**: this allows you to record the system audio using Soundflower. A user can configure the system audio, combine input/output devices, and include system sounds such as notifications within recordings.
23. **Streamable**: this allows you to share exports on Streamable.
24. **Transfer**: this will enable you to share exports on Transfer.
25. **Vercel**: this allows you to share exports on Vercel.

### Installed

Whenever a plugin is enabled, it will become listed within this section. You can use the pencil icon to configure each plugin or disable it with the toggle button.

<img src="https://github.com/genesis-writing/Kap/blob/04b428d4ed7e931792347708624153c0fb7be1e9/wiki_images/4-installed_kap_plugins.png" alt="Pencil icon for editing with toggle button for disabling and enabling" width="300"/>

[Back to Top](https://github.com/genesis-writing/Kap/wiki/Preferences-and-Plugins/#purpose)