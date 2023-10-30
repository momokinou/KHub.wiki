# KHub | Translated using DeepL for now.

## Table of Contents

**[Non-Functional Needs](#Non-Functional-Needs)**<br>
**[Context](#Context)**<br>
**[Use cases](#Use-cases)**<br>
**[Constraints](#Constraints)**<br><br>
**[Architecture](#Architecture)**<br>
**[Core Module](#Core-Module)**<br>
**[Extraction Module](#Extraction-Module)**<br>
**[Insertion module](#Insertion-Module)**<br>
**[Video player module](#Video-Player-Module)**<br>
**[Playback Module](#Playback-Module)**<br>
**[Edit Module](#Edit-Module)**<br>
**[Torrent Module](#Torrent-Module)**<br>
**[Library Module](#Library-Module)**<br><br>
**[Authors](#Authors)**<br>

## Non-functional needs

    - Performance:
    - Security:
    - Target platforms: PC, mobile if possible.
    - Hosting: client/torrent side.
    - Technologies: Tauri. Rust/Framework JS à définir.
    - IHM: 16/9 then adapt. 1080p.
    - Testing: Automatic testing for each function.
    - Code:
        - No/few front-end load: Provide a class/object containing data for the view.
        - Obligation to load the front end of the "Streaming" module to create a real player.

## Context

    - Speed: As fast as possible. Avoid unnecessary updates, as data volume is very large.
    - Data volume: Few KB => several TB.
    - Network dependency: Depends on data location. Strong dependency if torrents are used.
    - Language: Initially French (long live France), then language with translations for videos/books.
    - Public: General public => Slightly customizable application, but closed for ease of use.

## Use cases

    - Recovery via torrent
    - PC file analysis: Check file sizes for potential duplicates.
    - videos:
        - Viewing
        - Multiple audio languages AND subtitles
        - Editing for easy translation/fantrad
        - Audio extraction
        - Subtitle extraction
    - Books:
        - Viewing
        - Multiple languages
        - Editing for easy translation/fantrad

## Constraints

    - Strong dependency on FFMPEG when extracting subtitles and audio tracks.
    - Back/Front separation? I don't see any possibility.
    - Back divided into modules with their own source.

___

## Architecture

### Core Module

    - Definition of data models/types.
    - Internal database for easy retrieval of work-related information?
        - Dependent on other modules.

### Extraction Module

    - Extraction of subtitle and audio tracks.
    - Extraction of all data.
    - Add the option of doing this automatically when downloading a torrent?

### Insertion module

    - Insert subtitle and audio tracks to an .mkv file.
    - Set errors/warnings if the duration of the imported track is longer/shorter than the video.

### Video player module

    - .mkv file player.
        - Choose your subtitle track / Import one.
        - Choose your audio track / Import one.
    - mp4 file player.
    - Change playback speed.
    - Change resolution.
    - Change volume.
    - Play/Pause
    - Remember where an episode was paused.

### Playback Module

    - Search the list of the most commonly used file extensions for manga/webtoons, etc...
    - Play these files.
    - Remember where the player stopped.
    - Automatic playback.
        - Adjustable scrolling speed.
        - Intelligent scrolling speed according to the number of words on the page.
    - Choose your reading language.
    - Choose a language to work on/learn.

### Edit Module

    - Module dependent on the extraction and insertion modules.
    - Edit subtitle files.
    - Aims to automate text retrieval on webtoons and replace it with white/background color easily.

### Torrent Module

    - Download torrents.
    - Seed torrents.

### Library Module

    - NEED FOR REFLECTION
    - View all works on PC/selected folders.
    - Automatically retrieve information about works.
    - Automatically classify works according to file type in folders.
        - Possibility of having mangas/webtoons/etc... and anime under the same work.


## Authors

- momokinou](https://github.com/momokinou)