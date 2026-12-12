<h1 align="center">BidPatch</h1>

<p align="center"><strong>공공 IT 입찰 정정 비서</strong></p>

<p align="center">
  나라장터에서 참여한 공고를 가져오면,<br>
  바뀐 요건과 내 서류에서 확인할 부분을 근거와 함께 보여줍니다.
</p>

<p align="center">
  <a href="https://aifactory.space/ko/competitions/9326">2026 LangChain Personal Agent Hackathon</a>
</p>

<p align="center">
  <a href="#사용-흐름">사용 흐름</a> ·
  <a href="#실제-공고-사례">실제 공고 사례</a> ·
  <a href="#시스템-구조">시스템 구조</a> ·
  <a href="#구현과-재현">구현과 재현</a>
</p>

---

공공 IT 입찰 담당자는 정정이 나올 때마다 공고문과 첨부를 다시 비교합니다. 마감만 바뀌었는지, 제안서에 조건을 보완해야 하는지, 서류를 새 차수에 다시 내야 하는지에 따라 할 일이 달라집니다. BidPatch는 **내가 추적하는 공고의 전후 버전과 업로드한 서류**를 연결해, 지금 확인할 일과 그 근거를 웹 대시보드에 모읍니다.

## 사용 흐름

1. **참여 공고 가져오기**

   나라장터에 로그인한 사용자가 Chrome 확장에서 투찰 내역을 확인하고 가져올 공고를 선택합니다. 확장은 공고번호와 화면에서 확인한 공식 차수를 전달하고, Spring이 공고를 검증해 추적 등록합니다.
2. **참여 공고 추적**

   추적 중인 공고의 메타데이터와 첨부를 비교합니다. 최초 등록이나 실제 변경으로 새 버전이 저장되면 분석을 예약합니다. 변경이 없으면 점검 기록만 남깁니다.
3. **정정 전후와 최신 제출 요건 확인**

   변경된 마감·요건·제출 안내를 전후 근거와 함께 보여줍니다. 최신 체크리스트에는 해당 버전에 적용되는 서류, 기준, 기한, 제출 방법을 정리합니다.
4. **내 서류를 대조하고 제출 상태 표시**

   담당자가 BidPatch에 서류를 올리면 최신 요건에 비춰 확인할 문단과 보완 방향을 보여줍니다. 실제 제출은 담당자가 진행하고, 해당 공식 차수에서 완료한 제출 단위를 웹에 표시합니다.

