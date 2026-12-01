# Pocus 웹

> 한 조각씩, 함께 한 장 — 집중한 만큼 선명해지는 함께 공부하는 사진 퍼즐 웹앱

Pocus는 여럿이 함께 공부하는 집중 세션입니다. 방장이 사진 한 장을 올리면 참가자마다 조각 2개를 맡고, 카메라에 얼굴이 보이는 동안만 공부 시간이 쌓여 조각이 선명해집니다. 시간이 끝나면 각자 조각을 맞춰 사진을 완성합니다.

11th NE(O)RDINARY HACKATHON 5팀(무박 2일 · 7인)의 웹 저장소입니다. 모바일 화면을 웹으로 만들어 배포하고, 같은 주소를 WebView로 감싼 APK를 제출했습니다.

| 구분 | 주소 |
|---|---|
| 운영 | https://cmc-11th.bemelon.me |
| dev | https://cmc-11th-dev.bemelon.me |
| API 명세 | https://cmc-11th.bemelon.me/docs |
| 백엔드 | [Back_End](https://github.com/Nerdinary-Hackerton20261121-5Team/Back_End) |

| 설계 과제 | 한 일 | 결과 |
|---|---|---|
| [카메라 영상 전송 없이 기기 안에서 집중을 판정한다](#1-카메라-영상-전송-없이-기기-안에서-집중을-판정한다) | 브라우저 MediaPipe로 얼굴 · 자세 추적 후 상태만 heartbeat 전송 · 서버와 같은 `blurRatio` 공식 공유 | 영상 미전송 프라이버시 확보 · 어느 기기에서나 동일한 조각 선명도 유지 |
| [웹 배포 즉시 APK에 반영하고 백그라운드 중단에 대비한다](#2-웹-배포-즉시-apk에-반영하고-백그라운드-중단에-대비한다) | WebView가 운영 URL 직접 로드 · GitHub Actions → Argo CD 자동 배포 · 서버 heartbeat 시간 집계 | APK 재빌드 없이 배포 즉시 반영 · 제출 직전 끊긴 배포 복구 후 전체 흐름 확인 |

## 1. 카메라 영상 전송 없이 기기 안에서 집중을 판정한다

<picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/architecture/story-attention-heartbeat-dark.svg"><img src="docs/assets/architecture/story-attention-heartbeat-light.svg" alt="기기 내 MediaPipe 집중 판정과 상태 heartbeat 동기화 구조" width="880"/></picture>

**문제**

- 공부 세션 중 참가자 카메라 영상을 서버로 스트리밍하면 프라이버시 부담과 네트워크 비용이 커집니다.
- 클라이언트마다 조각의 흐림(blur) 계산 기준이 다르면 같은 방 참가자들이 서로 다른 선명도를 보게 됩니다.

**해결**

- `src/features/attention`에서 MediaPipe로 브라우저 안에서만 얼굴과 자세를 추적해 집중 · 자리비움 · 일시정지를 기기에서 판정합니다.
- 영상 대신 상태만 `POST /api/sessions/{id}/heartbeat`로 전송(상태 변경 시 즉시, 평소 3초 주기)하고, 로그인 없이 `X-Participant-Token` 헤더로 참가자를 식별합니다.
- 조각 흐림 계산은 서버와 동일한 `limits.ts`의 `blurRatio` 공식을 사용합니다.

**결과**

- 카메라 영상은 단 한 프레임도 외부로 보내지 않으면서, 모든 참가자 화면에서 동일한 퍼즐 선명도와 실시간 진행 상태를 유지합니다.

## 2. 웹 배포 즉시 APK에 반영하고 백그라운드 중단에 대비한다

<picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/architecture/story-webview-deploy-dark.svg"><img src="docs/assets/architecture/story-webview-deploy-light.svg" alt="웹 단일 코드베이스의 GitHub Actions · Argo CD 배포와 WebView APK 연동 구조" width="880"/></picture>

**문제**

- 해커톤 제출 마감까지 모바일 APK와 웹을 따로 관리하면 마지막 수정 반영과 배포가 늦어집니다.
- 모바일 WebView는 앱이 백그라운드로 내려가거나 화면이 꺼지면 웹 타이머 코드가 멈춰 공부 시간 집계가 틀어질 수 있습니다.

**해결**

- APK는 운영 주소(`https://cmc-11th.bemelon.me`)를 WebView로 열어, 웹이 `main`에 합쳐져 Argo CD로 반영되면 APK 재빌드 없이 바로 반영되도록 구성했습니다.
- 공부 시간 집계 기준을 클라이언트가 아닌 서버 heartbeat에 두고, 세션 중에는 화면 꺼짐을 방지했습니다.

**결과**

- 방 생성부터 초대 · 집중 · 퍼즐 조립 · 완성까지 전체 세션 API를 연결했고, 제출 직전 끊긴 배포를 복구해 운영 서버에서 전체 흐름을 확인했습니다.

## 사용 흐름

1. 방장이 사진을 올리고 인원(4~6명)과 목표 시간을 정해 방을 만듭니다.
2. 초대 링크나 참여 코드로 친구들이 들어와 이름을 정합니다(무로그인 · 토큰 식별).
3. 각자 카메라를 켜고 공부합니다. 얼굴이 보이는 동안만 시간이 쌓이고 내 조각이 선명해집니다.
4. 시간이 끝나면 자기 조각을 끌어다 제자리에 끼웁니다. 모두 끼우면 사진이 공개됩니다.

## 기술 스택

React 19 · TypeScript · Vite · Tailwind CSS 4 · TanStack Query · React Router · Zustand · MediaPipe

## 시작하기

Node 22 이상이 필요합니다. 로컬에서는 백엔드 서버(`:3000`)를 함께 띄우고 `.env.development`의 `VITE_API_BASE_URL`로 연결합니다.

```bash
npm install
npm run dev        # http://localhost:5173
npm run build      # 타입 검사 포함 빌드
npm run lint
npm run format
```

## 서버 연동

세션 API 호출은 `src/features/session/api.ts`에 모여 있으며, `src/lib/api.ts`가 `{ success, code, message, data }` 응답에서 `data`만 꺼내고 실패를 `ApiError`로 변환합니다.

| 화면 | API |
|---|---|
| 방 만들기 (사진 · 인원 · 시간) | `POST /api/sessions`<br>`POST /api/images`<br>`PATCH /api/sessions/{id}/image` |
| 참여 (코드 입력 · 초대 링크) | `POST /api/sessions/join`<br>`PATCH /api/sessions/{id}/participants/me`<br>`DELETE /api/sessions/{id}/participants/me` |
| 초대 · 대기실 | `GET /api/sessions/{id}`<br>`POST /api/sessions/{id}/start` |
| 공부 중 | `POST /api/sessions/{id}/heartbeat`<br>`GET /api/sessions/{id}/board`<br>`POST /api/sessions/{id}/end` |
| 퍼즐 맞추기 · 완성 | `GET /api/sessions/{id}/assembly`<br>`PATCH /api/sessions/{id}/assembly/pieces/{pieceId}`<br>`GET /api/sessions/{id}/pieces/{position}/image`<br>`GET /api/sessions/{id}/result`<br>`DELETE /api/sessions/{id}` |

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
