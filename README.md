# Riyan Ahmad

I build backend services and video infrastructure, from Python APIs on AWS to Go services for live TV playout. My recent projects cover scheduled live channels and on-demand video streaming.

[Portfolio](https://dexterrxx31.github.io/portfolio/) · [LinkedIn](https://www.linkedin.com/in/riyanahmad/) · [Email](mailto:riyanahmad99@gmail.com)

## `$ ls ~/featured`

### [Showrunner](https://github.com/dexterrxx31/showrunner)

Showrunner turns a media library into a continuous live TV channel. FFmpeg cuts video into segments at ingest, Python exports the schedule as a channel snapshot, and a stateless Go origin uses that snapshot and the wall clock to generate live HLS playlists.

A simulated 24-hour playout test checks sequence progression, timestamp continuity, and the live edge.

[Case study](https://dexterrxx31.github.io/portfolio/showrunner/) · [Architecture](https://github.com/dexterrxx31/showrunner/blob/main/docs/architecture.md) · [Playout test](https://github.com/dexterrxx31/showrunner/blob/main/tests/test_soak.py)

![Showrunner demo playing a live channel built from synthetic test patterns](https://raw.githubusercontent.com/dexterrxx31/showrunner/main/docs/demo.gif)

### [StreamVault](https://github.com/dexterrxx31/streamvault)

StreamVault is an on-demand video library built with Spring Boot and Angular. FFmpeg extracts metadata and generates thumbnails after upload. Short-lived signed URLs authorize playback, and HTTP byte-range requests let viewers seek without downloading the whole file.

[Setup instructions](https://github.com/dexterrxx31/streamvault#-getting-started)

![StreamVault video player with playback controls](https://raw.githubusercontent.com/dexterrxx31/streamvault/main/screenshots/player.png)

## `$ ls ~/stack`

Python, Go, Java, FastAPI, Django, Spring Boot, AWS, PostgreSQL, Docker, FFmpeg, HLS.

More projects include [PyTorch experiments](https://github.com/dexterrxx31/DeepLearning_PyTorch) and [data structures and algorithms in C++](https://github.com/dexterrxx31/DataStructuresAlgorithms).
