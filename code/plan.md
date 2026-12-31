# RHWP 데스크톱 앱 개발 계획서 (Go + Wails v3)

> 기준 시점: 2026년 12월 말 (`rhwp v0.9.3`, `Wails v3.2.0` 안정판 기준)

## 1. 목표

1. **최소 공수 · 유연한 최신 포팅:** `edwardkim/rhwp` 업스트림 소스를 포크하거나 수정하지 않고, 빌드 산출물(`dist/`)과 네이티브 CLI(`bin/`)만 교체해 최신 버전을 흡수한다.
2. **Go Wails 경량 · 크로스플랫폼:** 단일 네이티브 바이너리로 Windows · macOS · Linux를 지원하고, 비크로스플랫폼 브라우저 API만 최소한의 런타임 심(Shim)으로 연결한다.
3. **한컴한글 기능 · 조판 · HWPX 최대 지원:** `rhwp-studio` UI 전체(편집, HWP/HWPX/HML, PDF 가져오기 등)와 호스트 글꼴 조판 연동, Native Skia CLI 출력을 결합한다.
4. **오프라인 우선 + 선택적 온라인 캐시:** 기본 완전 오프라인으로 동작하되, 온라인 모드에서 라이선스 제약으로 동봉하지 못하는 외부 폰트를 프로그램 디렉토리 캐시에 내려받아 오프라인에서 우선 재사용한다.

---

## 2. 아키텍처 및 프로젝트 구조

별도 설정 창, `manifest.json`, 별도 감사 프로그램 등 부가 계층을 모두 걷어내고 **Go 3파일 + JS 1파일 + 리소스 2폴더**로 단순화한다.

```text
my-hwp-app/
├── main.go       # Wails v3 앱, 단일 인스턴스, 파일 연결, config.json, 네이티브 메뉴 토글 2개
├── bridge.go     # AssetOptions.Middleware (<head> shim.js 1줄 주입), /__shim/save, CLI 호출
├── fonts.go      # cache/fonts 우선 스캔 -> PC 설치 글꼴 병합, 온라인 다운로드, /__shim/fonts
├── shim.js       # setProvider(조판 ON 고정), <a download> 가로채기, notifySaved(), 인쇄 위임
├── dist/         # rhwp-studio 무수정 빌드 산출물 (외부 웹폰트 차단 빌드, embed.FS)
└── bin/          # 플랫폼별 rhwp 릴리스 네이티브 CLI 바이너리 (Native Skia 포함)
```

- **업스트림 무수정 원칙:** `dist/` 내부 JS 파일을 치환하지 않고, Wails v3 `AssetOptions.Middleware` 로 `index.html` 의 `<head>` 직후에 `/__go_shim.js` 1줄만 런타임 주입한다.
- **내부 인증:** Go `/__shim/*` 엔드포인트는 실행 시 생성한 랜덤 세션 토큰 헤더(`X-Shim-Token`)로 검증한다.
- **보안 및 오리진:** 최상위 단일 창으로 충분하면 Wails 기본 애셋 서버를 사용하고, `iframe`/v1 `MessageChannel`(`#2396`)이나 WASM Worker 제약이 발생하면 `127.0.0.1:0` 루프백 HTTP 서버로 전환해 `window.SetURL()` 로 연다.

---

## 3. 핵심 기능 설계

### 3.1 설정 (`config.json`) — 최소 2항목

별도 설정 UI 화면 없이 **네이티브 앱 메뉴의 체크 토글 2개**로 제어한다.

```json
{
  "onlineMode": false,
  "autoBak": true
}
```

| 메뉴 항목 | 키 | 기본값 | 동작 |
| :--- | :--- | :--- | :--- |
| `설정 → 온라인 모드 (폰트 다운로드)` | `onlineMode` | `false` | `false` 면 외부 네트워크 요청 0건. `true` 로 전환 시 Go가 외부 폰트를 캐시 폴더에 다운로드하고 리비전 갱신 알림 발송 |
| `설정 → 저장 시 .bak 자동 백업` | `autoBak` | `true` | 기존 파일을 덮어쓸 때 `.bak` 사본 생성 후 원자적 교체 수행 |

### 3.2 오프라인/온라인 모드 & 글꼴 캐시 파이프라인

`rhwp-studio` 빌드 시 외부 웹폰트(CDN) 차단 스위치를 활성화해 브라우저(WebView)의 직접 외부 요청과 `FontFace.load()` 무기한 대기(`#8614`)를 원천 차단하고, 네트워크 제어권을 Go로 단일화한다.

1. **캐시 폴더 위치 (프로그램 디렉토리 우선 + 권한 폴백)**
   - 기본 경로: `<실행파일 디렉토리>/cache/fonts/`
   - 쓰기 불가 경로(macOS `.app`, Linux `/usr/bin`·AppImage, Windows `Program Files` 등)에서만 쓰기 프로브 실패 시 `os.UserCacheDir()/<appName>/cache/fonts/` 로 자동 폴백한다.
