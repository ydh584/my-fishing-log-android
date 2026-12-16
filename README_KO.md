# My Fishing Log 안드로이드 APK 제작 프로젝트

이 프로젝트는 현재 v44 웹앱을 Capacitor Android 앱 안에 넣어 APK를 빌드하기 위한 기본 프로젝트입니다.

## 중요: 기존 기록 보존

- 기존 웹앱의 저장 키 `myFishingLogRecords`와 기록 데이터 구조는 수정하지 않았습니다.
- APK의 앱 저장공간은 기존 Chrome/GitHub Pages 저장공간과 별개입니다.
- 기존 기록이 보이는 브라우저에서 **내 기록 → 백업 내보내기**를 눌러 `my-fishing-log-backup.json`을 먼저 보관해야 합니다.
- APK 설치 후 **내 기록 → 백업 불러오기**로 가져올 수 있습니다. 현재 가져오기 동작은 기존 데이터와 합쳐 넣도록 원본 HTML에 이미 구현되어 있습니다.
- 백업 파일을 확인하기 전에는 브라우저 데이터 삭제, 앱 삭제, 초기화 작업을 하지 마세요.

## GitHub에서 APK 빌드

1. 압축을 풀고 프로젝트 안의 파일과 폴더 전체를 기존 `my-fishing-log` 저장소의 별도 브랜치 또는 별도 저장소에 올립니다. 기존 웹앱 `index.html`을 덮어쓰지 않도록 주의하세요.
2. GitHub 저장소의 **Actions** 탭을 엽니다.
3. 왼쪽에서 **Build My Fishing Log APK**를 선택합니다.
4. **Run workflow**를 누릅니다.
5. 작업이 완료되면 실행 결과 아래 **Artifacts**에서 `my-fishing-log-debug-apk`를 내려받습니다.
6. ZIP 압축을 풀면 `app-debug.apk`가 있습니다.

## 현재 단계의 제한

이 환경에는 Android SDK/Gradle 빌드 환경이 없어 여기서 APK 바이너리 자체를 컴파일하지는 못했습니다. 이 프로젝트와 GitHub Actions가 Android 빌드를 수행하도록 구성되어 있습니다. 실제 APK 설치·GPS·파일 선택·지도 동작은 휴대폰에서 확인해야 합니다.

## 기능 및 네트워크

앱 화면은 v44 HTML을 로컬 번들로 포함하지만, 현재 HTML의 Leaflet 라이브러리와 지도 타일 및 날씨/해양 API는 외부 인터넷 서비스를 사용합니다. 따라서 인터넷 연결이 필요합니다. 사진 파일 선택과 백업 파일 가져오기는 Android WebView에서 기기별 확인이 필요합니다.
