# 컨뎀드 크리미널 오리진 Xbox 360 한글패치 v1.3

[**v1.3 다운로드**](https://github.com/slimshadykor-cmd/condemned-korean-patch-/releases/download/v1.3/Condemned_v1.3.zip) · [릴리스 안내](https://github.com/slimshadykor-cmd/condemned-korean-patch-/releases/tag/v1.3) · [저장소 대체 다운로드](https://github.com/slimshadykor-cmd/condemned-korean-patch-/raw/refs/heads/main/Condemned_v1.3.zip)

## 설치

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

## v1.3 변경

- Xenia 시작 화면의 배경 여백을 보정했어요. 1×1·2×2에 같은 보정을 적용해요. 실기용은 원래 시작 화면 배치를 사용해요.
- 메인 메뉴 제작자 표기를 **한글화: 슬림쉐이디  v1.3**으로 맞추고 표시 크기와 영역을 조정했어요.
- 이전 검수판의 UI와 글꼴 저장 범위 겹침을 해결했어요.
- 버튼 그림 13종, 내장 UI 이미지 112개, 도전 과제 50개의 이미지 연결을 점검했어요. 사용자 ISO의 외부 이미지도 읽기 전용으로 검사할 수 있도록 `data\icon_check\CHECK_ICONS.bat`을 포함했어요.

## 검수 기록

**여러 플레이어의 엔딩 도달 제보를 근거로 한글화 완주 검수를 완료로 기록했어요.** 이후 변경은 기존 기능에 미치는 영향을 중심으로 검수해요.

v1.3은 실제 게임 자료를 넣은 합성 ISO로 업그레이드와 환경 전환을 18회 시험했어요. 같은 환경의 v1.2와 게임 실행 파일 전체, 기존 버튼 이미지·글꼴·본문이 일치하는지 확인했어요. 상세 결과는 ZIP의 `data\QA\QA_KR.txt`에 있어요.

v1.3 자체의 전체 실플레이와 Windows 선택창, 실기 구동은 별도 확인 대상이에요. 엔딩 도달 제보에 사용된 버전과 기기는 확인되지 않았어요. Xenia 2×2 시작 배경은 앞서 사용자 화면에서 확인한 배치를 사용해요.

## 파일 확인

ZIP 크기는 **4,357,092바이트**예요.

```text
1feb270f407c0b6a636f5a8f64ec14458eeb9b1faf187cf35b924439a82d3402  Condemned_v1.3.zip
```

설치기가 생성한 ISO의 전체 SHA-256은 완료 화면에 표시해요.

한글화 슬림쉐이디

## 이전 버전

- [v1.2 릴리스](https://github.com/slimshadykor-cmd/condemned-korean-patch-/releases/tag/v1.2)
- [v1.1 릴리스](https://github.com/slimshadykor-cmd/condemned-korean-patch-/releases/tag/v1.1)

