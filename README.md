# ArcaneCasters Infrastructure

![Docker](https://img.shields.io/badge/Docker-1D63ED?style=flat-square&logo=docker&logoColor=white) ![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white) ![Bash](https://img.shields.io/badge/Bash-4EAA25?style=flat-square&logo=gnubash&logoColor=white)

**ArcaneCasters**의 게임 서버 블루·그린 배포와 컨테이너 운영 설정

[전체 프로젝트](https://github.com/Apptive-Game-Team/ArcaneCasters) · [게임 플레이](https://theevilent.itch.io/arcane-casters) · [아키텍처](#시스템-아키텍처) · [경기 단위 전환](#경기-단위-전환) · [운영 안내](#운영-안내)

## 시스템 아키텍처

![GitHub Actions에서 GHCR로 게시한 이미지와 Docker 컨테이너 배포 구조](docs/architecture/infra-deploy.svg)

- **이미지 게시** — 각 서비스의 GitHub Actions에서 빌드 후 GHCR에 게시
- **[배포 감시](loop.sh)** — 실행 중인 게임 서버와 새 이미지의 ID 비교
- **[슬롯 전환](swap.sh)** — 대기 슬롯에서 새 버전 시작 후 기존 서버의 신규 경기 배정 중단

## 경기 단위 전환

![새 경기는 새 서버에 배정하고 기존 경기는 종료까지 이전 서버에서 유지](docs/architecture/infra-draining.svg)

1. 새 슬롯의 상태와 로비 등록 확인
2. 새 경기는 `ACTIVE` 슬롯에 배정하고 기존 경기는 `DRAINING` 슬롯에서 유지
3. 마지막 경기 종료 후 기존 서버 종료

## 운영 안내

- **초기 설정** — [슬롯 생성](docs/operations.md#creating-the-slots) · [실행 환경](docs/operations.md#setup) · [보안](docs/operations.md#security)
- **배포 관리** — [수동 전환](docs/operations.md#manual-swap) · [배포 도구 업데이트](docs/operations.md#updating-the-deployer-itself)
- **모델 봇** — [모델 서비스 배치](learned-bot/README.md) · [전체 운영 문서](docs/operations.md)

---

**ArcaneCasters** · [Overview](https://github.com/Apptive-Game-Team/ArcaneCasters) · [Client](https://github.com/Apptive-Game-Team/ArcaneCastersClient) · [Game](https://github.com/Apptive-Game-Team/ArcaneCastersGameRust) · [Lobby](https://github.com/Apptive-Game-Team/ArcaneCastersLobby) · [Account](https://github.com/Apptive-Game-Team/AccountServer) · [Admin](https://github.com/Apptive-Game-Team/ArcaneCastersAdmin) · [Website](https://github.com/Apptive-Game-Team/theevilent) · [Database](https://github.com/Apptive-Game-Team/ArcaneCastersDatabase) · **Infra**
