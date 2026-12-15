# GeminiFit 인수인계 문서 (HANDOVER)

> 이 문서는 **GeminiFit** 저장소를 처음 접하는 AI 개발자/작업자가 코드와 설정을 빠르게 파악하고 즉시 이어서 개발할 수 있도록 실제 코드베이스를 기준으로 작성한 인수인계 문서입니다.  
> 기준 커밋: `52b79db` (로컬 워킹 트리에는 `v4.8.04` 작업분 미커밋 상태 포함)

---

## 1. 프로젝트 개요

### 어떤 앱인가?
**GeminiFit**은 1인 개인용 **피트니스·다이어트 코칭**과 비주얼 노벨(VN) 스타일 **일본어 학습 모듈 「言の葉茶屋(코토노하 다실)」**이 하나의 화면에 통합된 정적 **PWA(Progressive Web App)**입니다.

- **공식 라이브 주소 (GitHub Pages)**: https://minusindot.github.io/GeminiFit/
- **GitHub 저장소**: `https://github.com/Minusindot/GeminiFit.git` (`main` 브랜치)
- **배포 방식**: `main` 브랜치에 커밋·푸시하면 GitHub Pages에 자동 반영

### 대상 사용자
- 모바일(PWA 홈 화면 추가)과 PC 브라우저를 오가며 매일 **운동·식단·체성분(인바디)·수면·재활**을 기록하고, 동시에 **JLPT N5~N3 수준의 일상/여행/피트니스 일본어 및 교토·오사카 간사이 방언**을 학습하는 1인 개인 사용자(앱 내 호칭: `프로듀서님`).

### 등장 캐릭터 (3인 트레이너 & 일본어 선생님)
1. **텐타냥 (Tentanyan, 내부 키 `gemini` 유지)**: 교토벤(코바야카와 사에풍)을 구사하는 메인 사범 겸 일본어 다실 선생님. (`v4.8.04`에서 기존 흑발 네코미미 캐릭터를 독립 캐릭터 '텐타냥'으로 분리 중)
2. **코토네 (Kotone, 키 `kotone`)**: 학원마스풍 조교, 식단·동기부여·대화 파트너.
3. **미오 (Mio, 키 `mio`)**: 데레스테풍 에너제틱 러닝돌, 유산소·러닝 파트너.

### 핵심 기능 목록
1. **🍵 일본어 다실 (`viewKotonoha` — `kotonoha_engine.js` / `kotonoha_data.js`)**
   - **VN 스토리 학습**: 배경(BG) + 장소별 의상/14표정 스탠딩(SCG) + 루비(후리가나)·한글 발음 토글(`Aa`) + 교토/오사카벤 문법 노트 + 사전 녹음 MP3(0ms 재생) 및 IndexedDB 영구 캐시.
   - **채팅 퀴즈 모드**: 대화형 4지선다 퀴즈(정답 노출 방지 마스킹, 선택지 셔플, 힌트·발음 개별 토글, 캐릭터 리액션).
   - **듀오링고식 실전 훈련 (`duolingo_drill`)**: 4종 유형(`match_pairs`, `listening`, `word_bank`, `choice`), 콤보 및 정확도 집계.
   - **적응형 학습 리포트 & AI 커스텀 레슨**: 학습 텔레메트리(`state.kotonoha.learningProfile`) 기반 취약점 분석 및 Gemini API를 이용한 맞춤형 일본어 에피소드 즉석 생성(`generateAiKotonohaLesson`).
   - **다실 게이미피케이션**: 코인·코토다마·연속 출석 스트릭·다실 랭크, 만화 뷰어.
2. **📊 루틴·식단 (`viewHealth` — `index.html`, `ocr_pipeline.js`, `weekly_reports.js`)**
   - **인바디/러닝/수면 OCR & CSV**: Gemini Vision 우선 + Tesseract.js 로컬 폴백 이중 판독, 인바디 CSV 원본 불러오기.
   - **운동·재활 기록**: 유산소 3종(러닝머신/천국의 계단/야외 러닝) 스텝퍼, 상·하체/코어 종목별 무게(kg) 기억 및 카드 순서 변경, 손목 재활 기록.
   - **식단·컨디션**: 3끼 식단·홈카페(말차/커피/단백질) 타임스탬프 기록, 컨디션 태그, 일일 퀘스트 자동 수령.
   - **주간 평가 리포트 & AI 상담 프롬프트**: 주간 리포트 열람(`weekly_reports.js`) 및 종합 코칭 프롬프트 복사(`buildComprehensiveConsultPrompt`).
