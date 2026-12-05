# Busan Port 3D Twin · 데모 영상

부산항 컨테이너 터미널을 브라우저에서 3D로 재현해 본 개인 실험 프로젝트의 데모 영상과 스크린샷입니다.
Demo videos and screenshots of a personal experiment: a browser 3D twin of container terminals in Busan, Korea.

> - 개인 학습·실험용 결과물입니다. 부산항만공사, 터미널 운영사 등 어떤 기관의 공식 자료나 입장이 아닙니다.
> - 선박·장비·컨테이너·트럭의 움직임은 모두 모의(시연용) 데이터입니다. 터미널 배치는 공개 지도·영상 등을 참고해 추정했으므로 실제와 다를 수 있습니다.
> - 소스 코드는 공개하지 않습니다. 이 저장소에는 영상과 이미지만 있습니다.
>
> Not affiliated with Busan Port Authority or any terminal operator. All movements are simulated. Source code is not
> published; this repository holds media only.

## 부산항 신항의 하루 (37초, 세로)

[![부산항 신항의 하루 미리보기](media/newport-24h-preview.gif)](media/newport-24h.mp4)

전체 영상: [media/newport-24h.mp4](media/newport-24h.mp4) (720 × 1280, 무음)

## 스크린샷

| 신항 터미널 트윈 (낮) | 운영 화면 (모의 지표·선석 일정) |
| --- | --- |
| ![신항 터미널 트윈 낮](media/twin-day.jpg) | ![운영 화면](media/twin-ui.jpg) |

| 밤 | 비 |
| --- | --- |
| ![신항 터미널 트윈 밤](media/twin-night.jpg) | ![신항 터미널 트윈 비](media/twin-rain.jpg) |

| 북항 트윈 | 신항 트럭 주행 연습 | 북항 트럭 주행 연습 |
| --- | --- | --- |
| ![북항 트윈](media/northport.jpg) | ![신항 주행](media/drive.jpg) | ![북항 주행](media/northport-drive.jpg) |

## 만든 방법

- three.js(WebGL), TypeScript, Vite로 만든 웹 페이지이며 브라우저 안에서 모의 시뮬레이션이 돌아갑니다.
- 크레인·AGV·컨테이너·선박·트럭 등 3D 자산은 코드로 생성했습니다.
- 낮·밤(실제 태양 궤적), 비·안개 날씨, 조위를 표현합니다.

## 지도 데이터 출처

- 해안선·도로·건물: © [OpenStreetMap](https://www.openstreetmap.org/copyright) contributors (ODbL)
- 지형: [Terrain Tiles on AWS](https://registry.opendata.aws/terrain-tiles/) ([출처 목록](https://github.com/tilezen/joerd/blob/master/docs/attribution.md))

## 이용 조건

영상과 이미지의 저작권은 저장소 소유자에게 있습니다(All rights reserved). 출처를 밝힌 링크 공유는 자유롭게 하셔도 됩니다.
