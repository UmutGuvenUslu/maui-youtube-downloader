# MAUI YouTube Downloader

A simple .NET MAUI app that takes a YouTube link and saves the video to the device as audio or video.

## Features

- **Download as audio:** saves the audio stream with the highest bitrate
- **Download as video:** saves the best quality stream that contains both picture and sound
- Lets you choose where to save the file with the system's save dialog
- Does not need a YouTube API key

> The audio file is saved with an `.mp3` extension but is not converted to MP3; it keeps the original audio format provided by YouTube. There is no quality selection or progress bar.

## Tech stack

| Technology | Used for |
| :--- | :--- |
| .NET MAUI (.NET 8) | Interface and app, targeting Android, iOS, Mac Catalyst and Windows |
| [YoutubeExplode](https://github.com/Tyrrrz/YoutubeExplode) | Video information and streams |
| CommunityToolkit.Maui | Saving files (`IFileSaver`) |

## Getting started

You need the .NET 8 SDK and the .NET MAUI workload (".NET Multi-platform App UI development" in Visual Studio 2022).

```bash
git clone https://github.com/UmutGuvenUslu/maui-youtube-downloader.git
```

Open `okiyoutubeindirici.sln` in Visual Studio, choose a target platform and run it.

## Project structure

```text
okiyoutubeindirici/
├── MainPage.xaml        Interface
├── MainPage.xaml.cs     Download logic
├── MauiProgram.cs       App and service configuration
├── Platforms/           Platform-specific files
└── Resources/           Icon, fonts and styles
```

## Note

Only use it for content you have the right to download, and keep YouTube's terms of service in mind.

## License

The source code is available under the [MIT License](LICENSE).