3. **💬 트레이닝 톡 (`viewTalk` — `trainer_episodes.js`, `dialogue_pool.js`)**
   - 3인 메신저 및 스탠딩 스테이지(SD 치비 모드 전환 포함), 기록 동기화 연동 VN 이벤트 에피소드(총 77화, 16:9 이벤트 CG 30화 포함), Gemini API 기반 자유 채팅.
4. **☁️ 동기화 & 무인 자동화**
   - **GitHub Contents API 양방향 동기화**: 모바일 ↔ PC 간 `state.json` 실시간 동기화.
   - **GitHub Actions Discord 알림**: 매일 모닝 브리핑+10초 일본어 퀴즈, 밤 스트릭 보호 스마트 넛지, 매주 일요일 주간 결산 차트 자동 발송.

---

## 2. 기술 스택

### 프론트엔드 (웹앱 / PWA)
- **언어/구조**: Vanilla HTML5 / CSS3 / ES6+ JavaScript (프레임워크·번들러 없는 No-build 정적 PWA)
- **CDN 라이브러리 (`index.html` 로드 기준)**:
  - Tailwind CSS CDN (`https://cdn.tailwindcss.com`)
  - Pretendard 웹폰트 (`cdn.jsdelivr.net/gh/orioncactus/pretendard`)
  - `tesseract.js` v5 (`tesseract.js@5` CDN — 브라우저 로컬 OCR 폴백)
  - `qrcode-generator` v1.4.4 (동적 로드)
- **브라우저 API**: Service Worker (`sw.js`), IndexedDB(일본어 TTS 오디오 블롭 캐시), Web Speech API(최종 음성 폴백), LocalStorage.

### 로컬 도구 / 테스트 / CI 의존성
- **Node.js (`package.json`)**:
  - `msedge-tts`: `^2.1.1`
  - `tesseract.js`: `^7.0.0`
- **Python (`requirements.txt`)**:
  - `selenium >= 4.20`
  - `requests >= 2.31`
  - `pillow >= 10.0`
  - `numpy >= 1.24`
  - `scipy >= 1.10`
- **기타 도구별 추가 Python 패키지**:
  - GitHub Actions (`discord-notify.yml`): Python 3.11, `requests`, `matplotlib`(주간 차트), 시스템 폰트 `fonts-nanum`
  - 데스크톱 컴패니언 (`tools/gemini_companion/`): `PySide6` (Qt6)

### 사용하는 외부 API / 서비스 (키 값 제외)
- **GitHub REST API (Contents API)**: `state.json` 읽기/쓰기 동기화
- **Google Gemini API (`generativelanguage.googleapis.com`)**: 인바디/러닝/수면 Vision OCR, AI 채팅, 커스텀 일본어 레슨 생성, (선택) TTS 랩
- **Discord Webhook**: 앱 내 수동 전송 및 GitHub Actions 정기 알림
- **VOICEVOX 공개 API (`api.tts.quest/v3/voicevox/synthesis`)**: 미녹음 대사 런타임 TTS 폴백 및 오디션/배치 MP3 생성
- **Fish Audio API (`api.fish.audio`, 무료 모델 `s2.1-pro-free`)**: TTS 오디션 및 배치 MP3 사전 생성
- **Grok Web (Firefox + Selenium 자동화)**: 배경(BG)/CG/SCG 이미지 에셋 배치 생성

---

## 3. 폴더 구조

