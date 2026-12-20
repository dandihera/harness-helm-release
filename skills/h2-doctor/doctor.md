---
name: doctor
description: harness-helm h2 상태 점검 command. target runtime의 harness doctor binary를 호출해 최신 상태, 업데이트 가능, 오류 상태를 확인하고 업데이트 가능이면 사용자 확인 후 update script를 실행한다.
user-invocable: true
argument: optional
allowed-tools: [Bash]
---

# h2:doctor

`/h2:doctor`는 이미 설치된 harness-helm h2 runtime의 상태를 점검하고 업데이트를 처리하는 단일 진입점 command입니다.

## Inputs (optional)

```text
/h2:doctor
/h2:doctor --dry-run
/h2:doctor --target <path>
/h2:doctor --backup
/h2:doctor --allow-non-git
/h2:doctor --version <vX.Y.Z>
```

기본값:

- `--target`: 지정하지 않으면 현재 위치에서 `git rev-parse --show-toplevel`로 repository root를 자동 감지. 실패하고 `--allow-non-git`도 없으면 안내 후 중단.
- `--dry-run`: false (false면 사용자 승인 후 실제 적용)
- `--backup`: false (기존 파일 backup 여부)
- `--allow-non-git`: false (`.git` 없으면 중단)
- `--version`: 미지정 (미지정 시 기존 latest 흐름). 지정 시 latest 감지 결과와 무관하게 해당 release tag의 install package를 적용하며 downgrade/rollback도 허용한다. release tag 형식(`vX.Y.Z`, 예: `v0.40.0`)만 허용하고 `harness doctor` binary로는 전달하지 않는다. `--dry-run`/`--target`/`--backup`/`--allow-non-git`와 조합 가능하다.

## Execution Sequence

0. **`--version` 형식 검증** (지정된 경우에만, binary 호출 이전)
   - `--version`이 주어진 경우에만 수행한다. 미지정이면 건너뛴다.
   - 허용 패턴은 release tag 형식 `^v[0-9]+\.[0-9]+\.[0-9]+(\.[a-z][a-z0-9]*)?$`(예: stable `v0.40.0`, experimental `v0.40.0.exp`)다. dash pre-release/build metadata(`-rc.1`, `+build`)는 불허하나 experimental 채널 suffix(`.exp` 등)는 허용한다.
   - 불일치 시 binary를 호출하지 않고 다음 형태로 즉시 중단한다:
     ```text
     --version 형식이 올바르지 않습니다. release tag 형식(vX.Y.Z, 예: v0.40.0)으로 지정하세요. (입력값: <원본>)
     ```
   - 검증 통과 시 `requested_version = <입력값>`으로 둔다.

