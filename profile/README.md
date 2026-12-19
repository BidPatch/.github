<h1 align="center">BidPatch</h1>

<p align="center"><strong>공공 IT 입찰 정정 비서</strong></p>

<p align="center">
  나라장터 공고번호를 등록하면,<br>
  바뀐 요건과 내 서류에서 확인할 부분을 원문 근거와 함께 보여줍니다.
</p>

<p align="center">
  <a href="https://bidpatch.github.io/BidPatch-Client/"><strong>웹 데모 열기 ↗</strong></a>
  &nbsp;·&nbsp;
  <a href="https://aifactory.space/ko/competitions/9326">2026 LangChain Personal Agent Hackathon</a>
</p>

<p align="center">
  <a href="#사용-흐름">사용 흐름</a> ·
  <a href="#실제-공고-사례">실제 공고 사례</a> ·
  <a href="#시스템-구조">시스템 구조</a> ·
  <a href="#구현-현황">구현 현황</a> ·
  <a href="#해커톤-검증-계획">해커톤 검증 계획</a>
</p>

---

공공 IT 입찰 담당자는 정정이 나올 때마다 공고문과 첨부를 다시 비교합니다. 마감만 바뀌었는지, 제안서에 조건을 보완해야 하는지, 서류를 새 차수에 다시 내야 하는지에 따라 할 일이 달라집니다. BidPatch는 **내가 추적하는 공고의 전후 버전과 업로드한 서류**를 연결해, 지금 확인할 일과 그 근거를 웹 대시보드와 알림으로 전달합니다.

## 사용 흐름

1. **공고번호로 추적 등록**

   로그인한 사용자가 웹의 **내 공고**에서 나라장터 입찰공고번호를 붙여 넣습니다. Spring이 조달청 OpenAPI로 공고와 최신 차수를 확인하고, 공고 본문과 첨부(HWP·HWPX·PDF·DOCX·XLSX)를 V1으로 보관합니다. 다른 사용자가 이미 수집한 공고라면 저장된 버전을 바로 연결합니다.
2. **최초 제출 체크리스트**

   AI Agent가 공고문·제안요청서·과업지시서·서식을 읽어 제출 요건을 체크리스트로 만듭니다. 항목마다 적용 조건, 필요한 서류, 기한·제출 방법과 원문 근거 위치가 붙습니다.
3. **매시간 정정 감지와 전후 비교**

   활성 추적 공고를 **매시간** 확인합니다. 차수·메타데이터·첨부 목록이 바뀌면 새 버전을 저장하고, 직전 버전과의 차이를 마감·요건·서류·자격·재제출 등으로 나눠 전후 근거와 함께 보여줍니다. 변경이 없으면 점검 기록만 남깁니다.
4. **내 서류 검토와 자동 재검토**

   담당자가 서류를 올리고 검토를 실행하면 최신 체크리스트에 대조해 항목별로 **충족 · 수정·보완 필요 · 검토 파일에서 확인되지 않음 · 확인 필요**를 표시합니다. 정정으로 새 체크리스트가 준비되면 기존 서류로 자동 재검토하고, 이전·현재 판단을 나란히 비교합니다.
5. **제출 표시와 마감 관리**

   실제 제출은 나라장터에서 진행하고, BidPatch에는 공식 차수와 제출 단위별로 완료 여부를 직접 기록합니다. 월간 캘린더에서 정정·보완·제출 마감을 한눈에 확인합니다.
6. **알림**

   정정 반영, 보완 필요 발생, 분석 완료·실패를 상단 종 아이콘의 인앱 알림으로 보여줍니다. 앱을 닫아 두어도 놓치면 안 되는 **정정 반영 · 보완 필요 · 마감 24시간 전 미제출** 소식은 이메일로 보내며, 계정 메뉴에서 수신을 켜고 끌 수 있습니다.

## 실제 공고 사례

**유네스코국제무예센터 무예 백과 DB 구축 용역** · `R26BK01503660` · 최초 공고 `000` → 첫 정정 `001`

| 웹에서 확인하는 것 | 시연 예시 | 근거 |
| --- | --- | --- |
| **마감 변경** | 입찰서류 제출이 **2026.05.22 17:00 → 05.27 17:00**으로 변경 | 첫 정정공고의 일정 표 |
| **요건 추가** | 웹 접근성 품질인증 대응이 추가됨. 관련 화면에 **KWCAG 2.2** 적용, 심사 협조와 미준수 항목 시정 조건 확인 | 정정 제안요청서 **SFR-009**, 과업지시서 **II-7** |
| **내 제안서에서 확인할 부분** | 가상 제안서의 개발 범위에 접근성 **점검**만 적혀 있다면, 기준을 적용해 **개발하는 계획**이 있는지 표시 | 공고 조항과 업로드한 제안서의 해당 문단 |
| **제출 상태** | 최신 차수에서 직접 완료 표시를 남긴 서류를 확인. 표시가 없으면 **제출 여부 미확인**으로 표시 | 공고 버전별 제출 단위와 사용자 표시 이력 |