```text
GeminiFit/
├── index.html                  # 메인 단일 진입점 앱 (UI, 스타일, 동기화, OCR 호출, 채팅, 루틴/식단 로직 약 1.39만 줄)
├── kotonoha_data.js            # 일본어 다실 커리큘럼 데이터 (시즌 1~3, 23화, 스토리/퀴즈/실전훈련)
├── kotonoha_engine.js          # 일본어 다실 엔진 (VN 렌더러, 퀴즈, 듀오링고식 드릴, TTS/IndexedDB 캐시, 적응형 분석, AI 레슨)
├── trainer_episodes.js         # 3인 트레이너 + 단체 VN 이벤트 에피소드 데이터 (총 77화)
├── dialogue_pool.js            # 트레이너 상황별 대사 풀 및 스마트 응답 헬퍼
├── weekly_reports.js           # 주간 평가 리포트 시드 데이터 및 스토리지 키 정의
├── ocr_pipeline.js             # 인바디·러닝 OCR 프롬프트, 정규화, 범위/정합성 검증 모듈 (Node 테스트 가능)
├── state.json                  # GitHub API로 폰↔PC 실시간 동기화되는 사용자 실데이터
├── sw.js                       # PWA 서비스 워커 (HTML/JS 네트워크 우선, 이미지/오디오 캐시 우선)
├── manifest.json               # PWA 매니페스트 및 아이콘 설정
├── PROJECT_GUIDE.md            # 공식 배포 주소 및 버전 업·작업 규칙 가이드
├── VN_ASSET_SPEC.md            # VN 14표정 SCG·BG 규격 및 장소별 의상 자동 배치 명세 (Naninovel 1:1 호환)
├── package.json / requirements.txt
├── .github/
│   └── workflows/
│       └── discord-notify.yml  # GitHub Actions 무인 Discord 알림 (아침/저녁/주간 다중 백업 크론)
├── audio/
│   └── kotonoha/               # 일본어 학습용 사전 녹음 MP3 총 318개 (루트 수제 MP3 + auto/ 배치 생성 MP3)
├── image/
│   ├── 00 common/              # 3인 단체 CG (12개)
│   ├── 01 mio/                 # 미오 아바타·CG·SD (54개)
│   ├── 02 kotone/              # 코토네 아바타·CG·SD (55개)
│   ├── 03 gemini/              # 텐타냥(내부키 gemini) 아바타·CG·SD (63개)
│   ├── 04 extras/              # 보조 이미지 (3개)
│   ├── bg/                     # 순수 장소 배경 16:9 (14개)
│   └── scg/                    # 투명 배경 스탠딩 캐릭터 (gemini/kotone/mio 의상×표정 총 132개)
└── tools/
    ├── audit_quiz_leaks.js     # 일본어 퀴즈 정답 스포일러(노출) 자동 감사 스크립트
    ├── test_ocr_pipeline.js    # ocr_pipeline.js 단위 테스트 (52개 검증 항목)
    ├── discord_bot.py          # Discord 웹훅 알림 생성·발송기 (아침 퀴즈/저녁 넛지/주간 차트)
    ├── discord_notify_state.json # 날짜별 알림 발송 기록 (중복 발송 차단용)
    ├── pc_activity_sync.ps1    # Windows PC 활동 시간 GitHub state.json 동기화 스크립트
    ├── install_pc_activity_task.ps1 # 위 스크립트를 Windows 작업 스케줄러에 등록하는 설치기
    ├── tts_lab/                # VOICEVOX·Fish Audio·Gemini TTS 오디션 UI(audition.html) 및 MP3 배치 생성 파이프라인
    ├── gemini_companion/       # [untracked] PySide6 기반 Windows 데스크톱 컴패니언 실험 앱
    ├── batch_grok_24_assets.py # [untracked] Firefox+Grok 신규 에셋 24종 배치 생성 스크립트
    └── archive/                # 과거 일회성 이미지·데이터 생성/마이그레이션 스크립트 아카이브
```

---

## 4. 실행 방법

### 설치
웹앱 자체는 정적 파일이므로 별도 빌드가 필요 없습니다. 로컬 테스트·도구 실행 시에만 아래를 설치합니다.

```powershell
# Node 테스트/도구 의존성
npm install

# Python 자동화/TTS/에셋 도구 의존성
pip install -r requirements.txt

# (선택) 주간 리포트 차트 로컬 생성 시
pip install matplotlib

# (선택) 데스크톱 컴패니언 실행 시
pip install PySide6
```

### 로컬 실행
Service Worker 및 로컬 MP3/JSON 로드를 위해 `file://` 대신 정적 HTTP 서버로 실행합니다.

```powershell
python -m http.server 8777
```
- 메인 앱: `http://127.0.0.1:8777/`
- TTS 오디션 UI: `http://127.0.0.1:8777/tools/tts_lab/audition.html`

### 빌드 및 배포
- **빌드 명령어**: 없음 (No-build 정적 PWA).
- **배포**: `main` 브랜치에 커밋 후 원격 저장소(`origin`)로 푸시하면 GitHub Pages(`https://minusindot.github.io/GeminiFit/`)에 자동 반영됩니다.

