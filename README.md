# my_inapp_claude

> **인앱(WebView 기반 하이브리드) 개발에 특화된 Claude Code 플러그인 마켓플레이스.**
> [`my_claude`](https://github.com/Jungbam/my_claude)의 `bams-plugin` 조직도 구조를 그대로 계승하면서, iOS/Android 호환성, WebView 네이티브 브리지, 모바일 성능/UX를 전담하는 에이전트 5종을 추가했다.

---

## 무엇이 다른가

이 저장소는 [Jungbam/my_claude](https://github.com/Jungbam/my_claude)에서 분기된 인앱 전용 사본이다.
일반 웹/백엔드 개발용 부서 구조(기획·개발·평가·QA·디자인 27개 에이전트)는 그대로 두고, 인앱 작업에서 반복 발생하는 검증·설계 영역을 별도 부서로 추가했다.

### 추가된 인앱 특화 부서

| 에이전트 | 역할 요약 |
|---|---|
| `ios-compatibility-checker` | WKWebView/Safari 버전별 API·iOS quirk·정책(IAP, ATS) 점검 |
| `android-compatibility-checker` | Android System WebView·OEM(Samsung Internet, MIUI 등)·권한·딥링크 점검 |
| `webview-bridge-engineer` | JS↔iOS/Android 양방향 메시지 프로토콜 설계·계약 버전 관리·보안 강화 |
| `mobile-performance-analyzer` | 번들·렌더·메모리·네트워크·체감 성능, 저사양 단말 기준선 분석 |
| `mobile-ux-reviewer` | 터치 타겟·safe area·가상 키보드·제스처·한국 컨텍스트(인증/결제) 검증 |

기존 27개 에이전트는 [my_claude](https://github.com/Jungbam/my_claude) 참고.

---

## 설치

```bash
# 마켓플레이스로 추가
/plugin marketplace add Jungbam/my_inapp_claude

# 플러그인 활성화
/plugin install bams-plugin@my-inapp-claude
```

또는 로컬 개발 모드로 사용하려면:

```bash
git clone git@github.com:Jungbam/my_inapp_claude.git ~/Documents/ezar/inapp/my_inapp_claude
~/Documents/ezar/inapp/my_inapp_claude/init.sh
```

`init.sh`는 my_claude에서 계승한 마이그레이션 부트스트랩 스크립트로, 마켓플레이스 symlink·hook 실행권한·stale 절대경로를 자동 보정한다.

---

## 사용 시나리오

### iOS/Android 동시 호환성 점검

```
사용자: "이 PR의 변경사항을 인앱 호환성 관점에서 검토해줘"

→ ios-compatibility-checker + android-compatibility-checker가 병렬로 실행
→ 각자 위험/경고/정보 분류 후 버전 매트릭스 반환
→ release-quality-gate가 머지 가능 여부 최종 판단
```

### 새 브리지 메서드 설계

```
사용자: "사진 첨부 기능을 인앱에서 동작하도록 추가하려고 해"

→ webview-bridge-engineer가 메시지 envelope/응답/에러/타임아웃 프로토콜 설계
→ ios-compatibility-checker / android-compatibility-checker가 양 플랫폼 권한 흐름 검증
→ mobile-ux-reviewer가 터치/모달 UX 점검
```

### 성능 회귀 감지

```
사용자: "최근 빌드가 저사양 안드로이드에서 느려진 것 같아"

→ mobile-performance-analyzer가 번들/렌더/메모리/네트워크 측정
→ 우선순위 최적화안 + 트레이드오프 제시
```

---

## 디렉토리 구조

```
my_inapp_claude/
├── .claude-plugin/
│   └── marketplace.json       # 마켓플레이스 메타
├── plugins/
│   └── bams-plugin/
│       ├── .claude-plugin/
│       │   └── plugin.json    # 플러그인 매니페스트 (32개 에이전트 등록)
│       ├── agents/            # 27 기존 + 5 인앱 특화
│       ├── commands/          # /bams 등
│       ├── hooks/             # bams-viz, retro-trigger
│       ├── skills/            # autoplan, qa, retro 등 다수
│       └── ...
├── init.sh                    # 마이그레이션 부트스트랩
└── marketplace.json           # 루트 마켓플레이스 메타 (호환용)
```

---

## 라이선스

MIT — 원본 my_claude 라이선스 계승.
