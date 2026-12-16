# 우리 교실 공룡 AR

움직이는 공룡 6종을 3D로 보고, 휴대폰·태블릿 AR로 교실 바닥이나 책상 위에 세워 보는 초등 수업용 웹앱입니다.

## 할 수 있는 것

- **공룡 6종**: 티라노사우루스, 트리케라톱스, 스테고사우루스, 벨로키랍토르, 아파토사우루스, 파라사우롤로푸스
- **움직임**: 가만히 · 걷기 · 달리기 · 점프 (티라노사우루스는 가만히 · 달리기 · 물기 · 꼬리 치기)
- **울음소리**: 공룡마다 다른 소리, 울 때 입을 벌리는 동작이 함께 나옴. 3D 화면에서 공룡을 톡 눌러도 울어요.
- **돌리기**: 버튼으로 45°씩 돌리기 (AR에서는 손가락 두 개로 비틀어 돌려도 됨)
- **AR 배치**: 바닥이나 책상을 비추면 그 높이에 공룡이 섬. 한 손가락으로 끌어 옮기기.
- **크기**: AR 안에서 '책상 크기' ↔ '진짜 크기' 바꾸기
- **교실 TV**: 'AR로 보기' 대신 QR 코드가 떠서 아이들이 휴대폰으로 바로 열 수 있음

## 기기별 차이

| 기기 | AR 방식 | 움직임 | 울음소리 | 앱 버튼 |
|---|---|---|---|---|
| 안드로이드 + 크롬 | WebXR | ○ | ○ | ○ (AR 화면 위에 그대로) |
| 아이폰·아이패드 + 사파리 | Quick Look | × (멈춘 자세) | × | × (애플 기본 화면) |

아이폰·아이패드는 애플 정책상 웹 페이지가 AR 화면을 직접 그릴 수 없어서 기본 AR 보기(Quick Look)로 열립니다.

## 파일

- `index.html` — 앱 전체
- `models/TRexHD.glb` — 실사풍 티라노사우루스 (질감 압축, 울부짖기·물기 동작은 필요한 부분만 잘라 냄)
- `models/*.glb` — 나머지 공룡 모델 (실제 몸길이(m)에 맞춰 크기만 조정)
- `thumbs/*.webp` — 공룡 고르기 그림
- `vendor/model-viewer.min.js` — Google model-viewer 4.4.0 (AR 밖에서 방향·크기를 바꿀 때 나던 오류를 막는 1줄 수정)
- `vendor/qrcode.js` — QR 코드 만들기

## 출처와 라이선스

- 티라노사우루스 3D 모델: This work is based on "Animated Tyrannosaurus Rex Dinosaur Running Loop" (https://sketchfab.com/3d-models/animated-tyrannosaurus-rex-dinosaur-running-loop-38007d947ae74dea83988cb0b08ee053) by LasquetiSpice (https://sketchfab.com/LasquetiSpice) licensed under CC-BY-4.0 (http://creativecommons.org/licenses/by/4.0/) — 수정: 질감 압축, 재질 변환, 실제 크기로 조정, 동작 일부 잘라 냄
- 나머지 공룡 3D 모델: **Quaternius** "Dinosaur Animated Pack" (2018) — CC0 1.0 (퍼블릭 도메인) · https://quaternius.com
- @google/model-viewer 4.4.0 — Apache License 2.0
- qrcode-generator 2.0.4 (Kazuhiko Arase) — MIT License
- 울음소리 — 녹음 파일 없이 Web Audio로 직접 합성 (저작권 없음)
- 몸길이는 널리 알려진 어림값입니다. 벨로키랍토르 모델은 영화 속 모습처럼 깃털이 없지만, 실제로는 깃털이 있었다고 알려져 있어요.
