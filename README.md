# opus-advisor-flow

Opus가 **설계**하고 → Sonnet이 **실행**하며 → 막히면 Opus에게 **자문**받고 → 끝나면 **검토**하는,
단계형 개발 워크플로를 묶은 Claude Code 플러그인입니다.

> v0.2.0 변경점: 커맨드 이름이 `/plan`·`/advise`·`/review` 에서 **`/oaf-plan`·`/oaf-advise`·`/oaf-review`** 로 바뀌었습니다. Claude Code 내장 `/plan`(플랜 모드)과 이름이 겹치는 문제를 피하기 위함입니다. (oaf = opus-advisor-flow)

---

## 무엇이 들어있나

| 구성요소 | 슬래시 커맨드 | 하는 일 |
|---|---|---|
| oaf-plan 스킬 | `/oaf-plan` | 구현 전 코드베이스를 읽고 `plan.md` 설계서 작성 |
| oaf-advise 스킬 | `/oaf-advise` | 실행 중 막혔을 때 Opus 자문가 호출 |
| oaf-review 스킬 | `/oaf-review` | 구현 후 plan.md 대비 결과 검토 |
| opus-advisor 에이전트 | (자동 호출됨) | 읽기 전용 Opus 서브에이전트 — 조언만 하고 손은 안 댐 |
| plan.template.md | — | plan.md 작성용 템플릿 |
| CLAUDE.snippet.md | — | 프로젝트 CLAUDE.md에 붙여넣을 워크플로 규칙 |

> `/advisor` 네이티브 토글은 플러그인에 담을 수 없어서, 같은 동작을 Opus 서브에이전트로 이식했습니다. 그래서 실행 모델을 바꾸지 않고도 자문 기능이 작동합니다.

---

## 처음 설치하는 경우 (새 PC 포함)

### 1단계 · 이 폴더를 GitHub에 올린다
```bash
cd opus-advisor-flow-marketplace
git init
git add .
git commit -m "opus-advisor-flow 플러그인"
git branch -M main
git remote add origin https://github.com/<본인아이디>/<저장소이름>.git
git push -u origin main
```

### 2단계 · Claude Code에서 마켓플레이스 추가
```
/plugin marketplace add <본인아이디>/<저장소이름>
```

### 3단계 · 설치 후 적용
```
/plugin install opus-advisor-flow@my-plugins
/reload-plugins
```
설치는 user scope("Install for you")를 선택하면 이 PC의 모든 프로젝트에서 쓸 수 있습니다.

---

## 이미 깔려 있는데 새 버전으로 업데이트하는 경우

(이전 버전 `/plan` 등을 이미 설치한 상태라면 이 절차로 갱신하세요.)

1. **새 파일을 같은 GitHub 저장소에 덮어쓰고 push**
   ```bash
   git add .
   git commit -m "v0.2.0: 커맨드 이름을 oaf-* 로 변경"
   git push
   ```
2. **Claude Code에서 마켓플레이스 새로고침 + 재적용**
   ```
   /plugin marketplace update my-plugins
   /reload-plugins
   ```
   그래도 옛 커맨드가 남아 있으면, `/plugin` 메뉴 → Installed 에서 한 번 제거(uninstall) 후 다시 `/plugin install opus-advisor-flow@my-plugins` 하고 `/reload-plugins`.
3. 이제 `/oaf-` 까지 치면 `/oaf-plan`, `/oaf-advise`, `/oaf-review` 가 뜹니다. 내장 `/plan`과 더 이상 겹치지 않습니다.

---

## 사용 흐름

1. 새 작업 시작 → `/oaf-plan <작업 내용>` → plan.md 검토·승인
2. (권장) `/model opusplan` 으로 두고 구현 시작
3. 어려운 갈림길에서 막힘 → `/oaf-advise`
4. 구현 완료 → `/oaf-review`

각 프로젝트에서 이 흐름을 자동으로 강제하려면, `CLAUDE.snippet.md` 안의 블록을 그 프로젝트의 `CLAUDE.md` 에 붙여넣으세요.

---

## 설치 전 검증 (선택)
```bash
claude plugin validate .
```

## 바꿔도 되는 것들
- `marketplace.json` 의 `"name": "my-plugins"` → 원하는 이름으로 변경 가능 (영소문자·하이픈만). 변경하면 설치 명령의 `@my-plugins` 도 바꿔야 합니다.
- `owner.name`, `author.name` 의 `"마스터"` → 본인 이름/팀명
- `opus-advisor.md` 의 `model: opus`, `tools` → 환경에 맞게 조정 가능
- 커맨드 접두사 `oaf-` 가 마음에 안 들면 skills 폴더 이름과 각 SKILL.md 의 `name:` 을 원하는 이름으로 바꾸면 됩니다.

## 주의
- 마켓플레이스는 GitHub(또는 git URL)로 추가할 때만 상대경로(`./plugins/...`)가 정상 작동합니다.
- 플러그인은 직접 만든 것만 신뢰하세요.
