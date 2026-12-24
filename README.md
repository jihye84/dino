# 우리 교실 공룡 AR

움직이는 공룡 6종을 3D로 보고, 휴대폰·태블릿 AR로 교실 바닥이나 책상 위에 세워 보는 초등 수업용 웹앱입니다.

## 할 수 있는 것

- **공룡 6종**: 티라노사우루스, 트리케라톱스, 스테고사우루스, 벨로키랍토르, 브라키오사우루스, 파키케팔로사우루스 (모두 실사풍)
- **움직임**: 공룡마다 가진 동작이 달라요 (가만히 · 걷기 · 달리기 · 물기 · 꼬리 치기 · 풀 먹기 · 박치기)
- **울음소리**: 공룡마다 다른 소리, 울 때 입을 벌리는 동작이 함께 나옴. 3D 화면에서 공룡을 톡 눌러도 울어요.
- **돌리기**: 버튼으로 45°씩 돌리기 (AR에서는 손가락 두 개로 비틀어 돌려도 됨)
- **AR 배치**: 바닥이나 책상을 비추면 그 높이에 공룡이 서고, 그 자리에 고정돼요(휴대폰을 들고 돌아다녀도 그대로). 세우고 싶은 바닥·책상을 톡 누르면 그리로 옮겨 가고, 공룡을 한 손가락으로 끌어 옮길 수도 있어요. 책상 크기에서 '다시 놓기'를 누르면 휴대폰 앞에 다시 서요.
- **진짜 크기로 걸어오기**: AR을 켜면 공룡이 진짜 크기로 저 멀리서 쿵, 쿵 걸어와 앞에서 울어요(걷는 동작이 없는 트리케라톱스·브라키오사우루스는 발소리가 다가온 뒤 나타나요). 벽 너머에 서면 발이 벽 위에 뜬 것처럼 보이기 때문에, 눈앞 바닥이 어디까지인지 재서 모든 발이 그 안을 딛도록 거리와 몸 방향을 정해요(넓은 곳에서는 더 멀리 서서 몸이 많이 보여요). 바닥을 톡 누르면 발이 그 자리로 와요. 얼굴이나 몸통 쪽을 톡 누르면 울어요. 천장·하얀 벽처럼 무늬 없는 곳을 비춰 폰이 위치를 잃어도, 기울기 센서로 방향을 따라가며 공룡을 계속 보여 줘요. 바닥 높이는 AR 내내 다시 재서, 더 정확한 바닥이 보이면 살며시 맞춰요. '부르기'를 누르면 다시 걸어와요. '책상 크기'로도 바꿀 수 있어요. 한 번 걸어온 공룡은 크기를 다시 바꿨을 때 1초 남짓만에 나타나요. 크기 단추를 빠르게 여러 번 눌러도 마지막에 누른 크기로 자리를 잡아요(AR 안에서는 모델을 진짜 크기로 두고 받침만 줄이기 때문에 크기를 바꿀 때 다시 계산할 것이 없어요).
- **동작에 맞춘 소리와 진동**: 발이 닿을 때 쿵(땅이 눌리고 흙이 으깨지고 우르르 번지는 소리, 몸집이 클수록 낮고 길게), 꼬리가 지나갈 때 휙, 물기 전후로 그르렁, 입이 닫힐 때 딱, 박치기할 때 쾅, 풀을 뜯을 때 뜨드득, 씹을 때 우적우적, 울 때 으르르. 진동은 진동 모터가 있는 안드로이드에서만 울려요.
- **묵직한 움직임**: 큰 공룡일수록 천천히 움직여요.
- **AR 사진**: AR 화면 오른쪽의 동그란 셔터를 누르면 카메라 화면과 공룡이 함께 사진으로 찍혀요(안드로이드 크롬). 처음 한 번은 카메라 사용을 허용해야 해요.
- **셀카**: 앞 카메라로 찍으면 사람을 오려 내서 공룡이 **내 뒤에** 서요. 가운데 버튼으로 얼굴(어깨 너머로) → 다리(올려다보기) → 온몸을 바꿔요. 화면을 누르면 그 자리로 옮겨 가고, 두 손가락으로 크기를 바꿔요. 느린 기기에서는 찍은 사진에서만 사람을 오려 내요. 오려 내기는 기기 안에서만 하고, 사진을 다른 곳으로 보내지 않아요.
- **다모아와 함께**: 다모아(jihye84/damoa)의 "공룡과 사진 찍기"로 들어오면(`?damoa=…`) '셀카 찍기'와 '선생님께 보내기' 버튼이 생겨요. 찍은 사진이 학생 이름으로 다모아에 바로 제출돼요. 여러 장 받는 템플릿이면 보낸 뒤 "한 장 더 찍기"로 이어서 찍을 수 있어요. 그냥 열면 이 버튼들은 보이지 않아요.
- **교실 TV**: 'AR로 보기' 대신 QR 코드가 떠서 아이들이 휴대폰으로 바로 열 수 있음

