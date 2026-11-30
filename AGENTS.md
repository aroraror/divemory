# AGENTS.md — DiveMory 소개·개인정보 처리방침 웹페이지

이 파일은 이 저장소에서 일하는 모든 AI(Claude Code, Gemini CLI, OpenAI Codex CLI, DeepSeek/Aider·OpenCode)가 함께 읽는 공통 안내입니다.
AI끼리는 기억을 나누지 못하므로, 다음 AI가 알아야 할 것은 모두 이 저장소의 파일에 적습니다.

> **이 저장소는 공개(PUBLIC) 저장소입니다.** 여기 적은 모든 글은 누구나 볼 수 있습니다.
> 개인정보(실명, 전화번호, 주소, 사업자 정보 등), 비밀 키, 내부 서버 주소, 비공개 저장소의 자세한 내용은 절대 넣지 않습니다.

## 1. 프로젝트 소개

- DiveMory 앱(스쿠버 다이버용 해양생물 도감·사진 퀴즈, Android 출시 준비 중)의 **정적 웹페이지**입니다.
- 들어 있는 페이지
  - `index.html` — 앱 소개 페이지
  - `privacy.html` — 개인정보 처리방침(한국어)
  - `privacy_en.html` — 개인정보 처리방침(영어)
  - `delete-account.html` — 계정·데이터 삭제 안내
  - `icon.png`, `hero.png` — 페이지에 쓰는 아이콘과 대표 그림
  - `.nojekyll` — 빈 파일. GitHub Pages가 Jekyll 변환을 하지 않게 하는 표시입니다.
- 이 주소들은 Google Play 콘솔(개인정보처리방침 주소, 계정 삭제 주소, 웹사이트)과 카카오 심사에 등록돼 있다고 앱 쪽 기록에 적혀 있습니다. **파일 이름과 주소를 바꾸면 안 됩니다.**

## 2. 작업 폴더

- GitHub: `github.com/aroraror/divemory`, 기본 브랜치 `main`
- Mac 작업 사본: `/Volumes/Macmini2Tb/Claude-Work/divemory`
- 참고: 앱 저장소(비공개) 기록에는 이 페이지들의 "원본"이 앱 저장소의 `site/` 폴더이고, 게시용 사본을 이 저장소에 복사해 올린다고 적혀 있습니다(예전 게시용 사본 경로는 `/Volumes/Macmini2Tb/divemory-site`로 적혀 있음). 지금도 그 방식인지, 두 곳 내용이 같은지는 **확인 필요**입니다.

## 3. 폴더 구조

```
divemory/
├── .nojekyll
├── index.html
├── privacy.html
├── privacy_en.html
├── delete-account.html
├── icon.png
├── hero.png
├── AGENTS.md      ← 공통 안내(이 파일)
├── CLAUDE.md      ← Claude Code용 (AGENTS.md를 불러옴)
├── GEMINI.md      ← Gemini CLI용 (AGENTS.md를 불러옴)
└── HANDOFF.md     ← 이어받기 파일(현재 상태·다음 할 일)
```

## 4. 실행·빌드·테스트·배포

- **빌드**: 없음. 순수 HTML 파일이라 빌드 도구·패키지 설정 파일이 저장소에 없습니다.
- **미리보기**: 브라우저로 HTML 파일을 직접 열면 됩니다. (따로 정해진 로컬 서버 명령은 저장소에 없음 — 확인 필요)
- **테스트**: 자동 테스트 없음.
- **배포(호스팅)**: GitHub Pages입니다. 근거: `.nojekyll` 파일이 있고, 앱 쪽 기록에 공개 주소가 `https://aroraror.github.io/divemory/`로 적혀 있습니다. `CNAME` 파일은 없으므로 별도 도메인은 쓰지 않습니다.
  - 공개 주소: `https://aroraror.github.io/divemory/`, `.../privacy.html`, `.../privacy_en.html`, `.../delete-account.html`
  - Pages가 어느 브랜치·폴더에서 게시하는지(예: `main`의 루트)는 저장소 파일로 알 수 없어 **확인 필요**입니다. `main`에 올리면 곧 공개된다고 생각하고 조심합니다.
