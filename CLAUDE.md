# mycool0905.github.io

김완기의 개인 사이트예요. GitHub Pages가 `master` 브랜치를 Jekyll로 빌드해서 https://mycool0905.github.io 에 배포해요.

## 사이트 구성

| 메뉴 | 주소 | 파일 |
| --- | --- | --- |
| 프로필 (메인) | `/` | `index.md` |
| 미니게임 목록 | `/games/` | `games/index.html` + `_data/games.yml` |
| Study (예전 블로그 글) | `/study/` | `study.html` (`layout: home`이 `_posts` 목록을 그림) |

- 예전 주소 `/archive/`는 `archive.html`이 `/study/`로 바로 넘겨 줘요(외부 링크 보호용). 지우지 않아요.

- 왼쪽 사이드바 메뉴는 `_config.yml`의 `plainwhite.navigation`에서 정해요.
- 테마는 `remote_theme: thelehhman/plainwhite-jekyll`이고, `_layouts`, `_includes`, `_sass`, `assets`에 있는 파일이 테마 파일을 덮어써요. 화면을 바꿀 땐 이 로컬 파일을 고쳐요.
- 스타일 진입점은 `assets/css/style.scss`예요. 미니게임 목록 카드 스타일은 `_sass/games.scss`에 있어요.
- 다크 모드는 `body.dark` 클래스와 `theme` 쿠키로 동작해요(`assets/js/darkmode.js`). `_sass/dark.scss`의 `.dark *` 규칙이 모든 요소의 배경을 덮으니, 새 컴포넌트에는 `.dark .컴포넌트` 규칙을 따로 줘요.

## 미니게임 추가하는 법

1. `games/<게임-slug>/index.html`에 게임을 만들어요.
   - Jekyll front matter(`---`) 없이 HTML/CSS/JS만으로 독립 실행되게 만들어요. 그래야 Jekyll이 그대로 복사하고, 로컬에서 정적 서버만으로도 테스트할 수 있어요.
   - 상단에 `/games/`로 돌아가는 링크를 둬요.
   - 사이트 다크 모드를 따르도록 `theme` 쿠키를 읽어 `body.dark`를 붙여요(`games/minesweeper/index.html` 참고).
   - PC(마우스·키보드)와 모바일(터치) 둘 다 되게 하고, 375px 너비에서 레이아웃을 확인해요.
   - `localStorage` 키는 `<게임-slug>-` 접두사를 붙여 게임끼리 겹치지 않게 해요.
2. `_data/games.yml`에 항목을 추가해요(`title`, `description`, `url`, `icon`, `tags`). 목록 페이지 카드는 이 파일로 자동 생성돼요.
3. 외부 서버가 필요한 기능(온라인 랭킹, 멀티플레이)은 GitHub Pages에서 돌아가지 않아요. 필요하면 Firebase·Supabase 같은 외부 서비스를 써요.

## 로컬 확인

- 게임만 볼 때: 저장소 루트를 아무 정적 서버로 띄우고 `/games/<slug>/`를 열어요.
- 사이트 전체(Jekyll) 빌드: Ruby 3.3(`C:\Ruby33-x64`)과 `github-pages` gem이 설치되어 있어요. 저장소의 `Gemfile`은 테마 gemspec용이라 로컬 빌드에 쓰지 않아요.

  ```powershell
  $env:JEKYLL_NO_BUNDLER_REQUIRE = "true"
  jekyll serve --config "_config.yml,_config.local.yml"
  ```

  - `_config.local.yml`은 커밋하지 않는 로컬 전용 파일로, 내용은 `plugins: [jekyll-seo-tag, jekyll-remote-theme]` 한 줄이에요(GitHub Pages는 remote theme 플러그인을 자동으로 켜지만 로컬은 아님).
  - 원격 테마를 내려받으므로 인터넷이 필요해요.
  - Git은 `C:\Program Files\Git\cmd`에 설치되어 있어요. 오래된 터미널에서 `git`이 안 잡히면 새로 열어요.

## 작업 규칙

- `master`에 push하면 바로 배포돼요. 작업은 브랜치에서 하고 PR로 합쳐요.
- PR은 GitHub CLI로 만들어요. `gh`는 `C:\Program Files\GitHub CLI\gh.exe`에 설치되어 있고 `mycool0905` 계정으로 로그인되어 있어요(git push 인증도 `gh`가 처리).
  - `gh`가 git을 찾지 못하면 PATH에 `C:\Program Files\Git\cmd`를 먼저 넣어요.
  - 예: `gh pr create --base master --head <브랜치> --title "..." --body-file <파일>`
  - 제목·본문은 한국어로 쓰고, 본문에는 요약·변경 사항·검증한 것/못 한 것을 적어요.
  - 검증을 마치고 PR을 만들면 따로 묻지 않고 바로 머지(`gh pr merge --merge --delete-branch`)하고, GitHub Pages 빌드가 성공했는지와 실제 사이트에 반영됐는지까지 확인해요. 검증에 실패했거나 확인 못 한 부분이 있으면 머지하지 말고 먼저 알려요.
- `.gitignore`에 `/_posts/`가 들어 있어서 새 글 파일은 `git add -f`로 추가해야 해요(기존 글은 이미 추적 중이라 영향 없음).
- 기존 글(`_posts`)의 주소는 외부 링크·검색 노출이 있으니 permalink를 바꾸지 않아요.
- 사용자와는 한국어로 소통해요.
