# 3D 사무실 댄스

Three.js로 만든 3D 인물 모델입니다. 시점, 동작, 복장, 친구를 버튼으로 바꿀 수 있어요.

**보기:** https://ellydot.github.io/office-3d-dance/

## 내 컴퓨터에서 실행하기

설치할 것은 없습니다. 이 폴더에서 아래 명령을 실행하고 http://localhost:8123 을 여세요.

```bash
python3 -m http.server 8123
```

## 수정 제안하기

1. 오른쪽 위 **Fork**를 눌러 내 계정으로 복사합니다.
2. `index.html`을 고치고 실행해서 확인합니다.
3. **Pull request**를 보냅니다. 무엇을 바꿨는지 적고 화면 사진을 붙여 주세요.

승인되어 `main`에 합쳐지면 웹사이트에 자동으로 반영됩니다.

초대받은 공동 작업자는 승인 없이 `main`에 바로 올릴 수 있습니다. 올리기 전에 꼭 실행해서 확인해 주세요.

## 어디를 고치면 되나요

코드는 모두 `index.html`에 있습니다.

| 하고 싶은 것 | 찾을 곳 |
|---|---|
| 버튼 추가 | `const MENU` (한 줄 = 버튼 하나) |
| 동작 추가 | `function pose` (관절별 각도를 돌려줌) |
| 복장 | `function wear`, `function buildFairy` |
| 시점 | `const V` |
| 친구 추가 | `const pals` (이름을 넣으면 자리가 자동으로 정해짐), `toggleMae`, `function arrange` |
| 챌린지 춤 추가·수정 | `const DANCES` (`song(BPM, 박 수, …)` 안에 박자, 왼팔, 오른팔, 몸·다리), 팔 자세 이름은 `const ARMS`, 손 모양은 `GRIP`, 손바닥 방향은 `PALM`, 버튼은 `MENU`의 `춤` |
| 배드 챌린지 | `const BAD`, `BADCUT` (반복할 구간) |
| 먹이주기 | `MENU`의 `먹이주기`, 음식 모양 `buildMeal`·`buildLunch`·`buildSticks`·`buildFrappe`, 먹는 움직임 `DANCES`의 `food`, `mealTime` |
| 사무실 꾸미기 | `회사 사무실` 주석 아래 (`team` 자리, `plant` 화분, `city` 창밖) |
| 말풍선 대사 | `const LINES` |
| 바람불기 | `SCENE.wind` (대사), `pose` 의 `wind`·`hold`·`brace`, `blow` |
| 동작별 대사 | `const SCENE` |
| 삐지기, 19금 봤을 때 | `DANCES.sulk`, `DANCES.spicy`, `peek` |
| 도련님 복장, 부채 | `buildPrince`, `crown`, `fanning` |
| 벽 간판 글씨 | `SIGN` |
| 책상 꾸미기 | `deco`, `figures` |
| 치즈케이크 | `buildCake` |
| 가오리찜, 찹쌀떡, 마카다미아 초콜릿 | `buildRay`, `buildMochi`, `buildMaca` |
| 몽실토끼 잠옷 (치이카와 토끼 잠옷 모양) | `buildBunny`, `bunnyParts`, 후드 얼굴 자수는 `hoodFace`, 주머니 그림은 `pocketArt` |
| 기갈 (친구가 추가) | `startFight`, `fight`, `YELLS` |
| 우빈 평상복 | `chestPrint`, `wideLegs`, `wideSeat`, `buildDaily` |
| 드론 | `dronePath` (비행 길), `buildDrone` |
| 해피 2027 (새해 옥상) | `buildNewYear`, 불꽃 `launch`, 숫자 세기 `COUNT`·`PARTY`, 자정 시각 `MIDNIGHT`, 새해 인사 `WISHES`, 양머리 수건 `sheepHat` |
| 끊김 줄이기 | 무거운 모양을 조금씩 만드는 `slowly`·`later`, 그리기 전에 준비하는 `prepare`, 미리 만들어 두는 `early`, 물건을 합치는 `bake`, 느린 기기의 해상도 `tune` |

## 지켜 주세요

- 등장인물은 실제 사람을 본떴습니다. 조롱하거나 불쾌하게 만드는 수정은 받지 않습니다. 이름이나 사진 같은 개인정보도 올리지 마세요.
- 미쿠 모델은 Sour暄 님의 **Sour式初音ミク**입니다. `miku/ReadMe.txt`의 이용 조건을 따르고, 그 파일을 지우지 마세요. 상업적 이용은 할 수 없습니다.
- 몽실토끼 잠옷은 치이카와의 토끼 잠옷을 보고 만든 팬 작품입니다(캐릭터 ©nagano / chiikawa committee). 이것도 상업적으로 쓰지 마세요.
- 初音ミク © Crypton Future Media, INC. www.piapro.net
