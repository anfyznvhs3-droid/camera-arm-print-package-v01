# 카메라 암 출력 파일

HTML 조립체 기준으로 한 세트를 준비하려면 **[조립 위치별 ZIP](../arm-by-assembly-v01.zip)** 을 받으세요. [폴더에서 보기](by-assembly/) · [부품명과 수량 대조표](by-assembly/BOM.csv)

| 조립 위치 | 파일 수 | 구성 |
|---|---:|---|
| [B0 · 선반 고정](by-assembly/01-B0-shelf/) | 3 | 베이스, 상·하부 조 |
| [B1](by-assembly/02-B1/) | 5 | 본체, Q1 캡과 브레이크 |
| [A1](by-assembly/03-A1/) | 6 | 본체, Q2 핀·캡과 브레이크 |
| [A2](by-assembly/04-A2/) | 6 | 본체, Q3 핀·캡과 브레이크 |
| [카메라 관절](by-assembly/05-camera-joints/) | 11 | H1, T1, 관절 핀·캡·슈·너트·노브 |

**한 세트는 23종 31개입니다.** ZIP 안의 STL을 파일마다 한 개씩 출력합니다. 공용 형상도 조립 위치별로 들어 있습니다. 예를 들어 A1의 Q2-pin-trial과 A2의 Q3-pin-trial은 같은 핀이며 두 위치에 한 개씩 필요합니다. 파일 끝의 `__x1`은 수량입니다. Windows 파일명에서는 HTML의 `:1`을 생략했습니다.

이 묶음은 [assembly-viewer.html](../assembly-viewer.html)에 내장된 형상을 사용합니다. 기존 개별 STL과 B1 본체 및 노브 5개의 버전이 다릅니다. 부품을 혼용할 때는 결합부를 먼저 확인하세요. 기존 ZIP에는 B0가 빠져 있습니다. 기존 manifest.json은 기존 개별 STL용이며 이 묶음의 수량은 BOM.csv를 따릅니다.

카메라 모듈, 금속 체결품, 페달 및 지그는 제외했습니다. 실물 조립 공차와 강도는 별도 검증이 필요합니다.
