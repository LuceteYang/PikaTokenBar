---
summary: "PikaTokenBar 포크 유지보수 — upstream 추적·머지 규칙·포크 소유 파일·릴리스 절차."
read_when:
  - upstream(chattymin/PokeTokenBar) 변경을 검토·반영할 때
  - 이 포크를 배포할 때 (자연어 트리거 포함: "배포해줘", "릴리스 올려줘")
  - 머지 충돌에서 어느 쪽을 지켜야 할지 판단할 때
---

> 실행 절차는 스킬이 담당한다 — 원본 → 포크 반영은 `upstream-sync`, 포크 → 원본 기여는
> `contribute-upstream`. 이 문서는 두 스킬이 참조하는 **정책**(포크 소유 파일·릴리스 규칙)이다.

# PikaTokenBar 포크 유지보수

이 저장소는 `chattymin/PokeTokenBar` 의 포크다. 두 가지가 원본과 다르다:
**등장 범위가 1세대(#1–151)** 이고, **앱 정체성이 완전히 분리**돼 있다(원본과 같은 Mac 에 공존).

## 릴리스 — `release.sh` 가 아니라 `release-fork.sh`

원본 `scripts/release.sh` 는 실행 즉시 중단되도록 가드가 걸려 있다(파일 맨 위, `set -euo pipefail`
직후). 원작자 저장소(`chattymin/PokeTokenBar`)·homebrew tap·원작자 서명 인증서로 배포하게 고정돼
있어 이 포크에서 실행하면 안 되기 때문이다.

    PTB_NOTES_FILE=/tmp/notes.md ./scripts/release-fork.sh <version>

릴리스 커밋 메시지는 `scripts/release-metadata.py commit-message` 가 만든다 — **기본은 트레일러
없음**이고, 실제 공동작업자가 있을 때만 `PTB_COAUTHORS_FILE` 에 `Name <email>` 을 한 줄씩 담아
넘긴다(`CLAUDE.md` §릴리스). 도구를 돌렸다는 이유로 Claude·Codex 를 고정으로 붙이지 않는다.
`scripts/tests` 는 `swift test` 밖이라 `test-gate.sh` 가 돌지 않으므로 `release-fork.sh` 1단계가
직접 실행한다 — 거기서 `release.sh` 포크 가드가 살아 있는지도 함께 검증된다.

버전은 **포크 자체 semver** 다(원본 버전과 무관, `1.0.0` 부터). 접미사(`-gen1`)를 붙이면
`UpdateChecker.isNewer` 의 정수 파싱(`Int($0) ?? 0`)에서 조용히 0 으로 잘리므로 순수 semver 만 쓴다.
`release-fork.sh` 도 버전 인자를 `^[0-9]+\.[0-9]+\.[0-9]+$` 로 하드 게이트한다.

배포 후 공유할 것은 링크 하나다 — 설치와 업데이트가 같은 명령이다:

    curl -fsSL https://github.com/LuceteYang/PikaTokenBar/releases/latest/download/install.sh | bash

`install.sh` 는 실행 중이면 로그인 에이전트를 먼저 내리고(bootout) 프로세스를 정리한 뒤 새 버전을
풀어 quarantine 을 해제한다(`xattr -dr com.apple.quarantine`) — 자체서명 앱이라 공증이 없고, Gatekeeper
우회 경로가 이것뿐이다.

## upstream 추적

앱은 **내 포크 릴리스만** 확인한다(`AppIdentity.releasesRepo`). 원본이 새 버전을 내도 팀원 앱은
조용하다. 반영 여부는 내가 정한다.

    git config rerere.enabled true             # 같은 자리 충돌이 매번 나므로 한 번 켜 둔다
    git fetch upstream
    git log --oneline main..upstream/main     # 무엇이 바뀌었나
    git diff main...upstream/main --stat      # 내 변경과 겹치는가
    git merge upstream/main                    # 항상 통째로 — 거부는 그 위의 revert 커밋으로
    swift test && ./scripts/test-gate.sh
    ./scripts/release-fork.sh <version>

**원하는 커밋만 cherry-pick 하지 않는다** — merge-base 가 제자리에 머물러 다음 동기화 때 이미 판단한
커밋이 전부 다시 올라온다. 거부는 머지 뒤에 `git revert` + `upstream-reject <sha>: <이유>` 커밋으로
표현한다(그래야 git history 가 곧 결정 로그가 된다). 동기화 결과를 **스쿼시 머지로 올리면 안 된다** —
머지 커밋의 upstream 계보가 날아가 통째로 머지한 의미가 사라진다. 자세한 절차는 `upstream-sync` 스킬.

## 포크가 소유한 파일 — 충돌 시 내 쪽을 지킨다

upstream 이 아래를 바꿔 충돌이 나면 **원본 값을 그대로 받아들이면 안 된다.** 받아들이는 순간
두 앱이 같은 데이터를 쓰거나, 팀원이 원본 빌드로 유도된다.

| 파일 | 지켜야 할 것 |
|---|---|
| `Sources/PokeTokenBar/Core/AppIdentity.swift` | 전체 (포크 전용 파일 — 정체성 단일 진실원) |
| `Core/LoginItem.swift` | `plistName`·`label` 이 `AppIdentity` 참조 |
| `Core/UpdateChecker.swift` | `repo` 가 `AppIdentity.releasesRepo` 참조. **cask 판정 토큰은 반드시
  `AppIdentity.brewCaskToken`(`pika-token-bar`)** 이다 — 한때 이 분기를 통째로 지웠던 이유가 원본 토큰으로
  `brew list --cask` 를 돌리면 원본 설치본을 오탐해 원본 앱 번들을 덮어쓰기 때문이었다. 지금은 포크가
  자체 cask 를 내므로 분기가 되살아나 있고, **머지가 토큰을 원본 것으로 되돌리면 그때가 위험**하다.
  (`pgrep`/`launchctl` 로 실행 중인 인스턴스를 내리는 로직은 이 파일이 아니라 `scripts/install.sh` 쪽에 있다.) |
| `Core/AppLog.swift`, `CrashReporter.swift`, `Localization.swift` | 로그 파일명 |
| `Core/AgentActivity.swift` | `AgentActivityEvent.scheme` 이 `AppIdentity.urlScheme`(`pikatokenbar`) 참조. 원본 scheme(`poketokenbar`)으로 되돌아가면 두 앱이 같은 scheme 을 등록해 Launch Services 가 에이전트 링크를 한쪽에만 보낸다. `build-app.sh` 의 `CFBundleURLSchemes`·`CFBundleURLName`, `Localization.swift` 의 안내 문구, README 훅 예시(`pikatokenbar.sh`·`pgrep -xq PikaTokenBar`)도 같은 값이다. `AppIdentityTests.testAgentURLSchemeIsNotSharedWithUpstream` 과 `release-fork.sh` 누수 게이트(`"poketokenbar"`)가 잡는다 |
| `Core/CompanionStore.swift`, `PokeAPIClient.swift`, `LocalUsageCache.swift`, `UsageStore.swift`, `UI/SpriteLoader.swift` | 저장 경로가 `AppIdentity.supportDirectory`. **`SpriteStore` 는 2.5.3 에서 upstream 이 `init(directory:)` 주입식으로 바꾸면서 기본값에 `"PokeTokenBar/sprites"` 를 하드코딩했다** — 주입 자체는 받되 기본값은 반드시 `spriteCacheDirectory()` 여야 한다. `AppIdentityTests.testSpriteStoreWritesToSameDirectorySpriteLoaderReads` 가 쓰기/읽기 폴더 갈림을 잡는다 |
| `Core/CompanionModel.swift` | `animatedSpeciesIDs = 1...151`, `EvoLine.init` 의 re-root |
| `Core/PokeAPIClient.swift` | `baseIndexQuery` 의 `_or`/`_gt` 가지, `isRESTIndexUsable` |
| `PokeTokenBarApp.swift` | 레거시 저장소 이전이 **없어야** 한다 |
| `scripts/build-app.sh` | 정체성 변수, 그리고 lipo 슬라이스 경로가 `$APP_NAME` 이 아니라 **`$PRODUCT`(SPM 산출물명 `PokeTokenBar`)** 인 것 — upstream 은 둘이 같아 `$APP_NAME` 을 쓴다(2.5.5+ 동기화에서 universal 기본화와 함께 들어옴, 포크의 `PTB_UNIVERSAL` 은 폐기). **손으로 값을 적지 않는다** — `read_identity()` 가
  `AppIdentity.swift` 를 `sed` 로 파싱해 `APP_NAME`/`BUNDLE_ID`/`AGENT_LABEL` 을 끌어온다. 즉 `AppIdentity.swift`
  를 리포맷(줄바꿈·따옴표 스타일 변경 등)하면 이 파싱이 조용히 빈 문자열을 돌릴 수 있는데, 스크립트가 값이
  비면 즉시 `exit 1` 로 죽으므로 실패는 시끄럽게 난다(의도된 설계). |
| `scripts/release.sh` | 맨 위 중단 가드 |
| `scripts/e2e.sh`, `parity-check.sh` | 번들·로그·스냅샷 경로 |
| `UI/SettingsView.swift` | 푸터 **Web 은 이 포크의 랜딩**(`luceteyang.github.io/PikaTokenBar/`)이고,
  **Sponsor 만 의도적으로 upstream 그대로 둔다** — 후원은 이 앱을 만든 원작자에게 가는 게 맞다. 그리고
  **"문제점 알리기"는 upstream 이 아니라 이 포크로 되돌린다** — `ProblemReport.newIssueURL` 이
  `AppIdentity.releasesRepo` 이슈 화면을 연다. 팀원이 겪은 1세대 전용 버그가 그가 본 적 없는
  빌드에 대해 원작자에게 가면 안 되기 때문이다. 이 비대칭(Web·Sponsor 는 upstream / 문제 리포트는
  포크)은 실수가 아니라 오너의 결정이다. |

`release-fork.sh` 2단계가 `Sources/` 에서 원본 정체성 문자열(`chattymin`·`"PokeTokenBar[/"]`·
`PokeTokenBar.log`)을 grep 해 하드 게이트로 막는다 — 머지에서 되돌아온 리터럴은 배포 전에 걸린다.

## 머지에서 매번 나오는 두 부류 (2026-09-11 v2.5.3 동기화에서 확인)

**1. 포크가 원본에 기여한 기능은 양쪽에 같은 코드가 두 벌 들어온다.** 세션 키(`#1` ↔ upstream `#241`)가
그랬다. 파일 위치가 달라 git 이 충돌로 잡지 못하고 **조용히 두 벌을 다 남긴다** — 컴파일러의
`invalid redeclaration` 이 유일한 신호다. `Localization.swift` 71줄, `UsageStoreTests.swift` 159줄이
그렇게 중복됐다. 판정 기준은 "누가 먼저 썼나"가 아니라 **어느 쪽이 상위집합인가**다. upstream 판은
리뷰를 한 번 더 거쳐 오는 경우가 많다(여기서도 403 처리와 Keychain 폴백 프롬프트 억제가 upstream 에만
있었다). 머지 후 `swift build` 를 **커밋 전에** 한 번 돌려 재선언을 뽑는다.

**2. upstream 이 새 UI 언어를 추가하면 포크 전용 문자열이 같이 깨진다.** `t()` 인자가 늘어 컴파일이
막히는 건 시끄러운 실패라 괜찮지만, 채워 넣은 번역이 **길이 가드를 넘기는 건 조용하다**. 독일어
`dailyTrend` 를 "Täglich diesen Monat" 로 넣었더니 캡션 행이 줄바꿈돼
`testCaptionStaysOnOneLineInEveryLanguageAtWorstCaseNumbers` 가 빨개졌다("Täglich im Monat" 로 줄여 해소).
그 테스트가 `AppLanguage.allCases` 를 도니 새 언어는 자동으로 사정권에 들어온다 — 문서가 아니라
그 순회가 재발 방지 메커니즘이다.

**3. 포크가 init 에 추가한 클로저 파라미터가 upstream 테스트의 trailing closure 를 가로챈다**
(2026-10-06 동기화에서 확인). 포크 `UpdateChecker.init` 에는 `resolveBrewCask:` 클로저가 있고, upstream
은 마지막 파라미터로 `fetchLatest:` 를 추가해 테스트에서 `UpdateChecker(...) { ... }` 로 넘긴다. Swift 의
forward-scan 규칙은 **기본값이 있는 첫 함수형 파라미터**에 trailing closure 를 묶으므로, 포크 쪽이 앞에
있으면 upstream 의 클로저가 `resolveBrewCask` 로 들어가 테스트 타깃만 컴파일이 깨진다(`swift build` 는
통과 — 테스트 빌드에서만 보인다). upstream 이 추가한 클로저 파라미터는 **포크 파라미터보다 앞에** 둔다.
머지 후엔 `swift build` 가 아니라 `swift build --build-tests` 로 확인한다.

**4. 포크 소유가 아닌 파일에서 포크 쪽을 고르면 upstream 수정이 조용히 사라진다**
(2026-11-05 v2.5.7 동기화에서 확인). 2.5.6 머지(60f4776)가 `ZeroUsageHomeRenderingTests.swift` 충돌을
포크 쪽으로 풀면서 upstream 의 OCR 안정화(#456 계열)가 빠진 낡은 사본이 남았다. 포크는 그 파일을
바꾼 적이 없어 테스트는 계속 통과했고, 다음 동기화에서 같은 자리가 다시 충돌하고 나서야 드러났다.
위 표에 없는 파일이 충돌하면 기본은 upstream 쪽이다. 포크 쪽을 지키기 전에
`git diff $(git merge-base HEAD upstream/main) HEAD -- <파일>` 로 포크가 실제로 바꾼 것이 있는지 본다 —
비어 있거나 이전 머지 커밋만 나오면 포크 변경이 아니다.

**5. 문장 속 앱 이름은 누수 게이트를 빠져나간다** (2026-12-15 #474 동기화에서 확인). upstream 의
로그인 승인 안내가 "Allow PokeTokenBar in System Settings…" 처럼 앱 이름을 번역 문장 안에 박아 들어왔다.
게이트 패턴 `"PokeTokenBar[/"]` 는 경로·리터럴만 보므로 문장 속 이름은 통과하고, 사용자는 시스템 설정
목록에 없는 이름을 찾게 된다. 사용자가 **그 이름으로 무언가를 찾아야 하는** 문구는
`AppIdentity.executableName` 을 보간한다(`AppIdentityTests.testLoginApprovalHintNamesThisApp`).
머지 후 `git diff <직전 태그>..HEAD -- Sources/PokeTokenBar/Core/Localization.swift | grep PokeTokenBar` 로
새 문구를 훑는다. 세이브 파일 문구·파일명(`SaveTransfer`)은 원본과의 세이브 호환이 걸려 있어 의도적으로 둔다.

## 범위를 바꿀 때 (1세대 → 다른 범위)

`PokemonAssets.animatedSpeciesIDs` 하나가 네 곳에 작용한다: 부화 후보 질의(GraphQL `_lte`/`_gt`),
REST 폴백 난수 범위, 스프라이트 로딩, 진화 트리 가지치기. 범위에 비례하지 않는 **고정 임계값을
넣지 마라** — 원본의 `bases.count >= 150` 이 정확히 그래서 1세대에서 항상-실패로 뒤집혔다
(`isRESTIndexUsable` 로 교체됨). `Tests/PokeTokenBarTests/Gen1RangeTests.swift` 가 경계를 고정한다.

## 1세대 범위의 알려진 결과 — 손대지 않기로 한 것

1세대는 (디토를 뺀) 베이스 종이 **78종**이고, 부화 확률 가중치가 common 9695 / uncommon 210 /
rare 1135 / legendary 57 로 나뉜다. 649종 전체 풀과 비교하면 **uncommon 밴드가 2종뿐**으로
좁아져, Uncommon Egg 로 부화하면 rare-이상이 나올 확률이 **85%**다
(`rarePlusShare` = (1135+57)/(210+1135+57) = 1192/1402 ≈ 0.8502).

현재 가격(Uncommon 2.5B, Rare 4.0B)의 손익분기는 `uncommonPrice / rarePrice` = 2.5/4.0 = **0.625**다.
0.8502 > 0.625 이므로 **Rare Egg 가 지배당하는(dominated) 상품**이 된다 — rare-이상 1개를 얻는 데
드는 기대비용이 Uncommon Egg 반복 구매로는 `2.5B / 0.8502` ≈ **2.94B**인데, Rare Egg 직접 구매는
**4.0B**다. 즉 이 가격대에서는 항상 Uncommon Egg 를 반복 사는 쪽이 더 싸다.

`PremiumEggTests.testRareEggIsNotDominatedAtMeasuredPoolComposition` 은 이 역전을 **못 잡는다** —
그 테스트가 단언하는 가중치(`weight[.common] = 37_240` 등)는 포크 이전 649종 풀의 하드코딩된
스냅샷이고, 1세대 78종 풀로 갱신돼 있지 않다. 즉 이 테스트가 통과한다고 해서 "Rare Egg 가
지배당하지 않는다"가 1세대에서도 참인 것은 **아니다** — 읽는 사람이 착각하지 않도록 남긴다.

오너가 이 역전을 검토했고, **upstream 가격을 그대로 유지하기로 결정**했다. 버그가 아니라
받아들인 트레이드오프로 기록한다.

## 하지 않는 것

- Apple 공증 — 개발자 계정 비용. 대신 `install.sh` 가 quarantine 을 해제한다.

## 포크도 내는 것

한때 이 문서가 "원본 파이프라인의 산출물이고 이 포크엔 없다"고 적어 뒀던 것들이다. 지금은 있다.

- **Homebrew cask** — `AppIdentity.brewCaskToken` = `pika-token-bar`. 업데이트 버튼이 cask 설치본이면
  `brew upgrade` 로 간다(`UpdateChecker`).
- **랜딩 페이지** — `luceteyang.github.io/PikaTokenBar/`. 설정 푸터의 Web 링크가 여기를 연다.
- 다국어 README 는 계속 유지한다(en/ko/ja) — 1세대 문구·설치 경로가 포크 값이라 upstream 머지에서
  매번 충돌한다. `rerere` 를 켜 두면 같은 해소가 재사용된다.
  **포크 문장을 지킨다는 건 upstream 의 수정을 버린다는 뜻이 아니다** — 충돌한 줄에 upstream 이 고친
  사실(새 언어 등)이 있으면 포크 문장에 옮겨 담는다. 2.5.6 동기화에서 upstream 이 README 언어 목록에
  RU 를 넣은 줄이 포크의 sessionKey 문장과 충돌했고, 포크 쪽을 지키면서 RU 가 함께 빠졌다(영어 README
  만 1.10.0 부터 누락돼 있던 걸 그대로 유지). 언어 목록은 이제 `ReadmeLanguageListTests` 가
  `AppLanguage` 와 대조한다.
