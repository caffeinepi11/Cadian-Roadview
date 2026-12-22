# ROADVIEW

CAD 도면 좌표와 카카오 로드뷰를 연동하는 AutoLISP (CADian / IntelliCAD 계열).

- `ROADVIEW` : 도면에서 점을 클릭하면 해당 위치의 로드뷰를 브라우저로 엽니다.
- 로드뷰에서 위치를 옮기면 CAD 화면이 따라 이동합니다. (브라우저의 📡 버튼으로 켜기/끄기)
- `GOTO` : 자동 이동이 안 되는 환경에서 마지막 로드뷰 위치로 수동 이동합니다.

## 사용

1. [카카오 개발자 콘솔](https://developers.kakao.com)에서 JavaScript 키를 발급하고, 플랫폼 > Web 도메인에 `http://localhost:8600`을 등록합니다.
2. `roadview.lsp`의 `*KAKAO-JS-KEY*` 값을 발급받은 키로 바꿉니다.
3. CAD에서 `APPLOAD`로 `roadview.lsp`를 불러온 뒤 `ROADVIEW`를 입력합니다.

## 요구 사항 / 제한

- Windows, PowerShell, CAD의 COM 자동화(`Icad.Application`). 설치된 CADian의 ProgID는 APPLOAD 시 자동 탐지됩니다.
- 로컬 서버(`localhost:8600`)를 임시 폴더에 생성해 사용합니다.
- 좌표계는 TM중부원점(EPSG:5186 근사)으로 고정되어 있습니다. 다른 좌표계는 `TM2WGS84`, `WGS2TM`, 서버 내부 `ConvertTo-TM`을 함께 수정해야 합니다.
- CAD 화면 이동 시 로드뷰가 따라가는 방향(CAD → 로드뷰)은 지원하지 않습니다.
- AutoCAD는 검증하지 않았습니다.
