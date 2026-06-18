# Asset Map

이미지는 파일명 순서가 아니라 **의미별 slot**으로 배치합니다.  
다른 숙소로 교체할 때도 이 매핑을 먼저 정리한 뒤 HTML에 반영해야 합니다.

## Current MADE STAY 301 Image Mapping

```text
assets/notion/img-01-23eb76d1.png = wifiQr
assets/notion/img-02-244b76d1.png = suppliesStorage
assets/notion/img-03-244b76d1.png = lightSwitch
assets/notion/img-04-246b76d1.png = parkingBuildingFront
assets/notion/img-05-23eb76d1.png = parkingPublicLot
assets/notion/img-06-23eb76d1.png = luggageStorage
assets/notion/img-07-244b76d1.png = boilerPanel
assets/notion/img-08-244b76d1.png = airconRemoteGuide
assets/notion/img-09-244b76d1.png = airconRemotePhoto
assets/notion/img-10-244b76d1.png = washerDryerLocation
assets/notion/img-11-244b76d1.png = washerDryerControl
assets/notion/img-12-244b76d1.png = inductionMain
assets/notion/img-13-244b76d1.png = inductionControls
assets/notion/img-14-244b76d1.png = inductionButtonGuide
assets/notion/img-15-244b76d1.png = inductionFullGuide
assets/notion/img-16-2ccb76d1.png = 302WasherControls
assets/notion/img-17-2ccb76d1.png = 302Washer
assets/notion/img-18-2d5b76d1.png = 302Boiler
```

## Stitch Reference Screens

```text
assets/stitch-v3/home.png = Stitch home dashboard reference
assets/stitch-v3/checkin.png = Stitch check-in guide reference
assets/stitch-v3/manual.png = Stitch appliance manual reference
assets/stitch-v3/checkout.png = Stitch checkout/contact reference
assets/stitch-v3/screen.png = additional Stitch exported screen
```

## Contact Sheet

```text
assets/contact-sheet.jpg
```

이미지 slot 확인용 contact sheet입니다. 신규 숙소로 교체할 때는 새 이미지로 contact sheet를 다시 생성한 뒤 이 문서를 업데이트합니다.

## Placement Rules

- Wi-Fi QR은 Wi-Fi 섹션에만 배치합니다.
- 주차 이미지는 Parking 섹션에만 배치합니다.
- 보일러 이미지는 Boiler/Appliances 섹션에만 배치합니다.
- 에어컨 리모컨 이미지는 Air conditioner 섹션에만 배치합니다.
- 세탁기/건조기 이미지는 Washer/Dryer 섹션에만 배치합니다.
- 인덕션 이미지는 Induction 섹션에만 배치합니다.
- 쓰레기/분리수거 전용 이미지가 없으면 무관한 이미지를 끼워 넣지 말고 텍스트 안내만 유지합니다.

## New Property Replacement Checklist

- [ ] 모든 원본 이미지 다운로드
- [ ] contact sheet 생성
- [ ] 이미지 의미별 slot 작성
- [ ] HTML 이미지 경로 교체
- [ ] `data/guide-knowledge.json`의 이미지 경로 교체
- [ ] 로컬 브라우저에서 이미지 로딩 확인
- [ ] 운영 배포 후 `badImages: []` 확인