2. **온라인 모드 다운로드 (`onlineMode == true`)**
   - `rhwp-studio` 의 외부 폰트 URL 목록(예: `cdn.jsdelivr.net` 경유 함초롬체 등 — 라이선스 조건상 앱 패키지 미동봉, 사용자가 본인 환경에서 직접 캐시)을 Go 상수 슬라이스로 관리한다.
   - `net/http` (타임아웃·취소 지원)로 `.tmp` 임시 파일에 내려받은 뒤 원자적 `os.Rename()` 으로 반영한다.
   - 다운로드 완료 즉시 `HostFontProvider.subscribe` 콜백으로 에디터에 리비전 변경을 통지한다.
3. **글꼴 해석 우선순위 (`manifest.json` 없이 폴더 스캔 병합)**
   - **1순위:** 캐시 폴더 (`cache/fonts/`)
   - **2순위:** PC 설치 글꼴 (`github.com/adrg/sysfont` + `golang.org/x/image/font/sfnt` 로 `name` 테이블·weight/style·TTC face index 메타데이터 보강, CGO 불필요)
   - **3순위:** `dist/` 번들 오픈 폰트(`NotoSansKR`, `NotoSerifKR`, `LatinModernMath` 등) 및 `rhwp` 엔진 기본 대체 체인
   - 동일 글꼴이 1·2순위에 모두 있으면 1순위만 노출해 중복을 제거하고, JS에는 OS 파일 경로 대신 opaque ID만 전달한다.
4. **조판 연동 상시 활성화**
   - `queryLocalFonts()` 폴리필 대신 공식 `window.rhwpStudio.fonts.setProvider({ getSnapshot, readFace, subscribe })` (`#7403`/`#7405`)에 연결한다.
   - 조판 전 원본 프로그램 선택 연동 옵션(`#8946`/`#9024`)은 업스트림 하위 호환성을 위한 opt-in 플래그이므로, 별도 설정으로 빼지 않고 `shim.js` 에서 **항상 활성화**로 고정한다.

> **라이선스 안내:** 재배포 제한이 있는 폰트는 앱 배포본에 포함하지 않으며, 온라인 모드 메뉴 설명이나 최초 활성화 안내에 해당 폰트 라이선스 조건(예: 비상업적 사용 등)을 1줄로 명시한다.

### 3.3 자동 `.bak` 백업 & 저장 수명주기

1. 사용자가 저장/내보내기를 실행하면 `shim.js` 가 `<a download>` `blob:` 바이트를 가로채 `POST /__shim/save` 로 전송한다.
2. 대상 경로를 결정한다(기존 파일 덮어쓰기 또는 `app.Dialog.SaveFile()`).
3. **암호화된 HWP 가드:** 원본이 암호 문서일 때 의도치 않게 암호 해제본으로 덮어써지지 않도록 다른 이름으로 저장(Save As) 확인을 거친다.
4. **자동 `.bak` 생성 (`autoBak == true` 인 경우):** 대상 파일이 이미 존재하면 `<원본파일명>.bak` 로 먼저 복사·flush 한다.
5. **원자적 저장:** 동일 디렉토리에 `<원본>.tmp` 로 기록 → `Sync()` → `Close()` → `os.Rename()` 으로 원본을 교체한다.
6. **복구 팝업 방지:** HTTP 200 응답 직후 `shim.js` 가 `window.rhwpStudio.notifySaved(fileName)` (`#2660`/`#2667`)을 호출해 `dirty` 상태를 해제하고 `IndexedDB`(`rhwpStudioAutosave`) draft를 정리한다.

### 3.4 렌더링 · 인쇄 · 고품질 출력

- **화면 렌더링:** WebView 엔진별 Canvas2D 글리프 폭 차이를 줄이기 위해 번들된 **CanvasKit(Skia WASM)** 경로를 우선 검토한다.
- **OS 인쇄:** `window.print()` 호출을 Wails v3 `Window.Print()` 로 위임한다.
- **PDF / PNG 출력:** 동봉된 `rhwp` 네이티브 CLI(Native Skia 포함)를 `os/exec` 로 호출하고, 화면과 동일한 1·2순위 폰트 목록으로 임시 `--font-environment` JSON을 생성해 전달한다.
  - 벡터 재현성 PDF: `rhwp export-pdf <input> -o out.pdf --text-as-paths --font-environment <tmp.json>`
  - 직접 PDF: `rhwp export-pdf <input> -o out.pdf --backend direct --font-environment <tmp.json>`
  - PNG 일괄 출력: `rhwp export-png <input> -o out/ --font-environment <tmp.json>`
- **OS 통합:** `fileAssociations`(`.hwp`, `.hwpx`, `.hml`)와 `SingleInstanceOptions` 로 더블클릭 실행 시 열린 창에 문서를 전달한다.

---

## 4. 단계별 구현 계획