### 테스트 및 검증 명령어
```powershell
# 1. OCR 파이프라인 단위 테스트 (현재 52 passed, 0 failed)
node tools/test_ocr_pipeline.js
# 실제 Gemini 응답 JSON 검증 시:
node tools/test_ocr_pipeline.js <gemini-response.json>

# 2. 일본어 퀴즈 정답 스포일러 감사 (현재 23화 93문항 통과)
node tools/audit_quiz_leaks.js

# 3. TTS 배치 대상 확인 (네트워크 호출 없음)
python tools/tts_lab/batch_tts.py --selection tools/tts_lab/tts_selection.json --dry-run

# 4. Discord 알림 로컬 테스트 (DISCORD_WEBHOOK_URL 환경변수 필요)
python tools/discord_bot.py --mode morning --force
```

---

## 5. 데이터 구조 및 위치

### 1) 일본어 학습 커리큘럼 (`kotonoha_data.js`)
- 전역 배열 `window.KOTONOHA_LESSONS`에 **총 23화**가 정의되어 있습니다.
  - 시즌 1: `1-1` ~ `1-12` (12화)
  - 시즌 2: `2-1` ~ `2-6` (6화)
  - 시즌 3: `3-1` ~ `3-5` (5화)
- 레슨 객체 주요 필드:
  - 메타: `id`, `season`, `episode`, `epCode`, `dayNum`, `dateLabel`, `levelBadge`, `titleJp`(`<ruby><rt>` 포함), `titlePron`, `titleKo`, `bgImage`, `grammarTip`
  - `story[]` (총 126대사): `speaker`, `nameJp`, `nameKo`, `avatar`, `sceneImg`, `audio`, `jpRuby`, `jpPlain`, `pron`, `ko`, `expr`, `bg`, `outfit`
  - `quizzes[]` (총 93문항): `type`, `promptJp`, `promptPron`, `promptKo`, `targetWord`, `targetSub`, `options[]`, `answerIndex`, `explanation`, `geminiReactJp/Pron/Ko`
  - `duolingoExercises[]` (시즌 2~3 11개 화, 총 47문항): `kind`(`match_pairs` | `listening` | `word_bank` | `choice`), `keyPhrase`, `prompt`, `pairs` 또는 `options`/`answerIndex`, `explanation`, `reactJp/Ko`

### 2) 일본어 음성 데이터 (`audio/kotonoha/`)
- 총 **318개 MP3** 파일:
  - `audio/kotonoha/*.mp3`: 초기 수제 녹음(`day1_step*.mp3`, `word_*.mp3`, `react_*.mp3`)
  - `audio/kotonoha/auto/{speaker}_{hash}.mp3`: `tools/tts_lab/batch_tts.py`로 사전 생성한 MP3
- 매핑 위치: `kotonoha_data.js` 각 스텝의 `audio` 필드 + `kotonoha_engine.js`의 `KOTONOHA_PRESET_AUDIO` 맵.
- 런타임 음성 폴백 순서: **프리셋 MP3 → IndexedDB 캐시 → VOICEVOX API (`api.tts.quest`) → Web Speech API**.

### 3) 트레이너 대사 · VN 에피소드 · 주간 리포트
- `trainer_episodes.js`: `window.TRAINER_EPISODES` (`gemini`: 23, `kotone`: 21, `mio`: 20, `dual`: 13 — 총 77화).
- `dialogue_pool.js`: `window.HEROINE_DIALOGUES`, `getSmartReply`, `getRandomDialogue`.
- `weekly_reports.js`: `WEEKLY_REPORT_SEEDS` 배열(주간 평가 시드) + 브라우저 `localStorage`(`geminifit_weekly_reports_v1`).

### 4) 사용자 상태 실데이터 (`state.json`)
- GitHub API로 동기화되는 JSON. 주요 최상위 키:
  - 피트니스/건강: `weight`, `fat`, `latestInbody`, `inbodyHistory`, `runDone`, `runDist`, `latestRun`, `runningLogs`, `gymRoutine`, `gymHistory`, `exerciseSavedWeights`, `exerciseList`, `absDone`, `rehab`, `rehabSets`, `meals`, `mealLogs`, `teaLog`, `teaTimes`, `sleepLogs`, `conditionTags`, `conditionNote`, `dailyLogs`, `deviceActivity`
  - 트레이너/게임: `bondRank`, `bondExp`, `activeTrainer`, `trainerEpisodesDone`, `questClaims`, `chatHistory`
  - 일본어 다실 (`kotonoha`): `coins`, `kotodama`, `streak`, `lastStudyDate`, `completedLessons`, `customAiLessons`, `activeLessonIdx`, `selectedSeason`, `showPron`, `quizStats`, `learningProfile`

