# BangView

키보드만으로 빠르게 넘겨 보는 가벼운 이미지 뷰어입니다.

**100% 무료 · 가정용·상업용 모두 사용 가능 · 광고 없음 · 정보 수집 없음**

새 버전 확인 때만 GitHub에 접속하며, 설정에서 끌 수 있습니다.

## 다운로드

오른쪽 **Releases**에서 최신 버전을 받으세요.

| 운영체제 | 파일 |
|---|---|
| Windows 10 / 11 (64비트) | `BangView-Setup.exe` |
| macOS (Apple 실리콘) | `BangView.dmg` |

- 코드 서명이 없어서 Windows에서 처음 실행할 때 "Windows의 PC 보호" 창이 뜰 수 있습니다. **[추가 정보] → [실행]**을 누르세요.
- Apple 공증을 받지 않아 macOS에서 처음 실행하면 "BangView을(를) 열 수 없음" 창이 뜹니다. **[완료]**를 누른 뒤(휴지통으로 이동하지 마세요) **시스템 설정 → 개인정보 보호 및 보안** 아래쪽의 **[그래도 열기]**를 누르고 암호를 입력하세요. 한 번만 하면 됩니다. 버튼이 보이지 않으면 터미널에서 `xattr -cr /Applications/BangView.app`을 실행하세요. Intel 맥은 지원하지 않습니다.

## 주요 기능

- 방향키로 같은 폴더의 이전·다음 이미지 보기 (배율 유지)
- `[` `]` 단계별 축소·확대, 숫자키 `1`~`9`로 1배~9배, 마지막 배율 기억
- 창 크기 3가지 모드: 이미지에 맞춤 / 창 크기 유지 / 큰 이미지만 창에 맞게 축소 (`W`로 전환)
- 큰 이미지는 화면 높이까지 창이 커지고 스크롤, `Space`+방향키나 드래그로 이동
- `Enter`로 이미지 목록 (썸네일, 파일명, 수정일, 생성일, 용량, 키보드 탐색)
- `Ctrl`+`E`로 지정한 편집 프로그램에서 열기
- `Ctrl`+`Shift`+`S`로 JPG·PNG·WebP·BMP·TIFF 변환 저장 (JPG·WebP는 품질/압축률 선택, 가로·세로 크기 조절과 보간 방법 선택 지원)
- `Ctrl`+`C`로 보고 있는 이미지를 클립보드에 복사
- 파일 연결 설정
- 배율 등 정보는 잠깐 표시됐다가 1초 뒤 사라짐

## 지원 형식

- 일반: JPG, JPEG, JFIF, PNG, GIF, WebP, BMP, SVG, ICO, AVIF, TIF, TIFF, HEIC, HEIF
- 디자인: PSD, PSB, AI
- 카메라 RAW (내장 미리보기 표시): CR2, CR3, CRW, NEF, NRW, ARW, SRF, SR2, DNG, RAF, ORF, RW2, PEF, SRW

## 단축키

| 키 | 동작 | 키 | 동작 |
|---|---|---|---|
| `↑` `←` | 이전 이미지 | `↓` `→` | 다음 이미지 |
| `[` `]` | 축소 / 확대 | `1` ~ `9` | 1배 ~ 9배 |
| `Home` / `End` | 첫 / 마지막 이미지 | `F` / `F11` | 전체 화면 |
| `0` | 지금 그림만 화면(창)에 맞춤 | `Ctrl`+휠 | 축소 / 확대 |
| `Space`+방향키 | 스크롤 | `W` | 창 크기 모드 전환 |
| `Enter` | 이미지 목록 | `Ctrl`+`E` | 편집 프로그램에서 열기 |
| `Ctrl`+`C` | 클립보드에 복사 | `Ctrl`+`Shift`+`S` | 다른 형식으로 저장 |
| `Ctrl`+`O` | 파일 열기 | `Ctrl`+`,` | 설정 |
| `Esc` | 종료 (전체 화면이면 끄기) | 우클릭 | 메뉴 |

## 라이선스

BangView는 개인·가정·기업·학교 등 어디서든 무료로 사용할 수 있습니다.
원본 그대로 무료 재배포는 가능하지만 판매나 변조 배포는 할 수 없습니다. 전문은 [LICENSE.txt](LICENSE.txt)를 보세요.

### 포함된 오픈소스

- **Electron** — MIT License (https://github.com/electron/electron)
- **Chromium** — BSD 계열 라이선스 (설치 폴더의 LICENSES.chromium.html)
- **ag-psd** (PSD) — MIT License (https://github.com/Agamnentzar/ag-psd)
- **PDF.js** (AI) — Apache License 2.0 (https://github.com/mozilla/pdf.js)
- **Material Symbols** 아이콘 (Google) — Apache License 2.0 (https://github.com/google/material-design-icons)
- **UTIF.js** (TIFF) — MIT License (https://github.com/photopea/UTIF.js)
- **libheif-js** (HEIC, libheif·libde265 포함) — GNU LGPL v3 ([LGPL-3.0.txt](LGPL-3.0.txt))
  - 소스 코드: https://github.com/catdad-experiments/libheif-js
  - libheif: https://github.com/strukturag/libheif
  - libde265: https://github.com/strukturag/libde265
