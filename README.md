# 소프트웨어 제품라인 (Software Product Lines)

고객과 장비 모델마다 옵션이 늘어날 때, 공통 아키텍처와 재사용 자산을 만들고 여러 제품을 계속 개발·유지하는 방법을 다루는 CMU SEI 강의입니다. 회사 보고에서는 이 자료를 활용해 **무엇을 공통으로 관리할지**, **어디에서 고객별 차이를 허용할지**, **어떤 비용과 성과를 비교할지** 설명할 수 있습니다.

[영상 강의](#영상-강의) · [대표 슬라이드](#대표-슬라이드) · [온라인 미리보기](#온라인-미리보기) · [검색용 한국어 전문 Markdown (513쪽)](./full-text-ko.md) · [한국어 PDF 다운로드](https://github.com/rage147-OwO/software-product-lines-ko/raw/refs/heads/main/software-product-lines-ko.pdf)

## 영상 강의

이 번역본과 함께 볼 수 있는 CMU SEI 공식 강의입니다. [YouTube 전체 재생목록](https://www.youtube.com/playlist?list=PLSNlEg26NNpx3qQa41eOUC3juvFOsSsEB) · [SEI 공식 모듈별 목차](https://sei.cmu.edu/library/software-product-lines-curriculum/#video)

| 먼저 볼 영상 | 다루는 내용 |
| --- | --- |
| [Module 1 · 강좌 소개](https://www.youtube.com/watch?v=v80B-zLowEo&list=PLSNlEg26NNpx3qQa41eOUC3juvFOsSsEB) | 강좌의 범위와 구성 |
| [Module 2 · 기본 개념과 용어](https://www.youtube.com/watch?v=IZPZXDGYPy0) | 제품라인의 기본 개념 |
| [Module 4 · 핵심 자산 개발](https://www.youtube.com/watch?v=tOuMFfIK8l4) | 여러 제품에 공통으로 사용하는 핵심 자산을 개발하는 방법 |
| [Module 9 · Cummins 제품라인 도입](https://www.youtube.com/watch?v=WeXzAUITMuI) | 디젤 엔진 제어 소프트웨어 제품라인 도입 사례 |

### 관련 공개 강의

- TU Braunschweig·University of Bern·University of Magdeburg 연구진의 공개 강의입니다. 강의 영상, 슬라이드와 연습 문제가 제공됩니다. [Course on Software Product Lines 재생목록](https://www.youtube.com/playlist?list=PL4hJhdKDPIxha8So7muX2zfNUU8NBoiu3) · [강의 자료 저장소](https://github.com/TUBS-ISF/Course-on-Software-Product-Lines)
- Chalmers·University of Gothenburg 강의의 피처 모델 분석 영상입니다. 강의 페이지에 가변성 구현 자료와 동적 가변성 실습도 있습니다. [Feature Model Analysis 영상](https://www.youtube.com/watch?v=qgjPcjSLfG8) · [TDA 594 / DIT 593 강의 페이지](https://greg4cr.github.io/courses/fall21tda594/index.html)

## 보고 준비를 위해 먼저 볼 쪽

| 쪽 | 강의 내용 | 설비 SW에 대입해 볼 질문 |
| --- | --- | --- |
| [29쪽](./preview/015-050-concepts.md#p029) | Cummins의 디젤 엔진 제어 SW 제품라인 사례. 개발 공수와 빌드·통합 시간의 변화가 제시됩니다. | 고객별 수정을 시작해서 장비에 적용하기까지 현재 얼마나 걸리는가? 반복 통합 작업은 어디에 있는가? |
| [36쪽](./preview/015-050-concepts.md#p036) | 소프트웨어 제품라인의 정의와 공통 핵심 자산의 역할입니다. | 같은 제품라인으로 묶을 장비는 어디까지인가? 공통 기능과 고객별 차이를 무엇으로 정의할 것인가? |
| [66쪽](./preview/051-070-economics.md#p066)–[68쪽](./preview/051-070-economics.md#p068) | 아키텍처, 컴포넌트, 시험 자산에 드는 투자와 제품 수에 따른 비용 구조를 설명합니다. | 공통화에 드는 초기 비용과 옵션 추가·회귀시험·현장 유지보수에서 줄일 비용을 각각 측정할 수 있는가? |
| [85쪽](./preview/071-104-essential-activities.md#p085)–[88쪽](./preview/071-104-essential-activities.md#p088) | 제품라인 범위, 핵심 자산 기반, 제품별 생산 계획을 설명합니다. | 옵션 정의, 호환성 규칙, 시험 항목을 어느 자산에 두고 누가 유지할 것인가? |
| [143쪽](./preview/113-160-engineering.md#p143) | 제품라인 아키텍처를 정의하는 실무와 적용 사례입니다. | 공통 제어 흐름에서 가변 동작을 어떤 인터페이스로 붙일 것인가? |
| [302쪽](./preview/292-311-cummins-results.md#p302) | Cummins의 정량 결과와 도입 후 교훈입니다. | 시범 적용 전후에 비교할 공수, 통합 시간, 재검증 범위를 어떻게 기록할 것인가? |

## 대표 슬라이드

이미지를 누르면 해당 쪽의 본문과 큰 이미지를 볼 수 있습니다.

| 제품라인 개념과 운영 | 사례와 적용 |
| --- | --- |
| [![소프트웨어 제품라인의 정의](./pages/036.webp)](./preview/015-050-concepts.md#p036)<br>**36쪽 · 제품라인의 정의** | [![Cummins 디젤 엔진 제어 시스템 사례](./pages/029.webp)](./preview/015-050-concepts.md#p029)<br>**29쪽 · Cummins 디젤 엔진 제어 사례** |
| [![제품 수에 따른 누적 비용과 손익분기점 그래프](./pages/068.webp)](./preview/051-070-economics.md#p068)<br>**68쪽 · 도입 비용과 손익분기점** | [![Cummins 제품라인의 정량 성과](./pages/302.webp)](./preview/292-311-cummins-results.md#p302)<br>**302쪽 · Cummins 도입 성과** |
| [![제품라인의 세 가지 필수 활동](./pages/078.webp)](./preview/071-104-essential-activities.md#p078)<br>**78쪽 · 핵심 자산 개발, 제품 개발, 관리** | [![제품라인 아키텍처 요구사항 정의의 적용 예](./pages/143.webp)](./preview/113-160-engineering.md#p143)<br>**143쪽 · 아키텍처 요구사항 도출 예** |
| [![제품라인의 핵심 자산 기반](./pages/086.webp)](./preview/071-104-essential-activities.md#p086)<br>**86쪽 · 공통 핵심 자산의 범위** | [![개인용 오디오 시스템의 속성과 제품 매트릭스](./pages/175.webp)](./preview/161-202-technical-management.md#p175)<br>**175쪽 · 속성·제품 매트릭스로 범위 정의** |
| [![핵심 자산을 활용한 제품 개발 과정](./pages/093.webp)](./preview/071-104-essential-activities.md#p093)<br>**93쪽 · 핵심 자산에서 제품을 만드는 과정** | [![제어 채널 툴킷 아키텍처의 변형 지원](./pages/352.webp)](./preview/342-374-cct-engineering.md#p352)<br>**352쪽 · 제어 채널 툴킷의 변이 지원** |
| [![제품라인 채택 로드맵에서 고려할 변형](./pages/486.webp)](./preview/480-495-adoption-roadmap.md#p486)<br>**486쪽 · 조직의 도입 로드맵** | [![처음 제품라인을 도입할 때의 콜드 스타트 패턴](./pages/441.webp)](./preview/417-447-patterns-production.md#p441)<br>**441쪽 · 첫 제품라인 도입 패턴** |

## 고객별 옵션이 늘어날 때 검토할 설계 질문

1. **변이점의 위치** — 고객별 요구가 장비 타입, 공정 순서, I/O 구성, 상위 시스템 연동 중 어디에서 달라지는지 정리합니다. 같은 변경이 여러 장비나 고객 브랜치에 반복되는지도 확인합니다.
2. **옵션 확정 시점** — 옵션이 빌드, 배포·시운전, 작업 시작 중 언제 확정되는지 구분합니다. 실행 중 선택할 옵션은 허용 조합, 전환 조건, 실패 시 동작을 함께 명시합니다.
3. **공통 자산의 책임** — 공통 제어 흐름, 가변 모듈, 설정과 호환성 규칙, 시험 시나리오에 버전과 담당자를 지정합니다. 동일한 옵션을 여러 장비에서 바꿀 때 영향 범위와 검증 대상을 확인합니다.
4. **도입 효과의 측정** — 장비군 하나에서 자주 나오는 변경을 골라 고객별 수정 공수, 빌드·통합 시간, 현장 수정 후 다시 검증해야 하는 항목을 비교할 수 있게 기록합니다.

## 온라인 미리보기

강의 순서대로 정리했습니다. 각 구간에는 검색할 수 있는 본문과 페이지 이미지가 함께 표시됩니다.

| PDF 쪽 | 주제 및 미리보기 |
| --- | --- |
| 1–14 | [강좌 소개와 학습 목표](./preview/001-014-course-introduction.md) |
| 15–50 | [제품라인의 정의, 공통점과 변이](./preview/015-050-concepts.md) |
| 51–70 | [도입 효과, 비용과 손익분기점](./preview/051-070-economics.md) |
| 71–104 | [핵심 자산 개발, 제품 개발 및 관리](./preview/071-104-essential-activities.md) |
| 105–112 | [실무 영역 개요](./preview/105-112-practice-areas.md) |
| 113–160 | [소프트웨어 엔지니어링 실무](./preview/113-160-engineering.md) |
| 161–202 | [범위 지정과 기술 관리 실무](./preview/161-202-technical-management.md) |
| 203–235 | [도입, 역할과 조직 구조](./preview/203-235-organization.md) |
| 236–256 | [사업 타당성과 자금 조달](./preview/236-256-business-case.md) |
| 257–291 | [Cummins 사례 I · 디젤 엔진 제어 제품라인 도입](./preview/257-291-cummins-launch.md) |
| 292–311 | [Cummins 사례 II · 핵심 자산, 성과와 교훈](./preview/292-311-cummins-results.md) |
| 312–341 | [제어 채널 툴킷 사례 I · 범위와 타당성](./preview/312-341-cct-planning.md) |
| 342–374 | [제어 채널 툴킷 사례 II · 아키텍처와 변이 지원](./preview/342-374-cct-engineering.md) |
| 375–387 | [Salion 사례](./preview/375-387-salion.md) |
| 388–416 | [실무 패턴 I · 도입과 핵심 자산](./preview/388-416-patterns-assets.md) |
| 417–447 | [실무 패턴 II · 제품 부품, 빌더와 조립 라인](./preview/417-447-patterns-production.md) |
| 448–479 | [SEI 제품라인 기술 진단(PLTP)](./preview/448-479-technical-probe.md) |
| 480–495 | [제품라인 채택 로드맵](./preview/480-495-adoption-roadmap.md) |
| 496–513 | [강의 요약과 마무리](./preview/496-513-review.md) |

## 출처

Carnegie Mellon University Software Engineering Institute, *Software Product Lines* (2020). 슬라이드 순서와 도표를 유지한 한국어 번역입니다. 일부 그림 속 영문과 고유명사는 원문 표기를 유지했습니다. 원문의 본문과 삽화에는 CC BY 4.0이 적용되며 로고와 상표는 적용 범위에서 제외됩니다. [원문 강의](https://www.sei.cmu.edu/library/introduction-to-software-product-lines-course/) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)
