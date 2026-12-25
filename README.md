# 컨뎀드: 크리미널 오리진 한글패치

Xbox 360 · 한글화 **슬림쉐이디**

## 다운로드

| 사용 환경 | 다운로드 | 선택 기준 |
| --- | --- | --- |
| Xenia | **[v1.5 통합 검수판](https://github.com/slimshadykor-cmd/condemned-korean-patch-/releases/download/v1.5/Condemned_v1.5.zip)** | 보고서 읽기 대기와 최신 문구 수정 포함 |
| Xbox 360 실기 또는 기존 버전 이용자 | **[v1.3 이전 공개판](https://github.com/slimshadykor-cmd/condemned-korean-patch-/releases/download/v1.3/Condemned_v1.3.zip)** | 설치기에서 Xbox 360 실기용 또는 Xenia용 선택 |

[v1.5 릴리스 안내](https://github.com/slimshadykor-cmd/condemned-korean-patch-/releases/tag/v1.5) · [ZIP SHA-256](https://github.com/slimshadykor-cmd/condemned-korean-patch-/releases/download/v1.5/SHA256SUMS_v1.5.txt)

릴리스의 **Condemned_v1.5.zip**을 받으세요. GitHub가 자동으로 생성하는 Source code는 설치용이 아닙니다.

**v1.5는 Xenia용입니다.** 게임 실행 파일에 대기 기능을 통합했으므로 Xbox 360 실기 등 다른 환경에서는 실행되지 않을 수 있습니다. 별도의 Xenia 설정 파일이나 패치 TOML은 생성하지 않습니다.

**실기에서는 v1.3의 Xbox 360 실기용 옵션을 선택하세요.** 원본 실행 파일을 유지하거나 복원하며 도전 과제 설명은 영어로 나올 수 있습니다. 수정된 게임을 실행할 수 있는 환경이 필요합니다. 다른 에뮬레이터에서의 호환성은 확인되지 않았습니다.

두 버전 모두 지원 원본 ISO에 바로 적용할 수 있습니다. 이전 버전을 먼저 설치할 필요가 없습니다.

## v1.5 설치

1. 게임과 Xenia를 종료하고 ZIP 전체를 새 폴더에 풉니다.
2. 시험에 참여했다면 `patches`에서 컨뎀드 ReadWait Test2 및 Probe TOML만 폴더 밖으로 옮깁니다. 다른 패치는 그대로 두세요.
3. `RUN_PATCH.bat`를 실행하고 지원 ISO를 선택합니다.
4. 새 저장 위치를 지정합니다. 기본 파일명은 `Condemned_v1.5.iso`입니다. 원본은 유지되며 정상 완료 시 임시 파일은 자동으로 정리됩니다.
5. Xenia에서 새 ISO를 실행합니다. 콘솔 언어는 English 또는 Korean으로 설정하세요.

지원 입력은 확인된 원본 ISO와 Xenia용 v1.3, v1.3 Review, v1.4, v1.4 UI Test, v1.4 ReadTest2입니다. v1.3 실기용 ISO에서 전환할 때는 지원 원본을 사용하세요.

## v1.5 변경 사항

- 메인 메뉴에 **한글화: 슬림쉐이디  v1.5**를 표시하고 시작 안내에 원형 메뉴 아이콘을 추가했습니다.
- 로딩 보고서의 왼쪽 아래 중복 문구를 없앴습니다. 패드가 연결돼 있으면 보고서를 읽고 A 버튼을 눌렀다 놓아 진행합니다. 시험판의 15초 제한은 제거했습니다.
- A 안내가 먼저 나타날 수 있습니다. 패드가 약 9초간 감지되지 않거나 화면 요소를 찾지 못하면 자동으로 진행할 수 있습니다.
- 5장 통계의 ‘발차기’ 표기와 자막 가독성 수정을 포함했습니다. 근접 무기 도움말과 경찰 탈출 안내를 다듬고 목표 문구 10곳에서 줄바꿈을 조정했습니다.

설치 코어의 합성 ISO 시험 15건과 PowerPC 모의 입력 시험 7건을 통과했습니다. v1.5 통합판의 Windows 설치 화면과 실제 게임 플레이는 추가 검수 대상입니다.

[검수 기록](QA_v1.5.txt) · [압축 해제 후 파일별 SHA-256](SHA256SUMS_v1.5.txt)

---

## 이전 공개판 v1.3

[**v1.3 다운로드**](https://github.com/slimshadykor-cmd/condemned-korean-patch-/releases/download/v1.3/Condemned_v1.3.zip) · [릴리스 안내](https://github.com/slimshadykor-cmd/condemned-korean-patch-/releases/tag/v1.3) · [저장소 대체 다운로드](https://github.com/slimshadykor-cmd/condemned-korean-patch-/raw/refs/heads/main/Condemned_v1.3.zip)

### 설치

1. 아래의 **Condemned_v1.3.zip**을 받고 압축을 모두 풀어 주세요.
2. 게임과 Xenia를 종료하고 **RUN_PATCH.bat**을 실행해 주세요.
3. **Xenia용** 또는 **Xbox 360 실기용**을 고르고, 지원 원본 또는 기존 한글 ISO를 선택하세요.
4. 새 ISO를 저장할 위치를 선택하세요. Xenia용은 사용 중인 Xenia 폴더나 content 폴더도 선택해 주세요.
5. 완료 후 표시되는 ISO를 실행하세요. Xenia 콘솔 언어는 English 또는 Korean으로 설정해 주세요.

| 선택 | 적용 내용 | 기본 출력 파일명 |
|---|---|---|
| Xenia용 | 게임·도전 과제 한글화, 기존 프로필의 도전 과제 설명 갱신 | Condemned_Korean_v1.3_Xenia.iso |
| Xbox 360 실기용 | 게임 한글화, 원본 XEX 유지·복원 | Condemned_Korean_v1.3_Xbox360.iso |

실기용에서도 게임 저장과 도전 과제 획득 기능을 사용해요. 도전 과제 설명은 영어로 보일 수 있어요. 수정 게임을 실행할 수 있는 기존 실기 환경이 필요해요.

지원 원본, v1.1·v1.2·v1.3, MenuReview·1440pReview·복구본·ScaleProbe ISO를 인식해요. 이전 1440p 검수판에서도 v1.3으로 바로 올릴 수 있어요.

### v1.3 변경

- Xenia 시작 화면의 배경 여백을 보정했어요. 1×1·2×2에 같은 보정을 적용해요. 실기용은 원래 시작 화면 배치를 사용해요.
- 메인 메뉴 제작자 표기를 **한글화: 슬림쉐이디  v1.3**으로 맞추고 표시 크기와 영역을 조정했어요.
- 이전 검수판의 UI와 글꼴 저장 범위 겹침을 해결했어요.
- 버튼 그림 13종, 내장 UI 이미지 112개, 도전 과제 50개의 이미지 연결을 점검했어요. 사용자 ISO의 외부 이미지도 읽기 전용으로 검사할 수 있도록 `data\icon_check\CHECK_ICONS.bat`을 포함했어요.

### 검수 기록

**여러 플레이어의 엔딩 도달 제보를 근거로 한글화 완주 검수를 완료로 기록했어요.** 이후 변경은 기존 기능에 미치는 영향을 중심으로 검수해요.

v1.3은 실제 게임 자료를 넣은 합성 ISO로 업그레이드와 환경 전환을 18회 시험했어요. 같은 환경의 v1.2와 게임 실행 파일 전체, 기존 버튼 이미지·글꼴·본문이 일치하는지 확인했어요. 상세 결과는 ZIP의 `data\QA\QA_KR.txt`에 있어요.

v1.3 자체의 전체 실플레이와 Windows 선택창, 실기 구동은 별도 확인 대상이에요. 엔딩 도달 제보에 사용된 버전과 기기는 확인되지 않았어요. Xenia 2×2 시작 배경은 앞서 사용자 화면에서 확인한 배치를 사용해요.

### 파일 확인

ZIP 크기는 **4,357,092바이트**예요.

```text
1feb270f407c0b6a636f5a8f64ec14458eeb9b1faf187cf35b924439a82d3402  Condemned_v1.3.zip
```

설치기가 생성한 ISO의 전체 SHA-256은 완료 화면에 표시해요.

한글화 슬림쉐이디

### 이전 버전

- [v1.2 릴리스](https://github.com/slimshadykor-cmd/condemned-korean-patch-/releases/tag/v1.2)
- [v1.1 릴리스](https://github.com/slimshadykor-cmd/condemned-korean-patch-/releases/tag/v1.1)