- **`main`에 푸시하는 것 = 공개 배포**입니다. 사용자 승인 없이 `main`에 올리지 않습니다.

## 5. 개발 규칙

- 사용자가 요청하지 않으면 페이지 내용을 바꾸지 않습니다.
- 개인정보 처리방침은 실제 앱 동작과 맞아야 합니다. 앱 기능이 바뀌어 방침을 고칠 때는 한국어판(`privacy.html`)과 영어판(`privacy_en.html`)을 함께 고치고, 시행일을 적습니다. 방침에는 "바뀌면 시행 7일 전에 알린다"고 적혀 있습니다.
- 법률 검토는 받지 않은 문서라고 앱 쪽 기록에 적혀 있습니다. "법적으로 문제없다"고 말하지 않습니다.
- 공개 문의처는 페이지에 이미 적힌 메일 주소 하나만 씁니다. 전화번호·주소 등 다른 개인정보는 올리지 않습니다(사용자 결정).
- 아직 검수가 끝나지 않은 도감을 "완성된 도감"처럼 소개하지 않습니다.
- 커밋 작성자 메일은 GitHub noreply 주소(`aroraror@users.noreply.github.com`)를 씁니다. 개인 메일이 커밋에 들어가지 않게 합니다.
- 페이지 맨 위 상태 표시(지금은 "Android 출시 준비 중")는 실제 상태가 바뀌었을 때만 고칩니다.

## 6. 비밀 정보

- 이 저장소에는 비밀 정보가 없고, 앞으로도 넣지 않습니다(공개 저장소).
- 다루면 안 되는 것(이름만): GitHub 로그인·토큰, GitHub 2단계 인증 복구 코드, 앱 서버(Supabase) 키, 카카오 앱 키, 앱 서명 키. 값은 어디에도 적지 않습니다.

## 7. 이어받기 규칙 (모든 AI 공통)

- 이 저장소의 핸드오프 파일은 **`HANDOFF.md`** 입니다.
1. **시작하면** `AGENTS.md`와 `HANDOFF.md`를 먼저 읽고, `git pull`로 최신 상태를 받습니다.
2. **끝나면** `HANDOFF.md`(현재 상태 / 최근 끝낸 일 / 진행 중 / 다음 할 일 / 주의할 점)를 갱신하고 커밋·푸시합니다. 단, `main`은 공개 배포이므로 사용자가 허락한 브랜치에만 푸시합니다.
3. **두 AI가 동시에 작업하지 않습니다.** 한 AI가 끝내고 푸시한 뒤에 다음 AI가 시작합니다.
4. 사용자에게는 **쉬운 한국어 존댓말**로 보고하고, **실제로 확인한 것만 완료**라고 말합니다. (예: 파일을 고친 것 ≠ 공개 주소에서 바뀐 것을 확인한 것)

## 8. 도구별 메모

- **Claude Code**: `CLAUDE.md`를 자동으로 읽고, 그 안의 `@AGENTS.md`로 이 파일을 불러옵니다.
- **Gemini CLI**: `GEMINI.md`를 자동으로 읽고, 그 안의 `@AGENTS.md`로 이 파일을 불러옵니다.
- **OpenAI Codex CLI**: `AGENTS.md`를 직접 읽습니다.
- **DeepSeek (Aider)**: 자동으로 읽지 않으므로 이렇게 시작합니다.
  `aider --read AGENTS.md --read HANDOFF.md`
- **DeepSeek (OpenCode)**: `AGENTS.md`를 읽는 것으로 알려져 있지만, 시작할 때 `AGENTS.md`와 `HANDOFF.md`를 읽으라고 직접 말해 주는 것이 안전합니다.
