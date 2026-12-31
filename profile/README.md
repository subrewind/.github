# SubRewind

[English](README.en.md)

SubRewind 是一个自托管的英语学习系统，当前已落地的功能有：

1. 语法分析，输入英语句子，分析出句子成分及依存关系，通过外接 Kokoro tts 还可以进行英美两种口音的朗读。
2. 字幕检索，利用您已经下载过的各种影视剧视频及其字幕，对字幕进行索引，支持根据字幕检索视频片段，并循环播放。
3. 在线视频，通过浏览器插件可以把 B站或 Youtube 上的视频字幕纳入到字幕检索，便可以通过字幕检索功能查找到你需要的在线视频中的英语原声。

## 缘起

我从小英语就很差，尽管我不想放弃，但无奈有心无力，始终无法找到有效的学习方法。如今人到中年，我打算再做一次垂死挣扎，去寻找，去体验真正能帮自己用好英语的方法。

这个软件就是我英语学习计划的一部分，一方面用它来消解学习的枯燥，另一方面也希望它真的能够帮助我学好英语

## 快速上手

1. 创建一个文件夹，例如 subrewind/ 。
2. 下载 [Docker Compose](https://github.com/subrewind/subrewind/blob/main/docker-compose.yml) 文件存放到 subrewind 文件夹中。
3. 如有视频和字幕文件可用，需在 compose 文件中的 services.subrewind.volumes 数组中添加一行映射，你可以把文件中24行的
```
      # - /volume1/video:/media/series:ro
```
改为
```
      - [存放你视频和字幕文件的路径]:/media/series:ro
```
4. 然后在命令行中进入此文件夹并执行
```shell
docker compose up -d
```
5. 在浏览器中打开 http://localhost:7101， localhost可改为你执行上述命令的电脑的ip，便可在局域网中访问。

## 架构总览

```mermaid
flowchart TD
    subgraph browser ["浏览器"]
        ext["subrewind-browser 扩展<br/>B站 / YouTube 播放页"]
        web["subrewind-web 网页端"]
    end

    subgraph server ["subrewind 服务端（Go）"]
        api["HTTP API"]
        data[("SQLite 数据目录<br/>db / secrets / tts-cache<br/>logs / streams")]
    end

    lang["语言服务<br/>Python 3.11 + spaCy"]
    tts["TTS 服务<br/>OpenAI 兼容，如 Kokoro"]

    web -->|"同源 HTTP"| api
    ext -->|"字幕上传 / 检索"| api
    api -->|"语法分析"| lang
    api -->|"代理转发 /v1/audio/speech"| tts
    api --> data
```

## 许可证

本项目以 [GNU AGPL-3.0](https://www.gnu.org/licenses/agpl-3.0.html) 协议发布（AGPL-3.0-only）。
