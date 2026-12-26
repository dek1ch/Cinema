# Cinema

**Windows 11 x64** · [Windhawk](https://windhawk.net/) · [Русский](README.ru.md)

Control music and video from the taskbar. Pin your music app, switch to a browser video, then close the player to return to your music.

![Cinema showing the player, app volume sliders and Windows audio outputs](media/cinema-en.png)

## Install from source

1. Disable Island Media Controls and any other copy of Cinema. Back up any local edits first.
2. Open the [source file](mods/island-cinema-studio.wh.cpp) and choose **Raw** to copy the entire file. In Windhawk, create a local mod and replace its template with the code.
3. Compile and enable the mod. Keep the **Cinema** layout for the mixer and output picker. Start playback in an app that supports Windows media controls.

## Controls

| Gesture | Action |
| --- | --- |
| Hover over the mini player | Show previous, play or pause, and next |
| Click the title | Open the player |
| Click the app icon | Choose a source or adjust individual app volumes |
| Click a source | Select it until the player closes. Look for the eye icon |
| Right-click a source or click the pin | Pin or unpin it. **Automatic** clears both selections |
| Scroll over the player | Change the selected app's volume |
| Middle-click the mini player | Mute or unmute the app |
| Shift + wheel / Ctrl + wheel on the mini player | Change tracks / seek five seconds |
| Click the speaker | Change the default Windows playback device |
| Ctrl + right-click the mini player | Manage blocked apps |

Browser tabs can share a volume slider. Apps with their own routing may keep their output. Cinema leaves the microphone and communications role alone. If output switching fails, try **Win + Ctrl + V**.

## Privacy and compatibility

Cinema runs inside Explorer. Windows supplies media information and artwork. Windhawk stores pinned and blocked app IDs locally. The player appears in screenshots by default.

- **Local Yandex Music artwork** compares the thumbnail with cached images on your PC. Shuffle, repeat and likes may use accessibility controls in the Russian desktop app. Availability depends on the window and queue.
- **YouTube HD** uses UI Automation to read the active address field in a matching Chrome, Edge or Opera window. Cinema requests a thumbnail from `i.ytimg.com` over HTTPS. The server sees the video ID and your IP address. Cinema sends no cookies or full page URL. Thumbnails stay in memory.

Both artwork options are off by default. The preview uses sample media and devices.

## Credits

Based on [Island Media Controls 1.0.50](https://windhawk.net/mods/island-media-controls) by [usho](https://github.com/usho-lear). Cinema by [dek1ch](https://github.com/dek1ch) with assistance from OpenAI Codex. [MIT license](LICENSE).
