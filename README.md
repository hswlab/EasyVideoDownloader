# Electron Video Downloader (EasyVideoDownloader)
[![GitHub](https://img.shields.io/github/license/hswlab/EasyVideoDownloader)](https://github.com/hswlab/EasyVideoDownloader/blob/main/LICENSE) 
![GitHub issues](https://img.shields.io/github/issues/hswlab/EasyVideoDownloader)
[![Downloads](https://img.shields.io/github/v/release/hswlab/EasyVideoDownloader)](https://github.com/hswlab/EasyVideoDownloader/releases/latest) 

EasyVideoDownloader is a graphical user interface for the media downloader yt-dlp. 
A complete list of which websites are supported by yt-dlp can be viewed at [this link](https://raw.githubusercontent.com/yt-dlp/yt-dlp/master/supportedsites.md).
The user interface is based on .NET10. For the download and conversion of video and 
audio, the ffmpeg and yt-dlp library is required. The external libraries can be downloaded and set up 
automatically in the settings view. 

The app is actually intended solely to demonstrate what a portable desktop application, programmed entirely in .NET 10, might look like. 
It does not require Electron, as it includes its own embedded browser. 
It has its own folder selection dialogue and, like a genuine desktop application, is capable of using external local tools such as ffmpeg or yt-dlp.

# A licence key is required
As I want to be on the safe side for legal reasons, I have secured the EVD download function with a licence key. I do not intend to publish the `licence key`.


[![GitHub release (with filter)](https://img.shields.io/github/downloads/hswlab/EasyVideoDownloader/total?style=for-the-badge&label=download%20EasyVideoDownloader
)](https://github.com/hswlab/EasyVideoDownloader/releases/latest)

*Main features:*
- [X] Multiple download with drag and drop of URLs. (license key needed!)
- [x] remember working list after open/close the application. 
- [X] Support for mp3 audioconversion
- [X] Provides an audiofile cutter to cut large audiofiles to smaller parts.


![preview](https://github.com/hswlab/EasyVideoDownloader/blob/main/Screenshot.png)

![preview](https://github.com/hswlab/EasyVideoDownloader/blob/main/Screenshot2.png)

![preview](https://github.com/hswlab/EasyVideoDownloader/blob/main/Screenshot3.png)

# Nuget packages and associated licenses used in EasyVideoDownloader
- SQLITE <a href="https://www.nuget.org/packages/microsoft.entityframeworkcore.sqlite">`link`</a>


# External libraries
The following libraries must be downloaded additionally for the download and video/audio processing to work. These libraries can be downloaded automatically by pressing a button in the settings view.
- FFmpeg 6.0 <a href="https://ffmpeg.org/legal.html">`license`</a>
- yt-dlp <a href="https://github.com/yt-dlp/yt-dlp/blob/master/LICENSE">`license`</a>