일정과 접근성 요구는 공개 공고에 근거합니다. 제안서 내용과 검토 화면은 시연용 예시입니다. [최초 공고](https://www.unescoicm.org/ko/notice/view/288) · [첫 정정공고](https://www.unescoicm.org/ko/notice/view/290) · [과업지시서 II-7](https://www.g2b.go.kr/pn/pnp/pnpe/UntyAtchFile/downloadFile.do?bidPbancNo=R26BK01503660&bidPbancOrd=001&fileSeq=4&fileType=&prcmBsneSeCd=03#page=4)

## 시스템 구조

```mermaid
flowchart TD
    User["담당자 · 웹에서 공고번호 등록"] --> Track["Spring · 사용자별 공고 추적 등록"]
    Track --> Collect["수집기 · 공고·첨부 원본 수집"]
    Scheduler["매시간 정정 감지 스케줄러"] --> Collect
    OpenAPI["조달청 나라장터 OpenAPI<br>공고·변경이력·첨부 목록"] --> Collect
    Collect --> Version{"최초 등록 또는 실제 변경"}
    Version -->|"변경 없음"| Record["점검 기록"]
    Version -->|"저장할 버전 있음"| Originals[("공고 버전과 원문 보관")]
    Originals --> Queue["Spring · 분석 예약 및 결과 폴링"]
    Upload["사용자가 웹에서 서류 업로드"] --> ReviewSet["기준 체크리스트와 검토 파일 고정"]
    ReviewSet --> Queue
    Queue -->|"분석 유형·대상 ID"| Agent["FastAPI · Deep Agents"]
    Originals -.->|"MySQL 읽기 전용 뷰·파일 사본"| Agent
    ReviewSet -.->|"요건·업로드 파일 읽기"| Agent
    Agent -->|"상태·근거가 붙은 결과"| Result["Spring · 결과 검증 및 저장"]
    Result --> Dashboard["React · 대시보드, 정정 비교, 체크리스트, 서류 검토, 캘린더"]
    Result --> Notify["인앱 알림 · 이메일 아웃박스"]

    classDef source fill:#eef2ff,stroke:#6557a5,color:#29204d
    classDef service fill:#e8f4fb,stroke:#4280ac,color:#173953
    classDef result fill:#e5f5ed,stroke:#438164,color:#204737
    classDef quiet fill:#f3f3f7,stroke:#888394,color:#36313d
    class User,OpenAPI,Upload,Scheduler source
    class Queue,Agent service
    class Result,Dashboard,Notify result
    class Record quiet
```

Spring은 `POST /internal/v1/analyses`에 **분석 유형과 대상 ID**를 전달하고, FastAPI는 `202 Accepted`와 `analysisId`를 응답합니다. Agent는 공유 DB의 읽기 전용 뷰와 파일 저장소에서 기준 자료를 읽고, Spring은 `GET /internal/v1/analyses/{analysisId}`로 결과를 조회해 원문 근거와 대상 ID를 교차 검증한 뒤 저장합니다. React는 Spring 공개 API로 결과를 조회합니다.

| 분석 작업 | 실행 시점 | 결과 |
| --- | --- | --- |
| `INITIAL_CHECKLIST` | 공고 버전을 처음 저장했을 때 | 전체 제출 요건과 제출 완료를 표시할 단위 |
| `REVISION` | 같은 공고의 새 버전을 저장했을 때 | 직전 저장 버전과의 차이, 전후 근거, 최신 전체 체크리스트와 제출 단위 |
| `DOCUMENT_REVIEW` | 검토를 실행했거나 정정 후 새 체크리스트가 준비됐을 때 | 고정된 파일 묶음의 요건별 검토 결과, 수정 방향, 공고·문서 근거 |

공식 차수와 내부 저장 버전을 각각 기록하므로, 같은 공식 차수에서 첨부가 바뀐 경우에도 새 저장 버전을 비교할 수 있습니다. 근거는 원문 블록 ID로 위치를 복원하고, 인용을 찾지 못하면 한 번 더 검토한 뒤에도 불확실하면 **확인 필요**로 남깁니다. 문서 검토의 `MISSING`은 **검토한 파일에서 요건을 확인할 수 없음**을 뜻합니다.

## 구현 현황

MVP 공개 API **22개**와 Spring ↔ FastAPI 내부 API **2개**, 분석 3종 연동이 각 저장소 `main`에 병합됐습니다. 이후 인앱 알림, 회원가입 이메일 인증, 이메일 알림까지 확장했습니다.

| 구성 | 담당 영역 | 구현된 기능 |
| --- | --- | --- |
| [BidPatch-Client](https://github.com/BidPatch/BidPatch-Client) | React · TypeScript · Vite 웹 | 대시보드, 내 공고·공고번호 등록, 정정 전후 비교, 체크리스트와 근거 카드, 서류 업로드·검토 실행·검토 이력, 차수별 제출 표시, 월간 캘린더, 인앱 알림, 이메일 인증 가입, 이메일 알림 설정. `HttpOnly` 쿠키로 새로고침 시 세션 복원 |
| [BidPatch-Server](https://github.com/BidPatch/BidPatch-Server) | Spring Boot · JPA · MySQL · Redis | JWT 계정·이메일 인증, 조달청 OpenAPI 공고·첨부 전용 API 수집, 버전·첨부 보관, 매시간 정정 감지, 분석 예약·폴링·재시도, 정정 후 자동 재검토, 제출 표시, 인앱 알림, 이메일 아웃박스·마감 24시간 전 리마인더 |
| [BidPatch-AIAgent](https://github.com/BidPatch/BidPatch-AIAgent) | Python · FastAPI · LangChain Deep Agents | 분석 3종, MySQL 읽기 뷰 입력, PDF·DOCX·HWP 5.0·HWPX·XLSX 파서, 원문 블록 근거 연결과 누락 인용 재검토, 부분 정정의 직전·최신 근거 보존, Python 후검증, 작업 중단 복구 |
| [.github](https://github.com/BidPatch/.github) | 공통 CI | Node · Spring · FastAPI 재사용 워크플로. 세 저장소 모두 PR과 `CI / Test and run` 통과가 필수 |

**확인한 실행 경로**

- 실제 나라장터 공고 `R26BK01900414`, `R26BK01900454`, `R26BK01904561`(첨부 11건) 등의 원본 수집이 `READY`가 되고, 보관 첨부를 내려받을 수 있음을 확인했습니다.
- 실공고 `R26BK01899089`에서 **공고 등록 → 원문 수집 → Agent 분석 → 체크리스트 30개 항목 `READY`** 까지 이어지는 흐름을 실제 모델로 검증했습니다.
- 서버 테스트 212건, Agent 테스트 186건, 웹 단위 테스트 88건이 통과하며, 모든 변경은 공통 CI를 거쳐 병합됩니다.

[웹 데모](https://bidpatch.github.io/BidPatch-Client/)는 서버 없이 브라우저 메모리에서 동작하는 체험 모드입니다. 예시 공고로 정정 비교, 근거 대조, 서류 보완과 재검토 흐름을 직접 눌러 볼 수 있으며, 실제 문서 분석이나 나라장터 제출은 수행하지 않습니다. 로컬 실행 방법은 각 저장소의 README를 참고하세요.

**남은 작업**: 실제 정정공고의 전 구간 E2E, e발주 첨부 대응, 배포 환경(파일 저장소·운영 DB) 준비.

## 해커톤 검증 계획

이 프로젝트의 대상은 **공공 IT 입찰에 참여한 업체의 제안 담당자 한 명**입니다. 매일 점검에서 자기 공고의 변경과 필요한 조치를 먼저 확인하도록 설계했습니다. 공고 버전 저장 또는 서류 갱신이 분석 이벤트이며, 공개 원문을 읽는 Deep Agents가 판단을 수행합니다. 실시간 수집과 같은 판단 흐름을 로컬 이벤트 재생으로도 재현할 수 있습니다. [대회 최소 구현 범위](https://aifactory.space/ko/competitions/9326)

| 심사 기준 | 배점 | BidPatch에서 보여줄 결과 |
| --- | ---: | --- |
| 실제 유용성 | 30 | 정정공고 비교부터 근거 확인까지, 담당자의 검토를 포함한 처리 시간과 남은 조치 |
| 판단 정확성 | 25 | 마감 변경·요건 추가·미반영을 구분하고, 변경 없음과 반복 요건에 대한 불필요한 개입을 억제하는 실행 |
| 작업 완수 | 20 | 공고 등록부터 Deep Agents의 원문 조회, 결과 검증, 웹 체크리스트와 알림 확인까지 이어지는 실행 |
| 개인화 | 15 | **같은 공고와 체크리스트**에서 업로드한 제안서의 내용만 달라졌을 때 검토 결과가 달라지는 비교 |
| 통제·추적 | 10 | 입력 버전, 원문 위치, 도구 호출, 결과 또는 보류 사유를 확인하고 담당자가 차수별 제출 표시를 직접 관리 |

공식 제출 마감은 **2026년 12월 21일 20:00 KST**입니다. 설명서 10쪽, 3분 이내 시연 영상, 재현 가능한 고정 소스와 예제, 핵심 실행 기록 5건 이상을 준비합니다. [대회 심사 및 제출 안내](https://aifactory.space/ko/competitions/9326)