## 기기별 차이

| 기기 | AR 방식 | 움직임 | 울음소리 | 앱 버튼 |
|---|---|---|---|---|
| 안드로이드 + 크롬 | WebXR | ○ | ○ | ○ (AR 화면 위에 그대로) |
| 아이폰·아이패드 + 사파리 | Quick Look | × (멈춘 자세) | × | × (애플 기본 화면) |

아이폰·아이패드는 애플 정책상 웹 페이지가 AR 화면을 직접 그릴 수 없어서 기본 AR 보기(Quick Look)로 열립니다.

## 파일

- `index.html` — 앱 전체
- `models/*.glb` — 공룡 모델 (실제 몸길이(m)에 맞춰 크기 조정, 질감 압축, 필요한 동작만 남기고 일부는 잘라 냄)
- `vendor/seg/` — MediaPipe Selfie Segmentation 0.1.1675465747 (사람 오려 내기, 셀카를 켤 때만 받아요)
- `vendor/model-viewer.min.js` — Google model-viewer 4.4.0 (AR 화면마다 부르는 고리 `__tick`을 더함, AR 밖에서 방향·크기를 바꿀 때 나던 오류를 막는 1줄 수정)
- `vendor/qrcode.js` — QR 코드 만들기

## 출처와 라이선스

- 공룡 3D 모델은 모두 CC BY 4.0 (http://creativecommons.org/licenses/by/4.0/) 이며, 질감 압축·재질 변환·크기 조정·동작 정리를 했습니다.
  - 티라노사우루스: "Animated Tyrannosaurus Rex Dinosaur Running Loop" by LasquetiSpice — https://sketchfab.com/3d-models/animated-tyrannosaurus-rex-dinosaur-running-loop-38007d947ae74dea83988cb0b08ee053
  - 스테고사우루스: "PBR Stegasaurus (Animated)" by Ferocious Industries — https://sketchfab.com/models/ec254ea1554941fe8a131f62db0faf3d
  - 벨로키랍토르: "PBR Velociraptor (Animated)" by Ferocious Industries — https://sketchfab.com/models/8f1744af7b0847a2aabe3df90be802f0
  - 파키케팔로사우루스: "PBR Pachycephalasaurus (Animated)" by Ferocious Industries — https://sketchfab.com/models/6eea5cee4afa4730bf75c6329a43e56d (박치기가 잘 보이도록 물러섰다 돌진해 부딪히는 동작으로 고쳤습니다)
  - 트리케라톱스: "triceratops" by Paleo Modelist — https://sketchfab.com/models/5e2fa21610ab4cd59abcbcb15007ffd5 (화면이 깨지는 부품 3개를 빼고, 풀 먹기에 되새김질하듯 씹는 동작을 덧붙이고, 피부에 비늘 질감(색·요철·거칠기)과 눈·뿔 무늬를 새로 그려 넣었습니다)
  - 브라키오사우루스: "Brachiosaurus_AR card" by Zinaida.Kovrova — https://sketchfab.com/models/751b32784e1a4ddd9c95aa88d7640ab7 (13도 기울어 뒷발이 떠 있던 것을 바로 세웠습니다)
- @google/model-viewer 4.4.0 — Apache License 2.0
- @mediapipe/selfie_segmentation — Apache License 2.0
- qrcode-generator 2.0.4 (Kazuhiko Arase) — MIT License
- 울음소리 — 녹음 파일 없이 Web Audio로 직접 합성 (저작권 없음)
- 셔터 소리(`shutter.mp3`) — Android Open Source Project의 `camera_click.ogg` (frameworks/base/data/sounds), Apache License 2.0 — 소리 크기만 키워 mp3로 바꿨어요
- 몸길이는 널리 알려진 어림값입니다. 벨로키랍토르 모델은 영화 속 모습처럼 깃털이 없지만, 실제로는 깃털이 있었다고 알려져 있어요.
