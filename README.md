# Mapmory

### 여행의 순간을 지구본 위에 기록하다

사진과 지구본으로 여행의 장소와 기억을 기록하는 여행 아카이브 서비스

## 서비스 미리보기

> 아래 이미지는 앱 디자인 시안입니다. 실제 구현 화면과 다를 수 있습니다.

<p align="center">
  <img src="assets/readme/screen0.png" width="32%" alt="Mapmory 앱 디자인 1" />
  <img src="assets/readme/screen1.png" width="32%" alt="Mapmory 앱 디자인 2" />
  <img src="assets/readme/screen2.png" width="32%" alt="Mapmory 앱 디자인 3" />
  <img src="assets/readme/screen3.png" width="32%" alt="Mapmory 앱 디자인 4" />
  <img src="assets/readme/screen4.png" width="32%" alt="Mapmory 앱 디자인 5" />
  <img src="assets/readme/screen5.png" width="32%" alt="Mapmory 앱 디자인 6" />
</p>

## 프로젝트 소개

Mapmory는 여행에서 만난 장소와 그곳에서의 기억을 사진, 지구본과 함께 담아내는 서비스입니다.

이 저장소에서 Android, iOS, Compose Multiplatform 공통 코드와 Backend를 함께 관리합니다. 각 영역의 소스, 빌드, 의존성, 배포 경계는 분리합니다.

## 프로젝트 구조

```text
2026-Mapmory/
├── client/
│   ├── androidApp/    # Android 앱
│   ├── iosApp/        # iOS 앱
│   └── shared/        # 공통 UI·상태·도메인
├── backend/           # API 서버
├── docs/              # 공통 문서와 API 명세
└── .github/           # 영역별 CI/CD
```

<details>
<summary>클라이언트와 서버의 경계</summary>

클라이언트와 서버는 HTTP/JSON API로 통신합니다. 각 영역은 별도의 빌드 설정과 의존성을 관리하며 서로의 소스 파일을 직접 가져오지 않습니다.

API 모델은 각 영역에서 관리하고 필요할 때 명세로 동기화합니다. 서버 비밀정보와 클라이언트 서명키는 각각 안전한 별도 저장소에 보관합니다.

</details>

## 시작하기

### Android

```bash
cd client
./gradlew :androidApp:assembleDebug
```

### iOS

`client/iosApp`을 Xcode에서 열어 실행합니다.

### Backend

`backend` 디렉터리의 별도 실행 안내를 참고합니다.

## 문서

- [클라이언트 안내](client/README.md)
- [클라이언트 환경](client/docs/environment.md)
- [iOS 환경](client/iosApp/README.md)
- [App Store Connect 제출 체크리스트](client/docs/app-store-connect-submission-checklist.md)
- [App Store 개인정보 응답 기준](client/docs/app-store-privacy-responses.md)
- [Backend 안내](backend/README.md)

## 팀 운영 원칙

- 변경된 영역의 담당자가 해당 영역을 리뷰합니다.
- 클라이언트와 서버 변경은 각각 `client/`, `backend/` 아래에 둡니다.
- 비밀정보, 서명키, 개인 환경 경로는 커밋하지 않습니다.
- CI는 변경된 영역에 필요한 작업만 실행합니다.

---

Mapmory · 여행의 장소와 기억을 담는 아카이브
