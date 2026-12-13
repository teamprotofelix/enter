# EQ오락실 (EQ Arcade)

![EQ오락실](PGlogo.jpg)

**https://enter.moip.ai.kr** — 심사품질 AI센터가 만든 즐거운 오락실 포털입니다.

특허·상표·디자인 심사 지식을 게임으로 즐기는 정적 사이트로, GitHub Pages에서 운영됩니다. 메인 사이트 [심사품질 AI센터(eqai.moip.ai.kr)](https://eqai.moip.ai.kr)와 같은 네온 스타일을 사용합니다.

## 🎮 게임 목록

| 게임 | 위치 | 설명 | 소스 |
|---|---|---|---|
| **배틀최강전** | [`battles/`](battles/index.html) | 15인의 개성 넘치는 파이터가 펼치는 대전 격투 게임 | [GitHub](https://github.com/teamprotofelix/enter/tree/main/battles) |
| **심사기준 스트라이커** | [`exam_striker/`](exam_striker/index.html) | 특허·실용신안 심사기준 OX 퀴즈 슈팅 게임 | [GitHub](https://github.com/teamprotofelix/enter/tree/main/exam_striker) |
| **마리의 SKILL CORE: 데이터 방어전** | [게임 열기](https://game-skills.moip.ai.kr/) | 7개 작전 구역을 돌파하며 배우는 AI 품질진단 | [GitHub](https://github.com/teamprotofelix/Game_EQ_Skill) |
| **심사관 VS 거절이유 군단** | [게임 열기](https://game-pe-vs.moip.ai.kr/) | 심사관을 골라 오류의 군단에 맞서는 생존 액션 | [GitHub](https://github.com/teamprotofelix/Game_Patent_Examiner_VS) |
| **Claim Match: 청구항 퍼즐** | [게임 열기](https://game-pe-puzzle.moip.ai.kr/) | 4개 월드와 40개 스테이지를 탐험하는 매치 3 퍼즐 | [GitHub](https://github.com/teamprotofelix/Game-Pe-Puzzle.) |
| **Cafe BARA: 작은 카페의 하루** | [게임 열기](https://game-cafebara.moip.ai.kr/) | 카피바라 바라의 카페 운영 게임 | [GitHub](https://github.com/teamprotofelix/Cafe_BARA_Tycoon) |
| **카페바라-다낚아!** | [게임 열기](https://game-cafebara-danaka.moip.ai.kr/) | 세계 8곳을 여행하며 어류 도감을 채우는 낚시 게임 | [GitHub](https://github.com/teamprotofelix/Cafe_BARA_Danaka) |
| **먹선의 무인** | [게임 열기](https://game-ink-fist.moip.ai.kr/) | 열 개의 관문에 도전하는 흑백 3D 횡스크롤 무술 액션 | — |
| **잿빛 변경** | [게임 열기](https://ashen-frontier.eqai-6414.chatgpt.site/) | 네 지역을 탐험하고 개척막을 키우는 전략 시뮬레이션(현재 싱글플레이) | — |
| **수다 크래프트** | [게임 열기](https://suda.moip.ai.kr/) | 주먹 대신 말풍선이 날아오는 3D 먹선 격투. 네 가지 수다 유파로 12개 관문에 도전하세요. | [GitHub](https://github.com/teamprotofelix/Game_Suda_Craft) |
| **세레나의 일본어 회화 어드벤쳐** | [게임 열기](https://serena-nihongo.moip.ai.kr/) | 공항, 전철, 카페 등 9개 장소를 여행하며 118개 대화 상황에서 일본어를 듣고 답해 보세요. | [GitHub](https://github.com/teamprotofelix/Serena_Nihongo_Arcade) |

게임은 계속 추가될 예정입니다.

## 📁 구조

```
├── index.html              ← EQ오락실 포털 (게임 선택 허브)
├── PGlogo.jpg              ← 포털 로고
├── img_character/          ← 게임 공용 캐릭터 이미지 (투명 PNG)
├── img_game/               ← 외부 게임 카드 이미지 (WebP)
├── battles/                ← 게임: 배틀최강전
├── exam_striker/           ← 게임: 심사기준 스트라이커
```

## ✨ 포털 기능

- 게임 카드 선택(썸네일 이미지 없으면 캐릭터 콜라주로 자동 폴백)
- 공개 소스가 확인된 게임의 GitHub 링크
- 15인 캐릭터 네온 마퀴(일시정지 버튼 지원)
- 「오늘은 이거다!」 무작위 게임 선택
- KO / EN 언어 전환, 시스템(기본값) / 라이트 / 다크 테마 + 파티클 배경
- 접근성 지원(스킵 링크, aria, `prefers-reduced-motion`, noscript 폴백)

## ▶️ 실행 방법

별도 설치·빌드가 필요 없는 순수 정적 사이트입니다.

- **로컬 확인**: `index.html`을 브라우저에서 열거나,
  ```
  python -m http.server 8000
  ```
  후 `http://localhost:8000` 접속
- **배포**: 저장소를 GitHub에 올리고 Settings → Pages에서 루트 브랜치를 선택하면 `enter.moip.ai.kr` 커스텀 도메인(CNAME)으로 연결할 수 있습니다.

## 🔗 사이트 흐름

```
심사품질 AI센터 (eqai.moip.ai.kr)
        │  "EQ오락실" 카드
        ▼
EQ오락실 (enter.moip.ai.kr)  ← 이 저장소
        ├──▶ 배틀최강전 (/battles/)
        ├──▶ 심사기준 스트라이커 (/exam_striker/)
        └──▶ 외부 게임 9개 (먹선의 무인 등)
```

## ⚖️ 크레딧

심사품질연구회 AI센터 · TeamProtoFelix 설계 및 공익 서비스
