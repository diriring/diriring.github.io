# 백엔드 개발 노트
Chirpy 7.6.0, Jekyll 4.4.x, Ruby 3.3.x를 사용한다. 홈과 분류 탭은 index.html과 _tabs/, 게시물은 _posts/, 설정은 _config.yml에 있다. 글이 생기면 해당 카테고리와 태그가 목록에 나타난다.

## macOS에서 미리보기
Ruby 3.3.x가 이미 있다면 해당 Ruby를 활성화한다. Homebrew를 쓰는 경우 아래처럼 현재 터미널에서만 경로를 설정할 수 있다.

```sh
brew install ruby@3.3
export PATH="$(brew --prefix ruby@3.3)/bin:$PATH"
ruby -v
bundle config set --local path vendor/bundle
bundle install
bundle exec jekyll serve --livereload
```
브라우저에서 http://127.0.0.1:4000 을 연다. 첫 설치 후 아래 명령으로 CI 플랫폼을 추가하고 Gemfile.lock을 함께 커밋한다.

```sh
bundle lock --add-platform x86_64-linux
JEKYLL_ENV=production bundle exec jekyll build --trace
```

## 글 작성
templates/에서 글 종류를 골라 _posts/2026-12-01-example.md 같은 이름으로 복사한다. 실제 작성일과 제목, 분류, 태그를 입력한다. 날짜가 미래면 기본 빌드에서 제외된다. 로컬 초안은 _drafts/에 두고 bundle exec jekyll serve --drafts 로 확인할 수 있다. 새 Codex 세션은 이 폴더에서 열고 학습 내용과 글 종류를 전달한다. 운영 순서는 AGENTS.md를 따른다.

## 첫 배포와 이후 운영
사용자 승인 후 계정의 기존 Pages 저장소와 기본 브랜치를 확인한다. 새 사용자 사이트라면 계정명.github.io 저장소를 만들고 _config.yml의 url에 https://계정명.github.io 를 넣는다. 프로젝트 사이트라면 baseurl에도 /저장소명 을 넣는다. GitHub Settings → Pages → Build and deployment → Source에서 GitHub Actions를 선택한다. 승인한 파일을 기본 브랜치에 push하면 .github/workflows/pages.yml이 빌드 후 배포한다. PR은 빌드 검증만 수행한다.

GitHub Settings → Emails의 인증된 주소 또는 계정 전용 noreply 주소를 git config --get user.email과 대조한다. 변경이 필요하면 이 저장소에서 git config --local user.email "계정에 연결된 주소"로 설정한다. 기여 기록에는 독립 저장소의 기본 브랜치에 반영한 커밋을 사용한다.

Actions → Pages → 해당 실행에서 첫 실패 단계를 연다. Build 오류는 같은 Ruby로 위 빌드 명령을 실행해 재현한다. Verify output 오류는 로그의 누락 경로를 확인한다. deploy 오류는 Pages의 배포 소스, 환경 보호 규칙과 워크플로 권한을 확인한다. 성공한 뒤 deploy에 표시된 주소에서 홈, 모바일 메뉴, 테마 전환, 검색, 글 목차·코드 복사, /feed.xml을 확인한다.
