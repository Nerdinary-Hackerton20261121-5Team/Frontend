# Pocus 웹

> 한 조각씩, 함께 한 장. 집중한 만큼 선명해지는 함께 공부하는 사진 퍼즐 웹앱

11th NE(O)RDINARY HACKATHON 5팀(무박 2일 · 7인 · 2026.11)의 웹 저장소입니다. 모바일 화면을 웹으로 만들어 배포하고, 같은 주소를 WebView로 감싼 APK를 제출했습니다.

| 구분 | 주소 · 내용 |
|---|---|
| 운영 · 개발 서버 | https://cmc-11th.bemelon.me · https://cmc-11th-dev.bemelon.me |
| API 명세 · 백엔드 | https://cmc-11th.bemelon.me/docs · [Back_End](https://github.com/Nerdinary-Hackerton20261121-5Team/Back_End) |
| 담당 역할 | 웹 프론트엔드 · 기기 내 카메라 집중 판정 · 세션 API 연동 · 배포 복구 |
| 핵심 기술 | React 19 · TypeScript · Vite · Tailwind CSS 4 · TanStack Query · Zustand · MediaPipe |

## 서비스 소개와 사용자 여정

방장이 사진 한 장을 올려 방을 만들면 참가자마다 조각 2개를 맡습니다. 카메라에 얼굴이 보이는 동안만 공부 시간이 쌓여 내 조각이 선명해지고, 시간이 끝나면 각자 조각을 끌어다 맞춰 사진을 완성합니다.

| 단계 | 사용자 경험 | 호출 API (`src/features/session/api.ts`) |
|---|---|---|
| **1. 방 만들기** | 사진 업로드 · 인원(4~6명) · 목표 시간 설정 | `POST /api/sessions` · `POST /api/images` · `PATCH /api/sessions/{id}/image` |
| **2. 초대 · 입장** | 로그인 없이 참여 코드 · 초대 링크 입장 (`X-Participant-Token`) | `POST /api/sessions/join` · `PATCH /api/sessions/{id}/participants/me` |
| **3. 집중 세션** | 기기 내 얼굴 · 자세 추적, 집중 시간 누적에 따라 조각 선명화 | `POST /api/sessions/{id}/heartbeat` · `GET /api/sessions/{id}/board` |
| **4. 퍼즐 완성** | 각자 조각을 끌어다 제자리에 끼우고 결과 공유 | `GET /assembly` · `PATCH /assembly/pieces/{pieceId}` · `GET /result` |

## 시스템 구조

브라우저 안에서만 MediaPipe로 얼굴과 자세를 판정해 영상 프레임은 단 한 장도 외부로 보내지 않습니다. 상태만 Heartbeat로 전송하고, APK는 운영 URL을 WebView로 열어 웹 배포 즉시 반영됩니다.

```mermaid
flowchart LR
  Device["모바일 WebView APK / 웹<br/>온디바이스 MediaPipe 얼굴·자세 판정<br/>(영상 프레임 미전송)"] -->|"상태 Heartbeat · 3초/변경 즉시"| Server["Pocus 백엔드<br/>세션 · 시간 집계 · 보드 동기화"]
  Server --> Board["실시간 보드 · 퍼즐 조립<br/>공유 blurRatio 공식 (limits.ts)"]
  GitHub["GitHub Actions -> Argo CD"] -.->|웹 배포 즉시 반영| Device
```

## 도메인 흐름과 프라이버시 경계

```mermaid
flowchart LR
  S1["1. 방 만들기<br/>사진 · 인원(4~6명) · 목표 시간"] --> S2["2. 코드 입장<br/>X-Participant-Token (무로그인)"]
  S2 --> S3["3. 온디바이스 집중<br/>로컬 판정 -> Heartbeat -> 조각 선명화"]
  S3 --> S4["4. 퍼즐 완성 · 공유<br/>조각 맞추기 -> 결과 카드"]
```

## 주요 설계 결정과 트레이드오프

### 1. 영상 스트리밍 대신 온디바이스 MediaPipe 판정 + 상태 Heartbeat

- **배경**: 공부 세션 영상을 서버로 스트리밍하면 프라이버시 부담과 네트워크 비용이 커지고, 클라이언트마다 흐림(blur) 공식이 다르면 같은 방 참가자들이 서로 다른 선명도를 보게 됩니다.
- **설계**: `src/features/attention`에서 브라우저 로컬로만 집중 · 자리비움 · 일시정지를 판정하고 상태만 `heartbeat`(변경 시 즉시 · 평소 3초 주기)로 보냅니다. 조각 흐림 계산은 서버와 같은 `limits.ts`의 `blurRatio` 공식을 공유합니다.