1. **harness doctor 상태 조회** — 단일 Bash tool 호출
   - 다음 중 해당하는 snippet을 **하나의 Bash tool 호출**로 실행한다.

   `--target <path>` 명시 시:
   ```bash
   target='<path>'
   _t=$(cd "$target" 2>/dev/null && pwd) || {
     echo "target 디렉터리를 찾을 수 없습니다: $target"
     exit 1
   }
   target="$_t"
   wintarget=$(cd "$target" && pwd -W 2>/dev/null || printf '%s' "$target")
   h2bin="$target/.harness-helm/bin/harness"
   [ -x "$h2bin" ] || h2bin="$target/.harness-helm/bin/harness.exe"
   [ -x "$h2bin" ] || {
     echo "h2 runtime binary가 없습니다."
     echo "  탐색 경로: $target/.harness-helm/bin/harness, $target/.harness-helm/bin/harness.exe"
     echo "  target: $target"
     echo "  PowerShell용 target: $wintarget"
     echo "  install.sh: https://raw.githubusercontent.com/dandihera/harness-helm-release/main/install.sh"
     echo "  install.ps1: https://raw.githubusercontent.com/dandihera/harness-helm-release/main/install.ps1"
     echo "  이 문서의 '부트스트랩 설치' 섹션 명령을 실행한 뒤 /h2:doctor를 다시 실행하세요."
     exit 1
   }
   "$h2bin" doctor --target "$target"
   ```

   기본값 (`--target` 없음, `--allow-non-git` 없음):
   ```bash
   target=$(git rev-parse --show-toplevel 2>/dev/null) || {
     echo "git repository root를 찾을 수 없습니다. git repository 안에서 실행하거나 --allow-non-git을 사용하세요."
     exit 1
   }
   _t=$(cd "$target" 2>/dev/null && pwd) || {
     echo "target 디렉터리를 찾을 수 없습니다: $target"
     exit 1
   }
   target="$_t"
   wintarget=$(cd "$target" && pwd -W 2>/dev/null || printf '%s' "$target")
   h2bin="$target/.harness-helm/bin/harness"
   [ -x "$h2bin" ] || h2bin="$target/.harness-helm/bin/harness.exe"
   [ -x "$h2bin" ] || {
     echo "h2 runtime binary가 없습니다."
     echo "  탐색 경로: $target/.harness-helm/bin/harness, $target/.harness-helm/bin/harness.exe"
     echo "  target: $target"
     echo "  PowerShell용 target: $wintarget"
     echo "  install.sh: https://raw.githubusercontent.com/dandihera/harness-helm-release/main/install.sh"
     echo "  install.ps1: https://raw.githubusercontent.com/dandihera/harness-helm-release/main/install.ps1"
     echo "  이 문서의 '부트스트랩 설치' 섹션 명령을 실행한 뒤 /h2:doctor를 다시 실행하세요."
     exit 1
   }
   "$h2bin" doctor --target "$target"
   ```

   `--allow-non-git` 있는 경우:
   ```bash
   target=$(git rev-parse --show-toplevel 2>/dev/null || pwd)
   _t=$(cd "$target" 2>/dev/null && pwd) || {
     echo "target 디렉터리를 찾을 수 없습니다: $target"
     exit 1
   }
   target="$_t"
   wintarget=$(cd "$target" && pwd -W 2>/dev/null || printf '%s' "$target")
   h2bin="$target/.harness-helm/bin/harness"
   [ -x "$h2bin" ] || h2bin="$target/.harness-helm/bin/harness.exe"
   [ -x "$h2bin" ] || {
     echo "h2 runtime binary가 없습니다."
     echo "  탐색 경로: $target/.harness-helm/bin/harness, $target/.harness-helm/bin/harness.exe"
     echo "  target: $target"
     echo "  PowerShell용 target: $wintarget"
     echo "  install.sh: https://raw.githubusercontent.com/dandihera/harness-helm-release/main/install.sh"
     echo "  install.ps1: https://raw.githubusercontent.com/dandihera/harness-helm-release/main/install.ps1"
     echo "  이 문서의 '부트스트랩 설치' 섹션 명령을 실행한 뒤 /h2:doctor를 다시 실행하세요."
     exit 1
   }
   "$h2bin" doctor --target "$target"
   ```

   - 출력 결과를 사용자에게 그대로 표시한다.
   - 종료 코드(`$?`)에 따라 분기:
     - `0` → 최신 상태. `requested_version`이 없으면 추가 액션 없이 종료. `requested_version`이 있으면 **조기 종료하지 않고** `📦 버전 <current> ✅ 최신` 줄에서 `current_version`을 파싱한 뒤 Step 2의 명시 버전 apply 흐름으로 진입한다.
     - `2` → Step 2 [exit 2 분기] 흐름으로 진입 (업데이트 가능 또는 cleanup 필요).
     - `3` → "상태 확인 중 오류가 발생했습니다." 출력 후 중단. (`requested_version` 유무와 무관하게 중단)
     - 그 외 → "알 수 없는 종료 코드입니다." 출력 후 중단. (`requested_version` 유무와 무관하게 중단)
   - **IMPORTANT**: h2 runtime은 Go binary(`harness`)다. `python3`, `harness.py`, `harness_lib/`는 v0.20.0에서 완전히 제거됐다. Python 버전 체크를 실행하거나 `harness.py`를 호출하지 말 것.

