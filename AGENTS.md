# 백엔드 개발 노트 운영
실제로 학습한 내용과 이해 과정을 간결한 한국어로 기록한다. 학습 진도, 지원 일정, 기업명과 개인 메모는 저장소 바깥에 둔다.
1. 먼저 git status -sb, 기존 _posts, _config.yml, templates를 확인한다. 기존 글과 무관한 변경을 보존한다.
2. 기술 글은 templates/technical-post.md, 코테는 algorithm-post.md, 주간 회고는 retrospective-post.md를 복사해 _posts/YYYY-MM-DD-english-slug.md에 작성한다. title, date(한국 시각과 +0900), categories(대표 분류 하나), tags(구체적 주제 목록)를 채운다.
3. 분류는 Kotlin, Java, Spring, Database, Kafka, Kubernetes, Architecture, Algorithm, Backend, DevOps, Retrospective에서 고른다. 비슷한 태그의 철자는 기존 글에 맞춘다.
4. 학습자가 제공한 배경과 시행착오를 살린다. 모르는 경험이나 성과를 지어내지 않는다. 공식 문서의 해당 버전을 확인해 주장을 뒷받침하는 링크를 단락 끝에 붙인다. 코테는 원문 링크와 직접 정리한 접근법만 싣는다.
5. 예제는 명시한 언어 버전으로 컴파일·실행하고 경계 입력도 확인한다. 실행할 수 없으면 범위를 표시한다. 회사 코드, 내부 URL, 계정, 인증값, 로그 및 개인정보가 들어갔는지 검토한다.
6. README의 production 빌드 명령으로 검증하고 글 전문과 검증 결과를 사용자에게 보여 준다. 공개 승인 전에는 커밋·푸시하지 않는다.
7. 승인 후 git diff 및 git diff --cached를 확인하고 해당 파일만 스테이징한다. 의미 있는 단위로 커밋하고 기본 브랜치에 반영한다. 기존 글 수정, 이력 재작성, force push는 명시적 승인 없이 수행하지 않는다.
8. Actions의 build와 deploy 성공 및 게시 URL에서 글, 검색, 코드 표시를 확인한다.