### 2. WebView APK 단일 코드베이스 & 서버 기준 시간 집계

- **배경**: 무박 2일 해커톤에서 네이티브 앱과 웹을 따로 관리하면 마감 직전 수정 반영이 늦고, 모바일 WebView는 백그라운드 전환 시 브라우저 타이머가 멈춰 공부 시간이 틀어질 수 있습니다.
- **설계**: APK는 운영 URL을 직접 열어 GitHub Actions → Argo CD 배포 즉시 반영되게 구성하고, 공부 시간 집계 기준은 서버 Heartbeat에 두며 세션 중 `useWakeLock`으로 화면 꺼짐을 막았습니다. 제출 직전 끊긴 배포를 복구해 운영 서버에서 전체 흐름을 확인했습니다.

## 코드 읽기 지도 (Start Here)

| 관심 주제 | 핵심 파일 | 확인할 내용 |
|---|---|---|
| 온디바이스 집중 판정 | [`src/features/attention/attention.ts`](src/features/attention/attention.ts) · [`useAttention.ts`](src/features/attention/useAttention.ts) | MediaPipe 얼굴 · 자세 추적 및 집중/자리비움 상태 판정 |
| 세션 API · 상태 동기화 | [`src/features/session/api.ts`](src/features/session/api.ts) · [`useSessionSync.ts`](src/features/session/useSessionSync.ts) | 무로그인 토큰 인증, 3초 Heartbeat, 보드 동기화 |
| 퍼즐 로직 · 흐림 공식 | [`src/features/session/puzzle.ts`](src/features/session/puzzle.ts) · [`limits.ts`](src/features/session/limits.ts) | 9조각 배치 및 서버 동일 `blurRatio` 선명도 계산 |
| 화면 꺼짐 방지 · 조립 UI | [`src/features/session/useWakeLock.ts`](src/features/session/useWakeLock.ts) · [`AssemblyView.tsx`](src/features/session/components/AssemblyView.tsx) | 모바일 WebView 화면 유지 및 드래그 퍼즐 조립 |

## 시작하기

Node 22 이상이 필요합니다. 로컬에서는 백엔드 서버(`:3000`)를 함께 띄우고 `.env.development`의 `VITE_API_BASE_URL`로 연결합니다.

```bash
npm install
npm run dev        # http://localhost:5173
npm run build      # 타입 검사 포함 빌드
npm run lint
npm run format
```

## 구조

```text
src
├── App.tsx                 라우트 목록
├── styles                  디자인 토큰 (colors.css, typography.css)
├── lib                     api.ts (서버 호출 · ApiError), cn.ts
├── shared                  공통 컴포넌트 (Button, Header, BottomSheet ...)
├── components              불러오는 중, 오류 화면
└── features
    ├── attention           카메라 영상으로 자리에 있는지 기기 내 판정
    └── session             api.ts · store.ts · pages · components
```

새 화면을 만드는 방식과 코드 규칙은 [AGENTS.md](AGENTS.md)에 있습니다.

## 협업 규칙

- 브랜치는 `feat/작업명`, `fix/작업명`으로 `dev`에서 따고, base를 `dev`로 해서 PR을 엽니다.
- PR을 올리기 전에 `npm run lint`와 `npm run build`를 통과시킵니다(PR CI 자동 실행).
- 커밋은 기능 단위로 나누고 `종류: 내용`(`feat` · `fix` · `style` · `refactor` · `chore` · `docs` · `ci`) 형식으로 씁니다.

## 배포 및 앱 (APK)

- `dev` 병합 시 dev 서버, `main` 병합 시 운영 서버에 GitHub Actions(`.github/workflows/deploy.yml`) → Argo CD로 1~3분 내 자동 배포됩니다.
- 빌드된 정적 파일은 nginx가 80 포트로 서빙하며(`deploy/nginx.conf`), 버전은 `/api/health`의 `commit`(백엔드)과 페이지 번들 파일명으로 확인합니다.
- APK는 앱 이름 · 아이콘 · 스플래시 · 접속 주소를 바꿀 때만 다시 빌드합니다. 인프라 구성도는 [Back_End README](https://github.com/Nerdinary-Hackerton20261121-5Team/Back_End#인프라-구성도)에 있습니다.
