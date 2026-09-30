# Pro 및 라이선스

Unifyl은 **Free**와 **Pro** 두 가지 티어로 제공됩니다. Free 티어는 핵심적인 파일 관리 기능을 제공하고, Pro는 AI, 개발자 도구, 미디어 도구 등 모든 고급 기능을 잠금 해제합니다. 본 페이지에서는 기능 비교, 구매, 활성화, 라이선스 관리를 다룹니다.

---

## 목차

1. [Free vs Pro 기능 비교](#free-vs-pro-기능-비교)
2. [14일 무료 체험](#14일-무료-체험)
3. [Pro 구매](#pro-구매)
4. [Mac App Store에서 Pro 구매](#mac-app-store에서-pro-구매)
5. [라이선스 활성화](#라이선스-활성화)
   - [라이선스 키 입력](#라이선스-키-입력)
   - [LemonSqueezy API 연동](#lemonsqueezy-api-연동)
   - [Keychain 저장](#keychain-저장)
6. [활성화 제한](#활성화-제한)
7. [비활성화](#비활성화)
8. [오프라인 유예 기간](#오프라인-유예-기간)
9. [Pro 상태 표시](#pro-상태-표시)
10. [기능 게이트 시스템](#기능-게이트-시스템)
11. [문제 해결](#문제-해결)

---

## Free vs Pro 기능 비교

### 핵심 파일 관리

| 기능 | Free | Pro |
|---------|:----:|:---:|
| 듀얼 패널 레이아웃 | Yes | Yes |
| 기본 검색 및 필터 | Yes | Yes |
| FTP, FTPS, SFTP (비밀번호 또는 SSH 키) | Yes | Yes |
| ZIP 읽기 (아카이브 탐색) | Yes | Yes |
| 아카이브 만들기 (압축…) | Yes | Yes |
| 북마크 | Yes | Yes |
| Command Palette | Yes | Yes |
| 인라인 터미널 ¹ | Yes | Yes |
| 파일 히스토리 | Yes | Yes |
| 체크섬 검증 | Yes | Yes |
| 파일 권한 편집기 | Yes | Yes |
| Git 상태 배지 ¹ | Yes | Yes |

¹ 직접 다운로드 판에만 있습니다. Mac App Store 판에는 포함되지 않습니다.

### 고급 도구 (Pro 전용)

| 기능 | Free | Pro |
|---------|:----:|:---:|
| WebDAV, SMB 연결 | - | Yes |
| 모든 클라우드 제공자 (직접 다운로드: Google Drive, Dropbox, OneDrive, S3, B2, GCS, Azure Blob · App Store: S3, B2, GCS, Azure Blob) | - | Yes |
| Multi Rename | - | Yes |
| Directory Diff | - | Yes |
| Folder Sync | - | Yes |
| 아카이브 쓰기 (기존 아카이브 안에서 복사, 이동, 삭제, 이름 변경) | - | Yes |
| 클립보드 히스토리 | - | Yes |
| Smart Folder (파일 카트) | - | Yes |
| 자동화 엔진 ¹ | - | Yes |
| App Uninstaller | - | Yes |
| 폴더 리포트 | - | Yes |
| Media Converter & Audio Converter ¹ | - | Yes |
| EXIF / 메타데이터 편집기 | - | Yes |
| PDF Tools (병합/분할) | - | Yes |
| Docker Explorer ¹ | - | Yes |
| Process File Map ¹ | - | Yes |
| Port / Socket Viewer ¹ | - | Yes |
| 콘텐츠 검색 (파일 내용) | - | Yes |
| Folder Heatmap | - | Yes |
| Large File Finder | - | Yes |
| 공간 확보 (Reclaim Space) | - | Yes |
| File X-Ray | - | Yes |
| File Monitor | - | Yes |
| File Split/Merge | - | Yes |
| 일괄 확장자 변경 | - | Yes |
| 텍스트 도구 | - | Yes |
| Diff Heatmap | - | Yes |
| SSH Tunnel Manager ¹ | - | Yes |
| Git Panel (완전판) ¹ | - | Yes |
| Log Viewer | - | Yes |
| Macro Recorder | - | Yes |
| 워크스페이스 레이아웃 | - | Yes |
| Hex Editor | - | Yes |
| 3-Way Merge | - | Yes |
| 예약 작업 ¹ | - | Yes |
| 증분 백업 | - | Yes |
| 정규식 리네임 | - | Yes |
| 자막 미리보기 | - | Yes |

### AI 기능 (Pro 전용)

| 기능 | Free | Pro |
|---------|:----:|:---:|
| 시맨틱 검색 | - | Yes |
| AI 자동 분류 | - | Yes |
| AI 리네임 | - | Yes |
| 중복 파일 탐지 | - | Yes |
| 스마트 태깅 (NLP) | - | Yes |
| 자연어 명령 | - | Yes |
| 파일 요약 | - | Yes |
| 강화된 중복 탐지 | - | Yes |
| 정리 추천 | - | Yes |
| [오토파일럿](Auto-Pilot-ko) (다운로드 정리) | - | Yes |

---

## 14일 무료 체험

신규 사용자에게는 모든 Pro 기능을 사용할 수 있는 **14일 무료 체험**이 제공됩니다.

- Unifyl을 처음 실행하면 체험이 자동으로 시작됩니다 — 따로 시작할 것이 없습니다
- 체험 기간 동안 모든 Pro 기능이 완전히 작동합니다
- 신용카드 또는 회원가입이 필요하지 않습니다
- 하단 배너에 남은 일수("PRO 체험판: N일 남음")와 **지금 구매** 링크가 표시되고, 업그레이드 시트에도 "Free trial active · N days remaining"이 표시됩니다
- 체험이 끝나면 Pro 기능을 사용할 때 기능 대신 업그레이드 시트가 열립니다

**체험 저장 위치:** 첫 실행 타임스탬프는 **macOS Keychain**에 저장됩니다(UserDefaults에도 사본이 있지만 대체용으로만 쓰임). 따라서 환경설정을 삭제해도 체험이 리셋되지 않습니다.

**만료 래칫:** 체험이 만료되면 영구적인 만료 플래그가 Keychain에 기록됩니다. 시스템 시계를 과거로 되돌리더라도 이 플래그가 체험 재활성화를 막습니다. (첫 실행으로부터 약 1년을 넘는 비정상적인 시계로 한 번 실행된 경우는 체험 만료가 아니라 시계 고장으로 취급합니다.)

체험 상태는 `UpgradeSheet`와 `UpgradeNudgeBanner` 뷰가 표시합니다.

---

## Pro 구매

Unifyl Pro는 **$24.99 일회성 구매**로 제공됩니다 (구독 없음).

1. **Unifyl ▸ Unifyl Pro…**를 선택하거나 아무 업그레이드 안내를 클릭합니다
2. **Pro 구입 — $24.99 일회성**을 클릭합니다. `CheckoutWebView`가 앱 안의 시트에서 LemonSqueezy 결제 페이지를 엽니다
3. LemonSqueezy의 안전한 결제 프로세서를 통해 결제를 완료합니다
4. 이메일로 라이선스 키를 받습니다
5. Unifyl에 키를 입력하여 활성화합니다 (결제가 주문 확인 페이지에 도달하면 라이선스 키 입력 시트가 자동으로 열립니다)

결제는 [LemonSqueezy](https://lemonsqueezy.com)가 처리하며, 다음 사항을 담당합니다.
- 신용카드 결제 처리
- VAT/판매세 계산
- 청구서 및 영수증 발급
- 환불 처리

---

## Mac App Store에서 Pro 구매

1.4.0부터 Pro를 소유하는 경로가 두 개이며, 어느 쪽이든 동일한 기능을 엽니다.
App Store 판은 라이선스 키 대신 앱 내 구매를 씁니다.

| | 직접 다운로드 | Mac App Store |
|---|---|---|
| 가격 | $24.99 1회 | 1회. App Store가 여러분 지역의 Apple 가격을 표시 |
| 방식 | LemonSqueezy 결제 후 이메일로 라이선스 키 | 비소모성 앱 내 구매 |
| 활성화 | 키를 한 번 입력 | 입력할 것 없음 — 소유권이 Apple 계정에 있음 |
| 가족 공유 | 불가 | 가능 |
| 두 번째 Mac | 같은 키, 최대 3대 활성화 | 같은 Apple 계정으로 로그인 |

**구매하기:** **Unifyl ▸ Unifyl Pro…** (1.6.2에서 추가 — 잠긴 기능을 먼저
건드리지 않고도 시트에 갈 수 있습니다) 또는 아무 업그레이드 안내에서. App
Store 빌드에서는 버튼이 여러분 지역의 Apple 가격을 표시하고 바로 시스템
구매 시트로 넘어갑니다.

**구매 복원**은 같은 시트에 있으며 "다른 Mac에서 이미 샀다"를 처리합니다.
추측하게 두지 않고 실제로 무슨 일이 있었는지 알려줍니다 — 복원됨, 이 Apple
계정에 구매 내역 없음, 또는 실제 사유가 담긴 App Store 동기화 실패. 가족
관리자의 승인을 기다리는 구매 요청(Ask to Buy)은 그 사실을 알리고 승인되면
스스로 활성화됩니다.

1.4.0 이전에 구매한 라이선스는 그대로 작동합니다 — 새 빌드를 실행할 때
키체인에서 복원되고 여러분이 할 일은 없습니다.

> **두 에디션은 별개의 앱입니다.** App Store 빌드는 샌드박스이며 샌드박스가
> 금지하는 것을 제외합니다 — Git 패널과 Git 상태 배지, Docker, 터미널, SSH
> 터널, 미디어 변환, Process Map, Port Viewer, 자동화 엔진과 예약 작업,
> Google Drive / Dropbox / OneDrive 연결, 플러그인, Sparkle 자동 업데이트.
> 결제 화면도 그것들을 광고하지 않습니다. App Store 빌드에는 라이선스 키 입력란이
> 없고 직접 다운로드 빌드에는 앱 내 구매가 없으므로, 한쪽 채널에서 Pro를 사도
> 다른 채널의 앱이 열리지는 않습니다.

---

## 라이선스 활성화

### 라이선스 키 입력

1. **Unifyl ▸ Unifyl Pro…**를 선택하거나(또는 업그레이드 안내를 클릭) **라이선스 키가 있으신가요?**를 클릭합니다
2. 텍스트 필드가 있는 `LicenseActivationSheet`(**라이선스 키 입력**)가 나타납니다
3. 라이선스 키를 붙여넣거나 입력합니다
4. **활성화**를 클릭합니다 (또는 Return)
5. Unifyl이 LemonSqueezy API에 접속해 키를 검증하고 활성화합니다
6. 성공 시 Pro 기능이 즉시 잠금 해제됩니다

직접 다운로드 판 기준입니다. App Store 판은 대신 앱 내 구매를 씁니다.

### LemonSqueezy API 연동

모든 라이선스 API 통신은 `LemonSqueezyClient`가 처리합니다.

**활성화** (`activate`):
1. 라이선스 키와 인스턴스 이름 (`Host.current().localizedName`에서 가져온 Mac 이름)을 LemonSqueezy 활성화 엔드포인트로 전송
2. API가 키를 검증하고 활성화 인스턴스를 생성
3. 티어 (Pro)와 인스턴스 ID를 반환
4. 인스턴스 ID는 향후 검증을 위해 저장됩니다

**검증** (`validate`):
1. 라이선스 키와 인스턴스 ID를 검증 엔드포인트로 전송
2. API가 라이선스가 여전히 유효함을 확인
3. 현재 티어를 반환
4. 앱 실행 시마다 호출되어 라이선스를 확인합니다

**응답 처리**:
- 성공 응답은 타입이 지정된 응답 구조체로 디코딩됩니다
- 오류 코드는 명확한 오류 메시지를 위해 `LemonSqueezyError` 케이스로 매핑됩니다

### Keychain 저장

라이선스 데이터는 `KeychainService`를 통해 macOS Keychain에 안전하게 저장됩니다.

| 키 | 값 |
|-----|-------|
| `unifyl.license.key` | 라이선스 키 문자열 |
| `unifyl.license.tier` | 활성화된 티어 ("pro") |
| `unifyl.license.lastValidated` | 마지막 성공 검증의 타임스탬프 |
| `unifyl.license.instanceId` | LemonSqueezy 활성화 인스턴스 ID |
| `unifyl.license.maxObservedDate` | 지금까지 본 가장 늦은 시각. 시스템 시계를 과거로 돌린 것을 감지하는 데 사용 |

Keychain 사용으로 보장되는 사항:
- 라이선스 데이터는 앱 재설치 후에도 유지됩니다 (Keychain 항목이 보존되는 한)
- 자격 증명은 macOS에 의해 저장 시 암호화됩니다
- 다른 애플리케이션은 라이선스 데이터를 읽을 수 없습니다

---

## 활성화 제한

각 라이선스 키는 최대 **3대의 기기**에서 활성화를 지원합니다.

- 각 Mac은 하나의 활성화로 계산됩니다 (고유한 인스턴스 ID로 식별)
- 제한에 도달하면 추가 활성화는 다음 오류와 함께 거부됩니다: "이미 3대에서 사용 중입니다. 기존 기기를 먼저 해제하세요."
- 활성화 하나를 해제하면 슬롯이 하나 비워집니다 ([비활성화](#비활성화) 참조)

`LemonSqueezyError.activationLimitReached` 케이스가 이 시나리오를 명확한 오류 메시지로 처리합니다.

---

## 비활성화

Unifyl 1.8.0에는 **앱 안에 비활성화 버튼이 없습니다** — 설정에 라이선스 탭도 없습니다. 3대가 모두 사용 중일 때 Pro를 새 Mac으로 옮기려면 주문 ID(영수증 이메일에 있음)와 함께 지원에 문의해 기존 활성화 해제를 요청하세요.

Unifyl이 스스로 라이선스를 내려놓는 경우 — 서버가 키를 유효하지 않다고 거부했거나 오프라인 유예 기간이 끝난 경우 — 로컬 라이선스 데이터를 Keychain에서 지우고 앱이 Free 티어로 돌아갑니다.

---

## 오프라인 유예 기간

Unifyl은 실행 시마다 LemonSqueezy 서버로 라이선스를 검증합니다. 서버에 접근할 수 없을 때의 동작:

| 시나리오 | 동작 |
|----------|----------|
| **30일 유예 기간 내** | Pro 기능이 활성 상태로 유지됩니다. 마지막 검증 타임스탬프가 30일 윈도우와 대조됩니다. |
| **30일 유예 기간 경과** | 온라인 검증에 성공할 때까지 Pro 기능이 잠깁니다. |
| **일시적 네트워크 오류** | 유예 기간이 적용됩니다. 타임아웃, DNS 실패, 서버 오류를 포함합니다. |
| **유효하지 않은 키 응답** | 즉시 권한 회수. 서버가 키를 명확히 거부한 경우입니다. |

`LicenseManager.applyGracePeriodFallback()` 메서드가 유예 기간 로직을 처리합니다.

1. Keychain에서 `lastValidated` 타임스탬프를 읽습니다
2. 마지막 성공 검증으로부터 30일 이내이면 Pro 티어를 유지합니다
3. 30일이 지났다면 로컬에서 Pro 티어를 회수합니다

30일은 거꾸로 가지 않는 시계(`maxObservedDate`) 기준으로 재므로, 시스템 시계를 과거로 돌려도 기간이 늘어나지 않습니다.

이를 통해 비행 중, 연결이 좋지 않은 지역, 또는 LemonSqueezy 서버가 일시적으로 중단된 경우에도 Unifyl Pro를 사용할 수 있습니다.

---

## Pro 상태 표시

- **Pro가 없으면** 툴바의 Unifyl 이름 옆에 작은 **무료** 칩이 표시되고, Pro 기능 메뉴 항목에는 주황색 **PRO** 태그가 붙습니다. Pro가 활성화되면 둘 다 사라집니다.
- **Pro가 활성화되면** About 윈도우 제목이 "Unifyl Pro"가 되고, **Unifyl ▸ Unifyl Pro…**가 구매 옵션 대신 "Unifyl Pro가 활성화되어 있습니다"를 보여 줍니다.

---

## 기능 게이트 시스템

기능 게이팅 시스템은 다음 두 가지 핵심 타입을 통해 구현됩니다.

### `AppTier` Enum

```
AppTier
├── .basic  (Free)
└── .pro    (Pro - $24.99)
```

`AppTier.current` 정적 프로퍼티는 `LicenseManager.shared.currentTier`로부터 런타임 티어를 해결하며, LemonSqueezy 라이선스나 App Store 구매 중 어느 하나라도 Pro면 Pro입니다.

### `Feature` Enum

Unifyl의 모든 기능은 필요한 티어와 함께 `Feature` enum에 선언됩니다.

**Free 기능** (11개): `dualPane`, `basicSearch`, `ftpSftp`, `zipRead`, `bookmarks`, `commandPalette`, `inlineTerminal`, `fileHistory`, `checksum`, `filePermissions`, `gitStatus`

**Pro 기능** (53개): 모든 고급 도구와 AI 기능을 포함한 그 외 모든 기능.

`FeatureGateManager.isUnlocked(_:)`는 `Feature.requiredTier`를 활성 티어(라이선스 티어, 체험 중에는 Pro로 상향)와 비교합니다.
- 활성 티어가 필요한 티어 이상이면 기능에 접근할 수 있습니다
- 그렇지 않으면 `requestUpgrade(for:)`가 기능 이름을 제목으로 한 업그레이드 시트를 엽니다 ("다중 이름 변경은(는) Unifyl Pro 기능이에요")
- App Store 판에서 그 판이 실행할 수 없는 기능은 구매 안내 대신 설명("…은(는) Mac App Store 버전에서 사용할 수 없습니다")을 보여 줍니다

### 게이트가 적용된 진입점

기능 게이트는 Pro 기능으로 들어가는 모든 진입점에 적용됩니다.

| 진입점 | 적용 범위 |
|-------------|----------|
| **메뉴 바** | Pro 항목에 PRO 태그가 붙고, 실행 전에 티어를 확인 |
| **Command Palette** | Pro 명령은 실행 대신 업그레이드 시트를 표시 |
| **우클릭 컨텍스트 메뉴** | Pro 액션(예: 스마트 폴더에 추가)이 티어를 확인 |
| **키보드 단축키** | 예: Ctrl+S (Add to Smart Folder Cart), Ctrl+H (Clipboard History)가 티어 확인 |
| **서버에 연결** | Pro 프로토콜을 고르면 양식을 채우기 전에 업그레이드 시트가 뜨고, 연결할 때 다시 확인 |
| **아카이브** | 기존 아카이브 안의 편집(아카이브에 파일을 드롭하는 것 포함)은 한 지점에서 티어를 확인 |

---

## 문제 해결

### "올바르지 않은 라이선스 키입니다."

- 키에 오타가 없는지 다시 확인하세요 (오류 방지를 위해 이메일에서 복사·붙여넣기 권장)
- 앞뒤 공백은 자동으로 제거됩니다
- 구매했으나 키를 받지 못한 경우 스팸함을 확인하거나 LemonSqueezy 주문 페이지를 통해 지원에 문의하세요

### "이미 3대에서 사용 중입니다"

- 3대의 기기 활성화 제한에 도달했습니다
- 앱 안에 비활성화 버튼이 없으므로, 주문 ID와 함께 지원에 문의해 더 이상 쓰지 않는 활성화를 해제해 달라고 요청하세요

### 오프라인 검증 실패

- Unifyl은 마지막 성공 검증 이후 30일의 유예 기간을 허용합니다
- 30일 이상 오프라인 상태였다면 인터넷에 연결하고 Unifyl을 실행하여 재검증하세요
- 네트워크가 `api.lemonsqueezy.com`으로의 연결을 차단하고 있지 않은지 확인하세요
- 회사 방화벽 또는 VPN 뒤에 있다면 LemonSqueezy로의 HTTPS 트래픽이 허용되었는지 확인하세요

### 업데이트 후 Pro 기능이 잠김

- 인터넷에 연결된 상태에서 앱을 실행하여 자동 검증을 트리거하세요
- 문제가 지속되면 **Unifyl ▸ Unifyl Pro… ▸ 라이선스 키가 있으신가요?**에서 같은 키를 다시 입력하세요
- (예: macOS 재설치 후) Keychain이 리셋되지 않았는지 확인하세요

### macOS 재설치 후 라이선스 데이터 손실

- Keychain이 마이그레이션되지 않았다면 라이선스 데이터가 손실되었을 수 있습니다
- **Unifyl ▸ Unifyl Pro… ▸ 라이선스 키가 있으신가요?**에서 라이선스 키를 다시 입력하세요
- 이는 3개의 활성화 슬롯 중 하나를 사용합니다 (필요하면 지원에 문의해 기존 활성화를 해제)
- 라이선스 키 자체는 항상 구매 확인 이메일에서 확인할 수 있습니다

### 환불 정책

- 환불 요청은 LemonSqueezy의 환불 정책에 따라 처리됩니다
- 주문 확인 페이지 또는 영수증 이메일을 통해 지원에 문의하세요
