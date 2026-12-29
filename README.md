# ETF 연구실 2.0 시작하기

[대시보드](https://subsuby2002-cell.github.io/curly-octo-waddle/) · [Pages 설정](https://github.com/subsuby2002-cell/curly-octo-waddle/settings/pages) · [프로젝트 내려받기](https://github.com/subsuby2002-cell/curly-octo-waddle/archive/refs/heads/main.zip)

저장소 관리자가 Pages에서 Deploy from a branch → main → / (root) → Save를 선택해야 웹 주소가 활성화됩니다. 압축을 푼 폴더에서 index.html을 열면 인터넷 배포 없이도 사용할 수 있습니다. 기본 데이터는 2026년 12월 28일까지이며 자동 갱신되지 않습니다.

## Codex에서
프로젝트를 열 때 index.html과 .agents 폴더가 함께 있는 디렉터리를 선택합니다. 새 대화에서 다음 요청을 하나씩 사용하세요.

- `$grill-me ETF 분석에서 무엇을 먼저 정해야 할지 한국어로 질문하고 선택지와 추천 이유를 알려줘. 아직 파일은 수정하지 마.`
- `$karpathy-guidelines index.html에서 수익률과 최대낙폭 계산을 검증하고 문제만 한국어로 알려줘.`

## Hermes에서
[공식 Windows 데스크톱 앱](https://hermesagent.com/desktop#downloads)을 설치한 후 모델 설정에서 지원되는 계정으로 로그인합니다. ChatGPT or Codex Subscription이 보이면 기존 ChatGPT 계정으로 인증할 수 있습니다. 다른 앱의 인증 정보 가져오기는 건너뛰어도 됩니다. 비밀번호나 API 키를 채팅이나 공개 저장소에 올리지 마세요.

Hermes CLI를 사용하는 경우 이 프로젝트 폴더에서 두 SKILL.md 내용을 확인한 뒤 다음 명령을 한 줄씩 실행하세요.

```
hermes skills trust .
hermes skills list
hermes
```

첫 요청 예시 — grill-me 스킬을 사용해 미국 ETF를 비교할 때 어떤 기준이 필요한지 한국어로 한 번에 한 가지씩 물어봐 줘.

## 출처
- [Matt Pocock의 grilling](https://github.com/mattpocock/skills) 기반 grill-me 변형, MIT. MATT-LICENSE.txt 참고
- [Karpathy Guidelines](https://github.com/forrestchang/andrej-karpathy-skills) MIT
- [Hermes Agent](https://github.com/NousResearch/hermes-agent)는 별도 설치