---

## 6. 진행 상황

### 완성된 기능
- PWA 3탭 구조(루틴·식단 / 트레이닝 톡 / 일본어 다실) 및 GitHub `state.json` 실시간 양방향 동기화.
- 인바디 사진 OCR(Gemini Vision + Tesseract.js 폴백, `ocr_pipeline.js` 52개 테스트 통과) + 인바디 CSV 원본 가져오기 + 삼성헬스 수면 OCR + 러닝 OCR.
- 3인 트레이너 VN 에피소드 77화(16:9 이벤트 CG 30화 포함), 14표정 SCG 규격 및 장소별 의상 자동 배치·누락 표정 자동 폴백.
- 일본어 다실 시즌 1~3(23화, 126대사, 93퀴즈 — 스포일러 감사 0건 통과), 시즌 2~3 듀오링고식 실전 훈련 47문항, 적응형 학습 리포트, Gemini AI 커스텀 레슨 생성, IndexedDB 오디오 영구 캐시.
- GitHub Actions 무인 Discord 알림(비정각 다중 백업 크론 + 중복 발송 방지 + KST 시간창 가드).

### 만들다 만 / 진행 중인 기능
1. **`v4.8.04` 텐타냥 캐릭터 독립 리네이밍 (로컬 미커밋 상태)**: 현재 워킹 트리에 8개 파일(`index.html`, `kotonoha_data.js`, `kotonoha_engine.js`, `trainer_episodes.js`, `dialogue_pool.js`, `sw.js`, `PROJECT_GUIDE.md`, `VN_ASSET_SPEC.md`)의 미커밋 수정사항이 남아 있습니다(내부 키 `gemini` 유지, 화면 표시명 `제미니` → `텐타냥` 전환).
2. **`3-4`, `3-5`화 사전 TTS MP3 미생성**: 전체 126개 스토리 대사 중 `3-4`(5줄)와 `3-5`(5줄) 총 10줄에 `audio` 필드가 비어 있어 런타임 VOICEVOX API 폴백에 의존합니다.
3. **시즌 1(`1-1`~`1-12`) 듀오링고식 실전 훈련 미구현**: `duolingoExercises`는 현재 시즌 2~3(11개 화)에만 구현되어 있습니다.
4. **시즌 3 후속 에피소드 미완**: `VN_ASSET_SPEC.md`에 언급된 `3-6`화 등은 아직 `kotonoha_data.js`에 추가되지 않았습니다(현재 `3-5`까지).
5. **로컬 실험 도구 (untracked)**: `tools/gemini_companion/`(Qt6 데스크톱 컴패니언), `tools/batch_grok_24_assets.py`(신규 에셋 24종 배치 생성기).

### 알려진 버그 / 기술 부채
1. **스크립트 캐시 버스팅 쿼리 버전 불일치**: `sw.js`와 `index.html` UI 버전 배지는 `v4.8.04`이지만, `index.html` 2048~2053행의 `<script src="./*.js?v=4.8.03">` 쿼리스트링은 여전히 `4.8.03`으로 남아 있습니다.
2. **과거 Vercel 테스트 URL 잔재**: `index.html` 일부(Discord 웹훅 아바타 폴백 등)와 `.vercelignore`에 과거 테스트 도메인(`git-hub-private-psi.vercel.app`) 흔적이 남아 있습니다(`PROJECT_GUIDE.md`에 사용 금지 명시).
3. **`tools/.firefox_profile/` gitignore 누락**: `.gitignore`에는 `.firefox_grok_profile/`만 등록되어 있어 `tools/.firefox_profile/`이 untracked 상태로 노출됩니다(실수 커밋 위험).

---

## 7. 다음 할 일 (우선순위 순)

