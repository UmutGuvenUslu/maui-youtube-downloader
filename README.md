# 🎬 .NET MAUI YouTube Downloader

Bağlantısı girilen YouTube videosunu ses veya video olarak cihaza kaydeden, .NET MAUI ile yazılmış basit bir uygulama.

![.NET MAUI](https://img.shields.io/badge/.NET%20MAUI-8.0-512BD4?logo=dotnet&logoColor=white)
![C#](https://img.shields.io/badge/C%23-239120)

## Özellikler

- **Ses olarak indir:** en yüksek bit hızlı ses akışını kaydeder
- **Video olarak indir:** görüntü ve sesi birlikte içeren akışlardan en yüksek kalitelisini kaydeder
- Kayıt yeri, işletim sisteminin kaydetme penceresinden seçilir
- YouTube API anahtarı gerekmez

> Ses dosyası `.mp3` uzantısıyla kaydedilir ancak MP3'e dönüştürülmez; içerik YouTube'un sunduğu özgün ses biçimindedir. Kalite seçimi ve ilerleme çubuğu bulunmaz.

## Kullanılan teknolojiler

| Teknoloji | Kullanım |
| :--- | :--- |
| .NET MAUI (.NET 8) | Arayüz ve uygulama; Android, iOS, Mac Catalyst ve Windows hedefleri |
| [YoutubeExplode](https://github.com/Tyrrrz/YoutubeExplode) | Video bilgisi ve akışlar |
| CommunityToolkit.Maui | Dosya kaydetme (`IFileSaver`) |

## Kurulum

.NET 8 SDK ve .NET MAUI iş yükü (Visual Studio 2022'de ".NET Multi-platform App UI development") gerekir.

```bash
git clone https://github.com/UmutGuvenUslu/.NET-Maui-Youtube-Downloader.git
```

`okiyoutubeindirici.sln` dosyasını Visual Studio'da açın, hedef platformu seçin ve çalıştırın.

## Proje yapısı

```text
okiyoutubeindirici/
├── MainPage.xaml        Arayüz
├── MainPage.xaml.cs     İndirme işlemleri
├── MauiProgram.cs       Uygulama ve servis yapılandırması
├── Platforms/           Platforma özel dosyalar
└── Resources/           Simge, yazı tipi ve stiller
```

## Not

Yalnızca indirme hakkına sahip olduğunuz içeriklerde kullanın ve YouTube'un kullanım koşullarını göz önünde bulundurun.