2. **exit 2 분기 처리** (modern row 우선, 구 `상태:` prefix fallback)
   - Step 1 출력에서 새 `📦 버전` 줄을 우선 파싱한다.
     - `📦 버전    <current> → <latest>  🆙 업데이트 가능` 형태면 첫 SemVer token을 `current_version`, 두 번째 SemVer token을 `latest_version`으로 사용한다.
     - `📦 버전    <current>  ✅ 최신` 형태면 `current_version == latest_version == <current>`로 둔다.
   - 새 `📦 버전` 줄을 찾지 못하면 구 runtime fallback으로 `설치된 버전:` 줄의 마지막 SemVer token을 `current_version`, `최신 버전:` 줄의 마지막 SemVer token을 `latest_version`으로 사용한다.
   - branch signal은 새 출력에서 `🆙 업데이트 가능` row, `레거시 파일 감지` section, `user-scope plugin 잔여물` section을 우선 사용한다.
   - 코디네이터 signal(#1576): `🧭 코디네이터` row가 `ok`가 아니면 그것도 exit 2의 원인이다. 버전 갱신 신호와 구분해 "코디네이터 변경 예정" 줄을 출력한다.
     - `missing` → `🧭 코디네이터 변경 예정: 설치(harness install)`
     - `outdated` → `🧭 코디네이터 변경 예정: 갱신(harness install)`
     - `bot_pending` → `🧭 코디네이터 변경 예정: 상태 폴더만 — 팀장 bot 승인 필요`. row 아래 remediation(비서에게 보낼 `orca bot create --offer …` 명령)을 그대로 보이고, 오너가 Orca 카드에서 팀장 bot을 승인한 뒤 다시 Apply해야 자동화·bot 폴더 파일이 만들어진다고 알린다.
     - `prerequisite_missing` → `🧭 코디네이터 변경 예정: 없음 — 필요 도구 없음(<도구>)`. 도구는 대신 설치하지 않으며, 설치하기 전에는 Apply 뒤에도 exit 2가 남는다(오너 결정 #1565).
     - 다른 신호 없이 코디네이터 signal만 있으면 `target_version = current_version`으로 두고 "🧭 코디네이터를 설치·갱신하시겠습니까? (yes/no)"를 묻는다(no → 변경 없이 종료). `prerequisite_missing`만 있으면 묻지 않고 설치할 도구 이름을 출력한 뒤 종료한다.
   - modern signal이 없으면 구 `상태:` 줄 prefix를 fallback으로 사용한다.
     - `업데이트 가능` → 업데이트 가능
     - `cleanup 필요 (현재 버전` 또는 `cleanup 필요 (WARN` → target legacy cleanup
     - `cleanup 필요 (user-scope)` 또는 `cleanup 필요 user-scope (WARN` → user-scope cleanup
     - `cleanup 필요 (target + user-scope)` → target legacy cleanup 후 user-scope cleanup
   - **`target_version` 결정**: `requested_version`이 있으면 `target_version = requested_version`(latest/current 비교 무관, downgrade/rollback 허용), 없으면 `target_version = latest_version`.
   - `requested_version`이 없는 경로에서 업데이트 가능 또는 target legacy cleanup에 진입했는데 `current_version` 또는 `latest_version`을 추출하지 못하면 update package 적용을 진행하지 않고 중단한다. `requested_version`이 있는 경로에서는 `latest_version` 추출 실패가 중단 사유가 아니며(asset 선택에 미사용), `current_version` 추출 실패 시 확인 문구의 current를 `(unknown)`으로 표기하고 진행한다.
   - 업데이트 가능이면(또는 `requested_version` 지정 시) 확인 요청:
     - `requested_version` 미지정: "🆙 `{current_version} → {latest_version}`로 업데이트하시겠습니까? (yes/no)".
     - `requested_version` 지정: "📌 `{current_version} → {target_version}` 명시 버전을 적용하시겠습니까? (yes/no)". `target_version < current_version`이면 `(downgrade/rollback)` 표기, `current_version`이 `(unknown)`이면 `(unknown) → {target_version}`로 표기.
     - no → 변경 없이 종료.
   - target legacy cleanup만 필요하면 "🧹 레거시 파일 cleanup을 진행하시겠습니까? (yes/no)" 확인 요청. no → 변경 없이 종료. 단 `requested_version`이 있으면 cleanup 문구 대신 위 명시 버전 apply 문구를 사용하고 `target_version` apply를 강제한다(cleanup-needed 보고여도 적용).
   - user-scope cleanup이 필요하면 Step 1 출력의 `user-scope plugin 잔여물` 섹션과 `/plugin marketplace remove ...` 안내를 재인용하고, cache 디렉터리 자동 정리는 별도 yes/no 확인 후 진행한다. `installed_plugins.json`과 `known_marketplaces.json`은 직접 수정하지 않는다. `requested_version`이 있으면 user-scope cleanup 안내와 별개로 `target_version` apply를 수행한다(둘은 독립이며 서로 생략시키지 않는다).
   - release asset base 결정 (`{target_version}` = `requested_version` 또는 latest):
     - `H2_HARNESS_RELEASE_BASE`가 있으면 해당 base 사용.
     - 없으면 release 레포(`dandihera/harness-helm-release`) 기본 URL (`https://github.com/dandihera/harness-helm-release/releases/download/{target_version}`).
   - install package zip(`h2-install-{target_version}.zip`)을 임시 디렉터리에 다운로드 · 압축 해제한다. base가 http(s)가 아니면(`file://` 또는 로컬 경로) `h2-update.sh`의 `fetch()`와 동일하게 `cp`로 처리한다.
     **차단 환경에서 로컬 base를 사용할 때는 아래 통합 블록을 제출하지 않고 `## 차단 환경에서 release 파일 준비`의 로컬 전용 명령을 별도 Bash 호출로 실행한다.** 실행하지 않는 분기의 명령 문자열도 훅에 걸릴 수 있기 때문이다.
     ```bash
     TMP_PKG=$(mktemp -d)
     release_base="${H2_HARNESS_RELEASE_BASE:-https://github.com/dandihera/harness-helm-release/releases/download/${target_version}}"
     release_base="${release_base%/}"
     package_zip="h2-install-${target_version}.zip"
     case "$release_base" in
       http://*|https://*) curl -fsSL "$release_base/$package_zip" -o "$TMP_PKG/pkg.zip" ;;
       file://*)           cp "${release_base#file://}/$package_zip" "$TMP_PKG/pkg.zip" ;;
       *)                  cp "$release_base/$package_zip" "$TMP_PKG/pkg.zip" ;;
     esac
     unzip -q "$TMP_PKG/pkg.zip" -d "$TMP_PKG/pkg"
     ```
     실패 시: "install package를 내려받지 못했습니다." 출력 후 중단하며 다음 중 해당 안내만 출력한다.
     - 수동 복구(일반 환경): `## 부트스트랩 설치`의 기존 명령에 target·선택 인자를 반영해 출력한다.
     - 수동 복구(차단 환경): `## 차단 환경에서 release 파일 준비`의 ① 파일 획득 → ② 로컬 base 재실행 절차를 출력한다.
   - dry-run 실행 및 결과 출력:
     ```text
     sh $TMP_PKG/pkg/h2-update.sh --target <target> --dry-run [--backup]
     ```
     `--dry-run` flag가 있으면 결과 출력 후 종료.
   - 코디네이터 외부 동작 확인(#1576): Apply를 묻기 전에 dry-run 출력의 `would run coordinator:`·`would create coordinator state dir only` 줄(Orca bot 확인 명령, 설치 스크립트 명령, 상태 폴더)을 다시 보인다. 이 확인이 GitHub 라벨·Orca 작업 공간·Orca 자동화·팀장 bot 폴더 파일을 만드는 유일한 사용자 확인이다. `h2-update.sh`를 사람 확인 없이 직접 부르는 경로에서도 같은 동작이 실행된다.
   - 팀장 bot 폴더 파일 확인(#2465): 갱신 dry-run 출력에 `bot-files-changed: <n>`이 있고 n이 1 이상일 때만 Apply 확인 전에 한 번 묻는다. 바뀔 파일이 없으면(`0`, 같은 payload로 다시 갱신) 묻지 않고, 신규 설치(`bot-files-changed` 줄 없음)와 `bot-folder-error` 줄이 있을 때도 묻지 않는다. 질문은 "팀장 bot 폴더 파일 <n>개를 덮어쓸까요?"이고 dry-run의 `bot-folder:` 경로와 `bot-file: 바뀜|새로 만듦` 줄(파일, 더한·지운 줄 수)을 함께 보인다. 승인하면 아래 Apply를 그대로 실행하고, 거절하면 Apply 명령에 `--keep-bot-files`를 붙인다. 이 플래그는 갱신에서만 효과가 있어 설치기가 bot 폴더 파일과 `.h2-prev`를 쓰지 않고, 파일별 바뀔 줄 수·이번 payload 버전·다시 적용하는 방법(`/h2:doctor`를 플래그 없이 다시 실행하거나 플래그 없이 `h2-update.sh` 실행)을 출력한다. 거절해도 바이너리·상태 폴더·자동화 갱신은 그대로 진행한다. 질문은 이 doctor 흐름에서만 하고 설치기(`harness install`, `h2-update.sh`)는 묻지 않는다: 플래그 없이 직접 실행하면 지금처럼 바뀐 파일만 덮어쓴다(차단 훅 수정이 빠지지 않게 하려는 것이다). 갱신은 `install.env`의 `LEAD_BOT`과 `bot.json` id로 찾은 기존 팀장 bot 폴더를 이름과 관계없이 그대로 쓰며 새 폴더를 만들거나 옮기지 않는다. 팀장 bot 폴더는 신규 설치 때만 만들어지고, 폴더 이름은 Orca가 bot 이름으로 정한다. 그래서 설치기는 프로젝트 이름(저장소 이름을 소문자 kebab-case로 바꾼 값, 상태 폴더가 긴 이름이면 긴 이름의 kebab-case)으로 `<별칭>-<프로젝트 이름>` bot 만들기를 안내한다.
   - "Apply / Cancel" 요청. Cancel → 변경 없이 종료.
   - Apply:
     ```text
     sh $TMP_PKG/pkg/h2-update.sh --target <target> [--backup] [--keep-bot-files]
     ```

3. **Post-apply result**
   - `<target>/.harness-helm/install-manifest.json` 경로를 출력.
   - `<target>/.harness-helm/bin/harness(.exe)` 경로와 `install-manifest.json.runtime_binary` evidence를 출력.
   - 코디네이터 적용 결과(#1576): `install-manifest.json.coordinator`를 `🧭 코디네이터 적용 결과: <status> <version> (<state_dir>)`로 출력한다. `bot_pending`이면 remediation(비서에게 보낼 명령)과 "팀장 bot 승인 뒤 `/h2:doctor`를 다시 실행"을, `prerequisite_missing`이면 설치할 도구 이름을, 그 밖에 `ok`가 아니면 `errors`를 함께 출력한다. 전체 status가 `partial`이어도 payload 적용은 되돌리지 않았다고 알린다.
   - 다음 권장 명령(`/h2:plan` 또는 `/h2:context`)을 한 줄 안내.

## 부트스트랩 설치

runtime binary가 아직 없을 때 실행한다. Step 1이 출력한 `target`(sh용)과 `PowerShell용 target`(wintarget)을 그대로 치환하고, 이번 호출에 준 선택 인자를 대응 인자로 함께 넘긴다.

POSIX sh (macOS / Linux / Windows Git Bash):

```sh
curl -fsSL https://raw.githubusercontent.com/dandihera/harness-helm-release/main/install.sh | sh -s -- --target '<target>' [--allow-non-git] [--version <vX.Y.Z>]
```

Windows PowerShell:

```powershell
& ([ScriptBlock]::Create((irm https://raw.githubusercontent.com/dandihera/harness-helm-release/main/install.ps1))) -Target '<wintarget>' [-AllowNonGit] [-Version <vX.Y.Z>]
```

인자 대응:

| doctor 인자 | install.sh | install.ps1 |
| --- | --- | --- |
| 해석된 target | `--target '<target>'` (항상 포함) | `-Target '<wintarget>'` (항상 포함) |
| `--allow-non-git` | `--allow-non-git` | `-AllowNonGit` |
| `--version <vX.Y.Z>` | `--version <vX.Y.Z>` | `-Version <vX.Y.Z>` |

- 지정하지 않은 선택 인자는 대괄호째 생략한다. 빈 값으로 넘기지 않는다.
- quoting: sh는 작은따옴표로 감싸고 경로 안의 `'`를 `'\''`로 치환하고, PowerShell은 작은따옴표로 감싸고 `'`를 `''`로 치환한다.
- 설치가 끝나면 **같은 target으로** 다시 실행한다.

렌더링 사례:

| target | `--allow-non-git` | `--version` | sh 명령 꼬리 |
| --- | --- | --- | --- |
| `/a/b` | 없음 | 없음 | `--target '/a/b'` |
| `/a b` | 있음 | 없음 | `--target '/a b' --allow-non-git` |
| `/a'b` | 없음 | `v0.53.0` | `--target '/a'\''b' --version v0.53.0` |
| `/a/b` | 있음 | `v0.53.0` | `--target '/a/b' --allow-non-git --version v0.53.0` |

## Failure Handling

- Step 1 binary 부재 exit 1 시: Step 1이 출력한 진단을 그대로 보이고, **`## 부트스트랩 설치` 섹션의 sh·PowerShell 두 명령에 해석된 target과 이번 호출의 `--allow-non-git`·`--version`을 치환해 사용자에게 출력한 뒤 즉시 중단한다** (다른 tool 호출 금지). 지정하지 않은 선택 인자는 생략하고, 설치 후 같은 target으로 `/h2:doctor`를 다시 실행하도록 안내한다.
- Step 1 target 정규화 실패(디렉터리 부재·권한) exit 1 시: 해당 경로를 명시한 오류 메시지 출력 후 중단. binary 탐색으로 진행하지 않는다.
- Step 1 git 실패 시: 해당 오류 메시지 출력 후 중단.
- Step 1 상태 조회 실패(exit 3) 시 즉시 중단. 오류 메시지와 `H2_GITHUB_API_BASE` 직접 지정 방법 안내. GitHub API 비인증 한도(60/h) 소진 403이면 오류 메시지에 리셋 시각·`GH_TOKEN`/`GITHUB_TOKEN` 인증 안내·`/h2:doctor --version vX.Y.Z` 우회 안내가 포함되므로 그대로 보인다(#1036).
- Step 2 zip 다운로드 실패 시: "install package를 내려받지 못했습니다." 출력 후 중단하며 다음 중 해당 안내만 출력한다.
  - 수동 복구(일반 환경): `## 부트스트랩 설치`의 기존 명령에 target·선택 인자를 반영해 출력한다.
  - 수동 복구(차단 환경): 아래 ① `gh release download` 또는 브라우저로 파일 준비 → ② `H2_HARNESS_RELEASE_BASE=file://` 재실행 절차를 출력한다.
- Step 2 apply 실패 시:
  - `install-manifest.json`은 성공한 install command만 갱신한다.
  - `--backup`이 사용됐으면 backup으로 자동 rollback 시도.
  - partial 상태 감지 시 `<target>/.harness-helm/install-partial.json`에 상태 기록 후 `/h2:doctor` 재실행 안내.

## Re-run / Idempotency

- 최신 버전이면 "최신 상태" 출력 후 추가 액션 없이 종료.
- 같은 version으로 재실행 시 `unchanged` 상태 유지.

## Notes

- `/h2:doctor`는 `h2` 진입점의 유일한 doctor command다. 다른 `/h2:*` 명령은 target install 단계에서 target 측 `.claude/commands/h2/*.md`에 위치한다.
- guard 판정 기준은 `<target>/.harness-helm/install-manifest.json` 단독이다.
- release asset 레포는 `dandihera/harness-helm-release`다 (source 레포 `dandihera/harness-helm`와 별개). 기본 base: `https://github.com/dandihera/harness-helm-release/releases/download/{target_version}` (`{target_version}`은 `--version` 미지정 시 latest, 지정 시 `requested_version`).
- `--version <vX.Y.Z>`는 latest 감지와 무관하게 지정 release tag를 설치하고 downgrade/rollback도 허용한다. release tag 형식(`^v[0-9]+\.[0-9]+\.[0-9]+(\.[a-z][a-z0-9]*)?$`, experimental suffix 포함)만 허용하며 `harness doctor` binary로는 전달하지 않는다(상태 조회·current 파싱만 binary가 수행). binary가 `✅ 최신`(exit 0) 또는 cleanup-needed(exit 2)를 보고해도 `--version`이 있으면 지정 버전 apply를 강제한다. exit 3/알 수 없는 종료 코드는 `--version` 유무와 무관하게 중단한다.
- `H2_HARNESS_RELEASE_BASE` 환경변수는 release asset base override용이다 (CI 환경, 로컬 테스트용). override 디렉터리에는 다음 파일이 **모두** 있어야 한다:
  - `h2-install-<VER>.zip` — doctor.md 공통 절차가 받아 압축 해제하는 install package.
  - `harness-<VER>-<os>-<arch>` — zip 내부 `h2-update.sh`가 받는 runtime binary (예: `harness-v0.35.1-darwin-arm64`).
  - `harness-<VER>-<os>-<arch>.sha256` — 위 binary의 checksum sidecar.
  - Windows에서는 binary가 `harness-<VER>-windows-<arch>.exe` + `.sha256`이며 `h2-update.ps1` 경로를 사용한다.
- curl/wget 차단 환경(context-mode 플러그인 등)에서는 아래 절차로 위 파일을 준비한 뒤 `H2_HARNESS_RELEASE_BASE=file:///abs/local/dir`(권장) 또는 절대/상대 로컬 경로를 사용한다. http(s)가 아닌 base는 doctor.md zip 단계와 `h2-update.sh` `fetch()` 모두 `cp`로 처리한다.
- 스크립트가 지원하는 차단 환경 경로는 여전히 `file://`(또는 로컬 경로) base이며, `gh`는 파일을 준비하는 **사용자 측 수단**이다. 자동 CLI fallback과 `ctx_fetch_and_index` 등 플러그인 경유 다운로드는 도입하지 않는다(결정 근거: ADR-0005).
- 차단 환경 안내에서 agent는 사용자에게 `! curl …`·`! wget …`처럼 `!` 접두어로 훅을 거치지 않고 curl/wget을 직접 실행하라고 제안하지 않는다. 파일 획득은 항상 `## 차단 환경에서 release 파일 준비`의 ① 절차(`gh release download`, 불가 시 브라우저)를 먼저 안내한다.

## 차단 환경에서 release 파일 준비

### ① 같은 release의 파일 획득

`gh` 설치와 인증(`gh auth`)이 전제다. 인증 상태를 확인한 뒤 `<tag>`를 적용할 release tag로 바꾸어 실행한다. `harness-<tag>-*`는 모든 플랫폼의 binary와 checksum sidecar를 받는 패턴이다.

```sh
gh auth status || exit 1
target_version='<tag>'
asset_dir=$(mktemp -d) || exit 1
asset_dir=$(cd "$asset_dir" && pwd) || exit 1
gh release download "$target_version" --repo dandihera/harness-helm-release \
  --pattern "h2-install-${target_version}.zip" \
  --pattern "harness-${target_version}-*" --dir "$asset_dir" || exit 1
printf 'tag=%s\nH2_HARNESS_RELEASE_BASE=file://%s\n' "$target_version" "$asset_dir"
```

`gh` 미설치·미인증 또는 다운로드 차단 시 브라우저에서 `https://github.com/dandihera/harness-helm-release/releases/tag/<tag>`를 열고 Notes의 필요 파일 목록(zip·대상 OS/arch binary·sha256)을 같은 로컬 디렉터리에 저장한다. 브라우저도 접근할 수 없으면 접근 가능한 환경에서 받은 파일을 옮긴다. 다운로드 실패나 파일 누락 상태에서는 ②로 진행하지 않는다.

### ② 로컬 base로 doctor 재실행

같은 tag의 zip·대상 binary·sha256이 모두 있는지 확인한 뒤, agent에게 `H2_HARNESS_RELEASE_BASE=file:///abs/local/dir`(①에서 출력된 실제 절대경로)를 사용하도록 요청하고 `/h2:doctor --version <tag>`를 호출한다. 원래 target과 `--dry-run`·`--backup`·`--allow-non-git` 선택도 유지한다. 슬래시 명령은 셸 실행 파일이 아니며, 앞선 일회성 셸의 `export`가 후속 호출에 유지된다고 가정하지 않는다.

agent는 각 Bash 호출에서 동일한 base·tag·target을 다시 명시한다. Step 2 zip 준비에는 다음 **로컬 전용** 명령을 사용하고, 출력된 `TMP_PKG` 경로를 후속 호출에 그대로 치환한다.

```sh
release_base='file:///abs/local/dir'
target_version='<tag>'
TMP_PKG=$(mktemp -d) || exit 1
cp "${release_base#file://}/h2-install-${target_version}.zip" "$TMP_PKG/pkg.zip" || exit 1
unzip -q "$TMP_PKG/pkg.zip" -d "$TMP_PKG/pkg" || exit 1
printf 'TMP_PKG=%s\n' "$TMP_PKG"
```

dry-run과 사용자 Apply 확인 뒤의 적용 호출 모두 같은 base를 전달한다. `<TMP_PKG>`·`<target>`은 실제 경로로 치환하고 `[--backup]`은 요청된 경우에만 넣는다. `--dry-run` 요청이면 첫 호출 결과를 출력하고 종료하며, 기존 업데이트/cleanup 확인과 Apply/Cancel 절차를 생략하지 않는다.

```text
H2_HARNESS_RELEASE_BASE='file:///abs/local/dir' sh '<TMP_PKG>/pkg/h2-update.sh' --target '<target>' --dry-run [--backup]
H2_HARNESS_RELEASE_BASE='file:///abs/local/dir' sh '<TMP_PKG>/pkg/h2-update.sh' --target '<target>' [--backup]
```