1. **`v4.8.04` 텐타냥 리네이밍 마무리 및 배포**: `index.html`의 `<script src="...?v=4.8.04">` 버전 쿼리 동기화 → `node tools/audit_quiz_leaks.js` 및 `node tools/test_ocr_pipeline.js` 통과 확인 → 커밋·푸시 후 라이브 사이트 검증.
2. **`3-4`, `3-5`화 사전 TTS MP3 생성**: `tools/tts_lab/batch_tts.py` + `apply_audio_fields.py`로 누락된 10개 대사의 MP3를 `audio/kotonoha/auto/`에 생성·연결해 오프라인/0ms 재생 완성.
3. **`.gitignore` 보강**: `tools/.firefox_profile/` 추가하여 브라우저 세션·프로필 파일 커밋 원천 차단.
4. **일본어 커리큘럼 확장**: 시즌 3 후속 화(`3-6`~) 추가 및 시즌 1(`1-1`~`1-12`)에도 `duolingoExercises` 확장.
5. **레거시 Vercel URL 잔재 제거**: `index.html` 내 `git-hub-private-psi.vercel.app` 참조를 공식 주소(`https://minusindot.github.io/GeminiFit/`)로 일괄 정리.
6. **untracked 도구 정리**: `tools/gemini_companion/`과 `tools/batch_grok_24_assets.py`를 정식 포함할지 별도 저장소로 분리할지 결정 후 정리.

---

## 8. 주의할 점

### 환경 변수 및 시크릿 이름 (값은 절대 커밋/기록 금지)
- **GitHub Actions Secrets** (`.github/workflows/discord-notify.yml`):
  - `DISCORD_WEBHOOK_URL`
- **로컬 Python 도구** (`tools/tts_lab/`, `tools/gemini_companion/`):
  - `FISH_AUDIO_API_KEY`
  - `GEMINI_API_KEY`
- **브라우저 앱 설정 모달 / `localStorage`**:
  - GitHub Personal Access Token (`state.json` 동기화용)
  - `GEMINI_API_KEY` / `geminiApiKey` / `GEMINI_WORKING_MODEL`
  - Discord Webhook URL
- **Windows PC 활동 동기화** (`%APPDATA%\GeminiFit\sync.json`):
  - GitHub Personal Access Token (`token` 필드)

### 특이한 설정 및 작업 규칙
- **버전 업 시 4곳 동시 갱신**: `PROJECT_GUIDE.md` 규칙에 따라 커밋 메시지는 `v4.x.xx: 요약` 형식을 유지하고, 아래 4곳을 반드시 함께 올릴 것.
  1. `sw.js`의 `CACHE_NAME`
  2. `index.html` 상단 헤더 배지
  3. `index.html` 하단 `현재 앱 버전`
  4. `index.html` 하단 `<script src="./*.js?v=...">` 쿼리스트링
- **내부 키 `gemini` 유지**: 표시 이름이 '텐타냥'으로 바뀌었으나 `state.json`, SCG/오디오 파일 경로 호환을 위해 내부 키와 폴더명(`gemini`)은 유지해야 합니다.
- **Fish Audio 무료 모델 과금 방지**: `tools/tts_lab/`에서 Fish Audio 호출 시 `model: "s2.1-pro-free"`는 반드시 **HTTP 헤더**로 전달해야 합니다. JSON 본문에만 넣으면 유료 `s2.1-pro`로 조용히 폴백되어 과금됩니다.
- **GitHub Actions 다중 백업 크론**: 정각 크론 지연을 우회하기 위해 비정각 다중 스케줄을 두고 `tools/discord_notify_state.json` + `--enforce-window`로 중복·지연 발송을 차단하는 구조입니다.

### 절대 하면 안 되는 것
- **키/토큰/브라우저 프로필 커밋 금지**: 루트에 로컬 키 파일(`*api key*.txt`)과 `tools/gemini_companion/config.json`, `tools/.firefox_profile/` 등이 있으므로 전체 스테이징(`git add -A`)이나 강제 추가 옵션을 무심코 사용하지 말 것.
- **`state.json` 임의 덮어쓰기 금지**: 앱에서 실시간 동기화되는 사용자 실데이터이므로 코드 작업·푸시 전 반드시 `git pull --rebase`를 실행할 것.
- **과거 Vercel 주소(`git-hub-private-psi.vercel.app`) 사용 금지**: 모든 링크·배포 확인은 `https://minusindot.github.io/GeminiFit/` 기준.
- **퀴즈 감사 생략 금지**: `kotonoha_data.js`를 수정한 뒤에는 반드시 `node tools/audit_quiz_leaks.js`를 실행해 정답 스포일러가 없는지 확인할 것.
- **기존 애니 캐릭터 음성 복제 모델 사용 금지**: 배포 시 저작권·권리 문제가 발생하므로 TTS 생성 시 VOICEVOX 공식 약관 준수 또는 비복제 모델만 사용할 것.
