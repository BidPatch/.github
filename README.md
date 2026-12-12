# BidPatch 공통 CI

각 앱 저장소의 `.github/workflows/ci.yml`은 이 저장소의 재사용 워크플로를 호출합니다. GitHub의 **Actions → New workflow**에서 BidPatch 템플릿을 선택하거나 [workflow-templates](workflow-templates)의 해당 YAML을 복사하고 `$default-branch`를 대상 저장소의 기본 브랜치로 바꿉니다.

| 템플릿 | 검사 |
| --- | --- |
| [Node CI](workflow-templates/bidpatch-node-ci.yml) | Node.js 22에서 의존성 설치, 린트, 등록된 테스트, 빌드, Vite 프리뷰 HTTP 응답 |
| [Spring Boot CI](workflow-templates/bidpatch-spring-ci.yml) | Java 21 및 임시 MySQL 8.4에서 Gradle 테스트와 JAR 빌드, 패키징한 서버의 HTTP 응답 |
| [FastAPI CI](workflow-templates/bidpatch-fastapi-ci.yml) | Python 3.12에서 Agent 단위 테스트와 Uvicorn의 OpenAPI HTTP 응답 |

기본 브랜치 대상 PR과 기본 브랜치에 대한 푸시에서 CI가 실행됩니다. 각 앱 저장소의 **Settings → Rules → Rulesets**에서 [공통 규칙](rulesets/ci-required.json)을 가져오면 기본 브랜치의 PR과 GitHub Actions의 `CI / Test and run` 통과가 필수로 설정됩니다. 승인 인원은 0명입니다. 필수 검사 목록에 추가하기 전에 대상 저장소에서 워크플로를 한 번 성공시킵니다.

새 런타임을 도입하면 해당 저장소의 실제 테스트와 실행 명령으로 재사용 워크플로를 추가합니다. 비공개 저장소에서 필수 검사를 적용하려면 해당 기능을 지원하는 GitHub 조직 요금제가 필요합니다.
