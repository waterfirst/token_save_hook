# Token Save Hook

Codex에서 코딩 작업을 할 때 토큰을 아끼도록 돕는 개인/팀용 로컬 플러그인 예제입니다.

핵심 목적은 다음입니다.

- 관련 파일만 읽기
- 변경 없는 파일 재작성 금지
- 최소 patch 선호
- 전체 소스 반복 출력 줄이기
- `rg` 우선 검색
- `git status`, `git diff` 반복 실행 줄이기
- React 프로젝트에서는 TypeScript, Redux Toolkit, typed hooks, RTK Query 우선

## 결론: Hook 단독 설치가 아니라 플러그인 방식

현재 Codex Desktop에서는 Hook을 단독 명령으로 바로 설치하는 방식이 아니라, 플러그인 안에 Hook 설정을 포함해 설치하는 방식으로 접근하는 것이 안전합니다.

이 저장소는 아래 구조로 되어 있습니다.

```text
token_save_hook/
  README.md
  .gitignore
  .agents/
    plugins/
      marketplace.json
  plugins/
    token-saving-hooks/
      .codex-plugin/
        plugin.json
      hooks.json
      skills/
        token-saving-defaults/
          SKILL.md
```

## 올려야 하는 파일

GitHub에는 아래 파일만 올리면 됩니다.

```text
README.md
.gitignore
.agents/plugins/marketplace.json
plugins/token-saving-hooks/.codex-plugin/plugin.json
plugins/token-saving-hooks/hooks.json
plugins/token-saving-hooks/skills/token-saving-defaults/SKILL.md
```

올리지 않을 파일:

```text
.env
.venv/
__pycache__/
*.pyc
*.log
개인 토큰/쿠키/비밀번호가 들어간 메모
```

## 설치 방법 1: GitHub 저장소에서 설치

저장소를 만든 뒤 이 폴더 내용을 그대로 push합니다.

예시 저장소:

```text
https://github.itplatform.samsungdisplay.net/water-choi/token_save_hook
```

Codex에서 marketplace를 추가합니다.

```powershell
codex plugin marketplace add https://github.itplatform.samsungdisplay.net/water-choi/token_save_hook --ref main
```

플러그인을 설치합니다.

```powershell
codex plugin add token-saving-hooks@token-save-hook
```

설치 확인:

```powershell
codex plugin list
```

정상이라면 아래처럼 보입니다.

```text
token-saving-hooks@token-save-hook  installed, enabled
```

Codex 앱을 재시작하거나 Hook 화면의 새로고침 버튼을 누릅니다.

## 설치 방법 2: 로컬 폴더에서 설치

GitHub push 전 로컬에서 먼저 검증할 때 사용합니다.

```powershell
cd D:\Non_Documents\!!!2026_QA\ai_seminar\token_save_hook
codex plugin marketplace add .
codex plugin add token-saving-hooks@token-save-hook
codex plugin list
```

## Hook 내용

`plugins/token-saving-hooks/hooks.json`에 2개 Hook을 넣었습니다.

### 1. SessionStart

새 세션 시작 시 코딩 기본 원칙을 적용합니다.

```text
For coding tasks, use token-efficient defaults:
- read only files relevant to the current task
- avoid rewriting unchanged files
- prefer minimal patches
- avoid repeating complete source files unless required
- summarize changes and verification briefly
- in React projects, prefer TypeScript, Redux Toolkit with hooks, useAppSelector/useAppDispatch, and RTK Query
- follow project-local AGENTS.md, PLAN.md, README.md, SKILL.md, or docs/ai_coding_rules.md
```

### 2. PreToolUse

도구 사용 직전 범위를 줄이도록 유도합니다.

```text
Before using a tool:
- inspect only relevant files
- avoid broad recursive scans unless needed
- prefer rg for search
- do not run status/diff repeatedly
```

## 같이 포함한 Skill

Hook이 UI에 바로 표시되지 않거나 현재 Codex 빌드에서 Hook 실행이 제한될 수 있어, 같은 내용을 Skill로도 넣었습니다.

```text
plugins/token-saving-hooks/skills/token-saving-defaults/SKILL.md
```

즉 Hook이 바로 동작하지 않아도, 플러그인 skill을 통해 토큰 절약 기본 원칙을 재사용할 수 있습니다.

## 트러블슈팅 기록

### 1. Hook 화면에 “훅을 찾을 수 없음”이 나옴

원인:

- Hook 메뉴는 있지만 설치된 플러그인 Hook이 없을 때 나옵니다.
- 플러그인을 설치하지 않고 `hooks.json`만 만들면 화면에 표시되지 않습니다.

조치:

```powershell
codex plugin marketplace add <repo-or-local-path>
codex plugin add token-saving-hooks@token-save-hook
codex plugin list
```

그 뒤 Codex 앱 재시작 또는 Hook 화면 새로고침을 합니다.

### 2. `codex plugin install` 명령이 실패함

증상:

```text
error: unrecognized subcommand 'install'
```

원인:

- 현재 Codex CLI는 `install`이 아니라 `add`를 사용합니다.

조치:

```powershell
codex plugin add token-saving-hooks@token-save-hook
```

### 3. `plugin.json field hooks is not accepted` 오류

증상:

```text
Plugin validation failed:
- plugin.json field `hooks` is not accepted by plugin validation
```

원인:

- 현재 validation에서는 `plugin.json`에 `"hooks": "./hooks.json"`를 직접 넣는 것을 거부합니다.

조치:

- `plugin.json`에는 `hooks` 필드를 넣지 않습니다.
- 대신 플러그인 루트에 `hooks.json`을 둡니다.

현재 구조:

```text
plugins/token-saving-hooks/
  .codex-plugin/plugin.json
  hooks.json
```

### 4. 플러그인은 설치됐는데 Hook 화면에 바로 안 보임

가능한 원인:

- Codex 앱이 플러그인 캐시를 아직 다시 읽지 않음
- 현재 빌드에서 Hook UI 노출/실행이 제한됨
- Hook 스펙이 내부적으로 변경됨

조치:

1. Hook 화면 새로고침
2. Codex 앱 재시작
3. `codex plugin list`에서 `installed, enabled` 확인
4. 그래도 안 보이면 Skill과 전역 `AGENTS.md` 방식으로 동일 규칙을 적용

### 5. 보안 주의

이 플러그인에는 인증값이 필요 없습니다.

다음 값은 절대 저장소에 넣지 않습니다.

```text
GitHub PAT
QMS cookie
QMS authorization header
DB password
.env
```

## 검증 명령

플러그인 validation:

```powershell
python C:\Users\water.choi\.codex\skills\.system\plugin-creator\scripts\validate_plugin.py C:\Users\water.choi\plugins\token-saving-hooks
```

설치 상태 확인:

```powershell
codex plugin list
```

## 권장 사용 방식

Hook만 믿기보다 아래 3단 구조를 같이 사용합니다.

```text
전역 AGENTS.md
  ↓ 개인 기본 작업 습관

프로젝트 AGENTS.md / PLAN.md
  ↓ 프로젝트 규칙과 현재 작업 계획

token-saving-hooks plugin
  ↓ Codex Hook / Skill 형태로 토큰 절약 원칙 보강
```
