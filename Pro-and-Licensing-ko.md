# Pro 및 라이선스

Unifyl은 **Free**와 **Pro** 두 가지 티어로 제공됩니다. Free 티어는 핵심적인 파일 관리 기능을 제공하고, Pro는 AI, 개발자 도구, 미디어 도구 등 모든 고급 기능을 잠금 해제합니다. 본 페이지에서는 기능 비교, 구매, 활성화, 라이선스 관리를 다룹니다.

---

## 목차

1. [Free vs Pro 기능 비교](#free-vs-pro-기능-비교)
2. [14일 무료 체험](#14일-무료-체험)
3. [Pro 구매](#pro-구매)
4. [Mac App Store에서 Pro 구매](#mac-app-store에서-pro-구매)
4. [라이선스 활성화](#라이선스-활성화)
   - [라이선스 키 입력](#라이선스-키-입력)
   - [LemonSqueezy API 연동](#lemonsqueezy-api-연동)
   - [Keychain 저장](#keychain-저장)
5. [활성화 제한](#활성화-제한)
6. [비활성화](#비활성화)
7. [오프라인 유예 기간](#오프라인-유예-기간)
8. [Pro 타이틀바 표시](#pro-타이틀바-표시)
9. [기능 게이트 시스템](#기능-게이트-시스템)
10. [문제 해결](#문제-해결)

---

## Free vs Pro 기능 비교

### 핵심 파일 관리

| 기능 | Free | Pro |
|---------|:----:|:---:|
| 싱글/듀얼 패인 레이아웃 | Yes | Yes |
| 기본 검색 및 필터 | Yes | Yes |
| FTP/SFTP (기본) | Yes | Yes |
| ZIP 읽기 (아카이브 탐색) | Yes | Yes |
| 북마크 | Yes | Yes |
| Command Palette | Yes | Yes |
| 인라인 터미널 | Yes | Yes |
| 파일 히스토리 | Yes | Yes |
| 체크섬 검증 | Yes | Yes |
| 파일 권한 편집기 | Yes | Yes |
| Git 상태 배지 | Yes | Yes |

### 고급 도구 (Pro 전용)

| 기능 | Free | Pro |
|---------|:----:|:---:|
| 모든 원격 프로토콜 (FTPS, WebDAV, SMB, AFP, NFS) | - | Yes |
| 모든 클라우드 제공자 (Google Drive, Dropbox, OneDrive, S3, B2, GCS, Azure) | - | Yes |
| Multi Rename | - | Yes |
| Directory Diff | - | Yes |
| Folder Sync | - | Yes |
| 아카이브 쓰기 (ZIP, 7z, TAR 생성) | - | Yes |
| 클립보드 히스토리 | - | Yes |
| Smart Folder (파일 카트) | - | Yes |
| 자동화 엔진 | - | Yes |
| App Uninstaller | - | Yes |
| 폴더 리포트 | - | Yes |
| Media Converter & Audio Converter | - | Yes |
| EXIF Batch Editor | - | Yes |
| PDF Tools (병합/분할) | - | Yes |
| Docker Explorer | - | Yes |
| Process File Map | - | Yes |
| Port / Socket Viewer | - | Yes |
| 콘텐츠 검색 (파일 내용) | - | Yes |
| Folder Heatmap | - | Yes |
| Large File Finder | - | Yes |
| File X-Ray | - | Yes |
| File Monitor | - | Yes |
| File Split/Merge | - | Yes |
| 일괄 확장자 변경 | - | Yes |
| 텍스트 도구 | - | Yes |
| Diff Heatmap | - | Yes |
| SSH Tunnel Manager | - | Yes |
| Git Panel (완전판) | - | Yes |
| Log Viewer | - | Yes |
| Macro Recorder | - | Yes |
| 워크스페이스 레이아웃 | - | Yes |
| Hex Editor | - | Yes |
| 3-Way Merge | - | Yes |
| 예약 작업 | - | Yes |
| 증분 백업 | - | Yes |
| 정규식 리네임 | - | Yes |
| 자막 미리보기 | - | Yes |

### AI 기능 (Pro 전용)

| 기능 | Free | Pro |
|---------|:----:|:---:|
| 시맨틱 검색 | - | Yes |
| AI 자동 분류 | - | Yes |
| AI 리네임 | - | Yes |
| 중복 인텔리전스 (AI) | - | Yes |
| 스마트 태깅 (NLP) | - | Yes |
| 자연어 명령 | - | Yes |
| 파일 요약 | - | Yes |
| 강화된 중복 탐지 | - | Yes |
| 정리 추천 | - | Yes |

---

## 14일 무료 체험

신규 사용자에게는 모든 Pro 기능을 사용할 수 있는 **14일 무료 체험**이 제공됩니다.

- Unifyl을 처음 실행할 때 체험이 시작됩니다
- 체험 기간 동안 모든 Pro 기능이 완전히 작동합니다
- 신용카드 또는 회원가입이 필요하지 않습니다
- 체험 만료가 가까워지면 업그레이드 안내 배너가 표시됩니다
- 체험이 만료되면 Pro 기능에 기능 잠금 오버레이가 표시됩니다

**체험 저장 위치:** 체험 시작 타임스탬프는 UserDefaults가 아닌 **macOS Keychain**에 저장되어 변조에 강합니다. 사용자가 환경설정을 삭제하더라도 체험을 리셋할 수 없습니다.

**만료 래칫:** 체험이 만료되면 영구적인 `trialExpired` 플래그가 Keychain에 기록됩니다. 시스템 시계를 과거로 되돌리더라도 만료 플래그가 체험 재활성화를 막습니다. 이 래칫 메커니즘은 시계 조작을 통한 14일 체험 연장을 차단합니다.

체험 관련 UI 프롬프트는 `UpgradeSheet`와 `UpgradeNudgeBanner` 뷰가 처리합니다.

---

## Pro 구매

Unifyl Pro는 **$39.99 일회성 구매**로 제공됩니다 (구독 없음).

1. 업그레이드 안내를 클릭하거나 구매 옵션으로 이동합니다
2. `CheckoutWebView`가 임베디드 WebView로 LemonSqueezy 결제 페이지를 엽니다
3. LemonSqueezy의 안전한 결제 프로세서를 통해 결제를 완료합니다
4. 이메일로 라이선스 키를 받습니다
5. Unifyl에 키를 입력하여 활성화합니다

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
| 가격 | $39.99 1회 | $39.99 1회 (Apple의 지역별 현지 가격) |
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

LemonSqueezy 라이선스와 App Store 구매를 **둘 다** 가진 경우 Pro로 해석되는
쪽이 이기며, 둘이 충돌하는 일은 없습니다. 1.4.0 이전에 구매한 라이선스는
그대로 작동합니다 — 새 빌드 첫 실행 때 키체인에서 복원되고 여러분이 할 일은
없습니다.

> **두 에디션은 별개의 앱입니다.** App Store 빌드는 샌드박스이며 샌드박스가
> 금지하는 것을 제외합니다 — Git 패널, Docker, ffmpeg 기반 미디어 변환,
> Sparkle 자동 업데이트. 결제 화면도 그것들을 광고하지 않습니다. 한쪽 채널에서
> Pro를 사도 다른 채널의 앱이 열리지는 않습니다.

---

## 라이선스 활성화

### 라이선스 키 입력

1. **Settings**로 이동하거나 업그레이드 안내를 클릭합니다
2. 텍스트 필드가 있는 `LicenseActivationSheet`가 나타납니다
3. 라이선스 키를 붙여넣거나 입력합니다
4. **Activate**를 클릭합니다
5. Unifyl이 LemonSqueezy API에 접속해 키를 검증하고 활성화합니다
6. 성공 시 Pro 기능이 즉시 잠금 해제됩니다

### LemonSqueezy API 연동

모든 라이선스 API 통신은 `LemonSqueezyClient`가 처리합니다.

**활성화** (`activate`):
1. 라이선스 키와 인스턴스 이름 (`Host.current().localizedName`에서 가져온 Mac 이름)을 LemonSqueezy 활성화 엔드포인트로 전송
2. API가 키를 검증하고 활성화 인스턴스를 생성
3. 티어 (Pro), 인스턴스 ID, 활성화 상태를 반환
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

Keychain 사용으로 보장되는 사항:
- 라이선스 데이터는 앱 재설치 후에도 유지됩니다 (Keychain 항목이 보존되는 한)
- 자격 증명은 macOS에 의해 저장 시 암호화됩니다
- 다른 애플리케이션은 라이선스 데이터를 읽을 수 없습니다

---

## 활성화 제한

각 라이선스 키는 최대 **3대의 기기**에서 활성화를 지원합니다.

- 각 Mac은 하나의 활성화로 계산됩니다 (고유한 인스턴스 ID로 식별)
- 제한에 도달하면 추가 활성화는 다음 오류와 함께 거부됩니다: "Already in use on 3 devices. Please deactivate an existing device first."
- 기기를 비활성화하면 활성화 슬롯이 하나 비워집니다

`LemonSqueezyError.activationLimitReached` 케이스가 이 시나리오를 명확한 오류 메시지로 처리합니다.

---

## 비활성화

특정 기기에서 Unifyl Pro를 비활성화하려면:

1. Settings > License로 이동합니다
2. **Deactivate**를 클릭합니다
3. `LicenseManager`가 저장된 키와 인스턴스 ID로 `LemonSqueezyClient.deactivate`를 호출합니다
4. API가 활성화 슬롯을 해제합니다
5. 로컬 라이선스 데이터가 Keychain에서 삭제됩니다
6. 앱이 Free 티어로 돌아갑니다

다음과 같은 경우에 유용합니다.
- 새 Mac으로 이동
- 활성화 제한 도달
- Mac을 판매하거나 양도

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

이를 통해 비행 중, 연결이 좋지 않은 지역, 또는 LemonSqueezy 서버가 일시적으로 중단된 경우에도 Unifyl Pro를 사용할 수 있습니다.

---

## Pro 타이틀바 표시

Unifyl Pro가 활성화되면 활성 라이선스 상태를 확인할 수 있도록 앱 타이틀에 "Unifyl Pro"가 포함됩니다. 다음 위치에서 확인할 수 있습니다.

- 메인 윈도우 타이틀바
- About 다이얼로그
- Settings 윈도우

---

## 기능 게이트 시스템

기능 게이팅 시스템은 다음 두 가지 핵심 타입을 통해 구현됩니다.

### `AppTier` Enum

```
AppTier
├── .basic  (Free)
└── .pro    (Pro - $39.99)
```

`AppTier.current` 정적 프로퍼티는 `LicenseManager.shared.currentTier`로부터 런타임 티어를 해결합니다.

### `Feature` Enum

Unifyl의 모든 기능은 필요한 티어와 함께 `Feature` enum에 선언됩니다.

**Free 기능** (11개): `dualPane`, `basicSearch`, `ftpSftp`, `zipRead`, `bookmarks`, `commandPalette`, `inlineTerminal`, `fileHistory`, `checksum`, `filePermissions`, `gitStatus`

**Pro 기능** (40개 이상): 모든 고급 도구와 AI 기능을 포함한 그 외 모든 기능.

`FeatureGateManager`는 `Feature.requiredTier`를 `AppTier.current`와 대조합니다.
- 사용자의 티어가 필요한 티어 이상이면 기능에 접근할 수 있습니다
- 그렇지 않으면 업그레이드 안내와 함께 기능 뷰 위에 `FeatureLockedOverlay`가 표시됩니다

### 게이트가 적용된 진입점

기능 게이트는 Pro 기능으로 들어가는 **모든** 진입점에 적용됩니다.

| 진입점 | 적용 범위 |
|-------------|----------|
| **메뉴 바** | 9개 메뉴 모두 Pro 항목 실행 전에 게이트 |
| **Command Palette** | 47개 이상의 Pro 명령이 실행 대신 업그레이드 안내를 표시 |
| **우클릭 컨텍스트 메뉴** | 9개 Pro 액션 (Multi Rename, Smart Folder, Compress 등)에 게이트 |
| **키보드 단축키** | Ctrl+S (Smart Folder), Ctrl+H (Hex Editor), Ctrl+P (Process Map)이 티어 확인 |
| **Developer 메뉴** | Git Panel, Git History, Log Viewer는 Pro 필요 |

이로써 사용자가 어떤 방식으로 접근하더라도 Pro 기능에 게이트되지 않은 경로가 존재하지 않습니다.

---

## 문제 해결

### "Invalid license key"

- 키에 오타가 없는지 다시 확인하세요 (오류 방지를 위해 이메일에서 복사·붙여넣기 권장)
- 앞뒤에 공백이 없는지 확인하세요
- 키는 LemonSqueezy가 제공한 형식 (일반적으로 UUID와 유사한 문자열)이어야 합니다
- 구매했으나 키를 받지 못한 경우 스팸함을 확인하거나 LemonSqueezy 주문 페이지를 통해 지원에 문의하세요

### "Already in use on 3 devices"

- 3대의 기기 활성화 제한에 도달했습니다
- 더 이상 사용하지 않는 기기에서 Unifyl을 비활성화하세요:
  1. 해당 기기에서 Unifyl을 엽니다
  2. Settings > License로 이동
  3. Deactivate 클릭
- 기존 기기에 더 이상 접근할 수 없다면 주문 ID와 함께 지원에 문의하여 수동 비활성화를 요청하세요

### 오프라인 검증 실패

- Unifyl은 마지막 성공 검증 이후 30일의 유예 기간을 허용합니다
- 30일 이상 오프라인 상태였다면 인터넷에 연결하고 Unifyl을 실행하여 재검증하세요
- 네트워크가 `api.lemonsqueezy.com`으로의 연결을 차단하고 있지 않은지 확인하세요
- 회사 방화벽 또는 VPN 뒤에 있다면 LemonSqueezy로의 HTTPS 트래픽이 허용되었는지 확인하세요

### 업데이트 후 Pro 기능이 잠김

- 앱 업데이트 시 가끔 재검증이 필요할 수 있습니다
- 인터넷에 연결된 상태에서 앱을 실행하여 자동 검증을 트리거하세요
- 문제가 지속되면 동일한 키로 비활성화 후 재활성화를 시도하세요
- (예: macOS 재설치 후) Keychain이 리셋되지 않았는지 확인하세요

### macOS 재설치 후 라이선스 데이터 손실

- Keychain이 마이그레이션되지 않았다면 라이선스 데이터가 손실되었을 수 있습니다
- 단순히 Settings > License에 라이선스 키를 다시 입력하세요
- 이는 3개의 활성화 슬롯 중 하나를 사용합니다 (필요 시 기존 인스턴스를 비활성화)
- 라이선스 키 자체는 기기에 저장되지 않습니다 -- 항상 구매 확인 이메일에서 확인할 수 있습니다

### 환불 정책

- 환불 요청은 LemonSqueezy의 환불 정책에 따라 처리됩니다
- 주문 확인 페이지 또는 영수증 이메일을 통해 지원에 문의하세요
- 환불은 일반적으로 5-10 영업일 이내에 처리됩니다