| 단계 | 작업 내용 | 완료 기준 |
| :--- | :--- | :--- |
| **Phase 1. 사전 확인 · 최소 구동** | 1. 대상 `rhwp` 태그(`v0.9.3`)에서 ① 외부 웹폰트 차단 빌드 환경 변수명(`extension-settings.ts`, `#3585`/`#3586`), ② `setProvider` 조판 적용 옵션명(`rhwp-studio/HOST_FONTS.md`, `#8946`/`#9024`), ③ 외부 폰트 URL 목록(`font-loader.ts`), ④ 조판 엔진이 WOFF1 직접 입력을 지원하는지 또는 SFNT 변환이 필요한지 확인<br>2. `Wails v3.2.0` + `dist/` `embed.FS` 구동 확인 | 오프라인 기본 상태에서 외부 네트워크 요청 **0건**, `.hwp`/`.hwpx` 열람·편집 가능 |
| **Phase 2. 설정 · 저장 · `.bak`** | 1. `main.go`: `config.json`(`onlineMode: false`, `autoBak: true`), 네이티브 메뉴 체크 토글 2개, 파일 연결, 단일 인스턴스<br>2. `bridge.go` + `shim.js`: `/__shim/save`, `.bak` 백업, 암호 문서 가드, 원자적 저장, `notifySaved()` | 저장 후 재실행 시 복구 팝업 미발생, `autoBak` ON/OFF에 따른 `.bak` 생성 정상 동작 |
| **Phase 3. 폰트 캐시 · 조판 연동** | 1. `fonts.go`: `cache/fonts/`(권한 폴백 포함) → `sysfont`+`sfnt` 스캔/병합 및 중복 제거, 온라인 다운로더(필요 시 `compress/zlib` WOFF1→SFNT 변환 추가)<br>2. `shim.js`: `fonts.setProvider`(조판 옵션 ON 고정) + `subscribe` 리비전 갱신 | ① 온라인 다운로드 후 오프라인 전환 → 캐시 폰트 사용<br>② 캐시 삭제 후 오프라인 → PC 폰트 사용<br>③ 둘 다 없을 때 → 번들/대체 폰트 사용 |
| **Phase 4. CLI 출력 · 3 OS 검증** | 1. `bridge.go`: `rhwp` CLI(`export-pdf`, `export-png`, `--font-environment`) 연동 및 `Window.Print()` 위임<br>2. Windows(WebView2) · macOS(WKWebView) · Linux(WebKitGTK) 스모크 테스트 및 `wails3 package` 배포본 검증 | 동일 샘플 HWP/HWPX(일반·암호·HFT/함초롬체)의 열기/저장/인쇄/PDF 및 읽기 전용 경로 캐시 폴백 확인 |

---

## 5. 업스트림 `rhwp` 버전업 유지보수 루틴

1. 새 `rhwp` 태그에서 외부 웹폰트 차단 스위치를 켜고 `rhwp-studio` 를 빌드해 `dist/` 덮어쓰기, 해당 릴리스의 OS별 CLI 바이너리를 `bin/` 에 교체한다.
2. 아래 1줄 명령으로 새로 유입된 비크로스플랫폼 Web API와 외부 URL을 확인한다.

```sh
grep -rhoE 'queryLocalFonts|show(Open|Save)FilePicker|launchQueue|window\.(open|print)|https://[^"'\'' )]+' dist/ | sort -u
```

3. `HOST_FONTS.md` / `CHANGELOG.md` 에 `rhwpStudio.*` 계약 변경이나 외부 폰트 URL 변경이 있을 때만 `shim.js` 또는 `fonts.go` 상수를 수정한다.
4. 대표 샘플(한컴오피스 생성 HWP/HWPX, 암호 문서, HFT/함초롬체 문서) 회귀 테스트 후 `wails3 package` 로 배포한다.

---

## 6. 유의사항 및 현실적 한계

- **HWPX · 조판 호환성:** `rhwp` 자체 매뉴얼 기준에서도 자기 round-trip 통과가 한컴오피스 완전 호환을 의미하지 않는다. `v0.9.3` 기준에도 HWPX 재저장 시 `linesegarray`, 표 색상 `"none"` 직렬화, 일부 인쇄 설정 유실 등 엣지 케이스(`#9942`, `#10079`, `#8318`, `#10423`)가 남아 있으므로 `autoBak: true` 기본값 유지가 필수다.
- **OS WebView 편차:** Windows는 WebView2(Chromium) 기반이라 안정적이나, Linux는 `libwebkitgtk-6.0` 런타임 의존성과 macOS는 WKWebView의 다운로드·팝업·폰트 지연 동작을 실제 환경에서 최소 1회씩 검증해야 한다.
- **저장 조판 캐시:** `setProvider` 조판 적용 옵션을 켜더라도 기존 문서의 저장 `LineSeg` 를 무조건 폐기하지 않으며, 화면 일치도 개선이 별도 출력 경로와의 완전 일치를 자동 보장하지는 않으므로 PDF 출력 시 CLI에 동일 `--font-environment` 를 전달해 차이를 줄인다.
