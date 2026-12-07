# Riyan Ahmad

**Backend engineering · Video infrastructure · Python / Go / AWS**

[Portfolio](https://dexterrxx31.github.io/portfolio/) · [LinkedIn](https://www.linkedin.com/in/riyanahmad/) · [Email](mailto:riyanahmad99@gmail.com)

## `$ whoami`

I build backend services with FastAPI and Django and deploy them on AWS using Lambda, S3, SNS, DynamoDB, and CloudWatch. My work includes API contracts with OpenAPI and AsyncAPI, performance testing, automated tests with pytest, and CI/CD pipelines.

I'm also working on Go services and video streaming infrastructure, with deep learning experiments in PyTorch.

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

**Services and data**

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Go](https://img.shields.io/badge/Go-00ADD8?style=for-the-badge&logo=go&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![Django](https://img.shields.io/badge/Django-092E20?style=for-the-badge&logo=django&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white)

**Infrastructure and media**

![AWS](https://img.shields.io/badge/AWS-232F3E?style=for-the-badge)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)
![FFmpeg](https://img.shields.io/badge/FFmpeg-007808?style=for-the-badge&logo=ffmpeg&logoColor=white)
![HLS](https://img.shields.io/badge/HLS-179299?style=for-the-badge)

<details>
<summary>More tools and experiments</summary>

| Area | Technologies |
|---|---|
| Languages | Java, JavaScript, C++, SQL, Bash |
| Backend | Spring Boot, Node.js, Express, Celery |
| Data | DynamoDB, MongoDB, MySQL |
| Infrastructure | Nginx, Linux |
| Machine learning | PyTorch, scikit-learn, pandas, OpenCV |
| Testing | pytest, Postman |

</details>

More projects include [PyTorch experiments](https://github.com/dexterrxx31/DeepLearning_PyTorch) and [data structures and algorithms in C++](https://github.com/dexterrxx31/DataStructuresAlgorithms).
