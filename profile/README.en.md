# SubRewind

[中文](README.md)

SubRewind is a self-hosted English-learning system. Features shipped so far:

1. Grammar analysis: type in an English sentence and get its constituents and dependency relations; with an attached Kokoro TTS service, it can also read the sentence aloud in both British and American accents.
2. Subtitle search: index the subtitles of movies and TV shows you have already downloaded, search video clips by subtitle text, and loop-play the hits.
3. Online videos: a browser extension brings subtitles from Bilibili and YouTube videos into subtitle search, so the search feature can also find spoken English inside online videos.

## Origin

I have been bad at English since childhood. Although I never wanted to give up, I could never find a method that worked. Now, in middle age, I plan one more all-out attempt — to seek out and experience methods that can truly help me master English.

This software is part of that plan: on the one hand it makes studying less dull, and on the other I hope it genuinely helps me learn English.

## Quick start

1. Create a folder, e.g. subrewind/ .
2. Download the [Docker Compose](https://github.com/subrewind/subrewind/blob/main/docker-compose.yml) file and put it into the subrewind folder.
3. If you have video and subtitle files available, add one mapping line to the services.subrewind.volumes array in the compose file: change line 24 of the file from
```
      # - /volume1/video:/media/series:ro
```
to
```
      - [path where your video and subtitle files are stored]:/media/series:ro
```
4. Then enter this folder in a terminal and run
```shell
docker compose up -d
```
5. Open http://localhost:7101 in a browser. You can replace localhost with the IP of the machine you ran the command on, so it is reachable from your LAN.

## Architecture overview

```mermaid
flowchart TD
    subgraph browser ["Browser"]
        ext["subrewind-browser extension<br/>Bilibili / YouTube watch pages"]
        web["subrewind-web frontend"]
    end

    subgraph server ["subrewind server (Go)"]
        api["HTTP API"]
        data[("SQLite data directory<br/>db / secrets / tts-cache<br/>logs / streams")]
    end

    lang["Language service<br/>Python 3.11 + spaCy"]
    tts["TTS service<br/>OpenAI-compatible, e.g. Kokoro"]

    web -->|"same-origin HTTP"| api
    ext -->|"subtitle upload / search"| api
    api -->|"grammar parsing"| lang
    api -->|"proxy /v1/audio/speech"| tts
    api --> data
```

## License

This project is released under the [GNU AGPL-3.0](https://www.gnu.org/licenses/agpl-3.0.html) license (AGPL-3.0-only).