**수집 일정**은 매일 **08:30 KST**입니다. MVP 명세에는 마감까지 24시간 이내인 활성 공고의 메타데이터를 한 시간 간격으로 추가 확인하는 흐름이 포함돼 있습니다. [나라장터 입찰공고정보서비스](https://www.data.go.kr/data/15129394/openapi.do)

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
    Portal["나라장터 투찰 내역"] --> Extension["Chrome 확장 · 참여 공고 가져오기"]
    Extension --> Track["Spring · 사용자별 공고 추적 등록"]
    Track --> Collect["수집기 · 공고 및 첨부 확인"]
    OpenAPI["나라장터 OpenAPI"] --> Collect
    Collect --> Version{"최초 등록 또는 실제 변경"}
    Version -->|"변경 없음"| Record["점검 기록"]
    Version -->|"저장할 버전 있음"| Originals[("공고 버전과 원문 보관")]
    Originals --> Queue["Spring · 분석 예약 및 결과 조회"]
    Upload["사용자가 웹에서 서류 업로드"] --> ReviewSet["기준 체크리스트와 검토 파일 고정"]
    ReviewSet --> Queue
    Queue -->|"분석 유형·대상 ID"| Agent["FastAPI · Deep Agents"]
    Originals -.->|"본문·첨부 읽기"| Agent
    ReviewSet -.->|"요건·업로드 파일 읽기"| Agent
    Agent -->|"상태·근거가 붙은 결과"| Result["Spring · 결과 검증 및 저장"]
    Result --> Dashboard["React · 정정 비교, 제출 체크리스트, 서류 검토"]

    classDef source fill:#eef2ff,stroke:#6557a5,color:#29204d
    classDef service fill:#e8f4fb,stroke:#4280ac,color:#173953
    classDef result fill:#e5f5ed,stroke:#438164,color:#204737
    classDef quiet fill:#f3f3f7,stroke:#888394,color:#36313d
    class Portal,OpenAPI,Upload source
    class Queue,Agent service
    class Result,Dashboard result
    class Record quiet
```

MVP 연동에서 Spring은 `POST /internal/v1/analyses`에 **분석 유형과 대상 ID**를 전달하고, FastAPI는 `202 Accepted`와 `analysisId`를 응답합니다. Agent는 공유 DB의 읽기 전용 뷰와 파일 저장소에서 기준 자료를 읽습니다. Spring은 `GET /internal/v1/analyses/{analysisId}`로 결과를 조회해 검증·저장하고, React는 Spring API로 조회합니다.

| 분석 작업 | 실행 시점 | 결과 |
| --- | --- | --- |
| `INITIAL_CHECKLIST` | 공고 버전을 처음 저장했을 때 | 전체 제출 요건과 제출 완료를 표시할 단위 |
| `REVISION` | 같은 공고의 새 버전을 저장했을 때 | 직전 저장 버전과의 차이, 전후 근거, 최신 전체 체크리스트와 제출 단위 |
| `DOCUMENT_REVIEW` | 준비된 체크리스트에 새 서류를 연결했을 때 | 고정된 파일 묶음의 요건별 검토 결과, 수정 방향, 공고·문서 근거 |

공식 차수와 내부 저장 버전을 각각 기록하므로, 같은 공식 차수에서 첨부가 바뀐 경우에도 새 저장 버전을 비교할 수 있습니다. 문서 검토의 `MISSING`은 **검토한 파일에서 요건을 확인할 수 없음**을 뜻합니다. 제출 완료는 공고 차수별로 담당자가 직접 표시합니다.

## 구현과 재현

| 구성 | 담당 영역 | 현재 확인한 범위 |
| --- | --- | --- |
| [BidPatch-Client](https://github.com/BidPatch/BidPatch-Client) | React · TypeScript · Vite 웹 화면 | 프론트엔드 초기 구성 |
| [BidPatch-Server](https://github.com/BidPatch/BidPatch-Server) | Spring Boot · JPA · MySQL 공고 수집과 업무 상태 관리 | 공고 버전, 체크리스트, 문서 검토, 제출 표시를 저장할 데이터 모델 기반 |
| [BidPatch-AIAgent](https://github.com/BidPatch/BidPatch-AIAgent) | Python · FastAPI · LangChain Deep Agents 분석 | [초기 PR #2](https://github.com/BidPatch/BidPatch-AIAgent/pull/2)로 비동기 API, 로컬 정정 분석, PDF·DOCX 로더, 테스트 통합 |

현재 재현 가능한 Agent 경로는 **원문 파일 → 정정 분석 준비 → 상태·결과 조회**입니다. 실제 유네스코 공고 PDF·DOCX 6개에서 원문을 추출했고, 정정 제안요청서 표에서 `SFR-009` 근거를 확인했습니다. **로컬 테스트 13개**와 모의 모델 응답을 사용한 API 흐름을 검증했습니다. [Agent 실행 및 테스트](https://github.com/BidPatch/BidPatch-AIAgent/blob/main/agent/README.md)

최종 시연을 위해 Chrome 확장 가져오기, React·Spring·FastAPI 통합, 공유 DB·파일 저장소 연결, 최초 체크리스트와 업로드 서류 검토 실행, 실제 모델의 요건 판정을 검증합니다. 현재 PDF·DOCX 파서는 추출 가능한 본문 텍스트를 기준으로 합니다.

## 해커톤 검증 계획

이 프로젝트의 대상은 **공공 IT 입찰에 참여한 업체의 제안 담당자 한 명**입니다. 매일 첫 점검에서 자기 공고의 변경과 필요한 조치를 먼저 확인하도록 설계했습니다. 공고 버전 저장 또는 서류 갱신이 분석 이벤트이며, 공개 원문을 읽는 Deep Agents가 판단을 수행합니다. 실시간 수집과 같은 판단 흐름을 로컬 이벤트 재생으로도 재현할 수 있습니다. [대회 최소 구현 범위](https://aifactory.space/ko/competitions/9326)

| 심사 기준 | 배점 | BidPatch에서 보여줄 결과 |
| --- | ---: | --- |
| 실제 유용성 | 30 | 정정공고 비교부터 근거 확인까지, 담당자의 검토를 포함한 처리 시간과 남은 조치 |
| 판단 정확성 | 25 | 마감 변경·요건 추가·미반영을 구분하고, 변경 없음과 반복 요건에 대한 불필요한 개입을 억제하는 실행 |
| 작업 완수 | 20 | 공고 등록부터 Deep Agents의 원문 조회, 결과 검증, 웹 체크리스트 확인까지 이어지는 실행 |
| 개인화 | 15 | **같은 공고와 체크리스트**에서 업로드한 제안서의 내용만 달라졌을 때 검토 결과가 달라지는 비교 |
| 통제·추적 | 10 | 입력 버전, 원문 위치, 도구 호출, 결과 또는 보류 사유를 확인하고 담당자가 차수별 제출 표시를 직접 관리 |

공식 제출 마감은 **2026년 12월 21일 20:00 KST**입니다. 설명서 10쪽, 3분 이내 시연 영상, 재현 가능한 고정 소스와 예제, 핵심 실행 기록 5건 이상을 준비합니다. [대회 심사 및 제출 안내](https://aifactory.space/ko/competitions/9326)
