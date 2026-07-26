# GGI (관광이)

> **대화로 정한 출발지와 관광지를 지도 위의 여행 경로로 보여주는 2025 관광 프롬프톤 프로젝트**

GGI(Go Go Itinerary, 관광이)는 원티드 LaaS의 API Connector와 한국관광공사 TourAPI를 연결해 여행 경로를 구성하고 시각화하는 서비스입니다. LaaS가 출발지와 선택한 관광지 정보를 서버로 전달하면, 서버는 관광지 상세 정보를 조회하고 방문 순서를 계산해 Thymeleaf 결과 페이지를 제공합니다.

> **[GGI 프로젝트 소개 페이지 바로가기](https://urvan-nomads.github.io/ggi/)**
>
> 관광이가 해결하려 한 문제와 해결 방식, 실제 작동 흐름, 2분 YouTube 데모를 한눈에 확인할 수 있습니다.

[![GGI 데모 영상](https://img.youtube.com/vi/6_-wBfjQKFU/0.jpg)](https://youtu.be/6_-wBfjQKFU?si=7j50YibX1GNmvwDa)

## ✨ 주요 기능

| 기능 | 설명 |
| --- | --- |
| LaaS 기반 연동 | Wanted LaaS의 API Connector가 출발지·관광지·완료 API를 순서대로 호출합니다. |
| 관광지 상세 조회 | 한국관광공사 TourAPI의 콘텐츠 ID로 관광지명, 주소, 좌표, 설명, 이미지를 가져옵니다. |
| 출발지 좌표 변환 | 네이버 Geocoding API로 입력 주소를 위도·경도로 변환합니다. |
| 방문 순서 계산 | 출발지에서 가까운 지점을 반복 선택하는 Haversine 기반 최근접 이웃 탐욕 방식으로 순서를 정합니다. |
| 지도·카드 시각화 | Thymeleaf 결과 화면에서 네이버 지도 마커·폴리라인과 관광지 카드를 함께 표시합니다. |

## 🧭 설계 방향

- **LaaS와 서버의 역할 분리:** 자연어 대화와 API 호출 순서 제어는 LaaS API Connector가 맡고, 서버는 출발지·관광지 상태와 결과 화면을 처리합니다.
- **빠른 결과 시각화:** 별도 데이터베이스 없이 요청 중 수집한 관광지 좌표를 메모리에 유지하고, Thymeleaf와 네이버 지도로 결과를 즉시 렌더링합니다.

## 🛠 기술 스택

| Category | 기술 |
| --- | --- |
| Backend | Java 17, Spring Boot 3.5.0, Spring Web, Spring Security |
| Frontend | Thymeleaf, HTML, CSS, JavaScript |
| Data & Storage | 별도 DB·영속 저장소 없음, 서버 메모리 |
| External Services | 한국관광공사 TourAPI, 네이버 Maps Geocoding·Web Dynamic Map, Wanted LaaS API Connector / Function Calling |
| Testing & Build | JUnit 5, Spring Boot Test, Gradle Wrapper |

## 🏗️ 시스템 아키텍처

```mermaid
flowchart TD
    subgraph ClientLayer["Client Layer"]
        User["User"]
        ChatUI["Chat UI<br/>(LaaS Sandbox)"]
        Browser["Browser UI"]
    end

    subgraph LLMPlatform["LLM Platform"]
        Playground["Playground"]
        APIConnector["API Connector"]
        FunctionCalling["Function Calling"]
    end

    subgraph Backend["GGI Server · Spring Boot"]
        RouteController["RouteController"]
        RouteService["RouteService"]
        ThymeleafSSR["Thymeleaf SSR<br/>(result.html)"]
    end

    subgraph ExternalAPIs["External APIs"]
        KoreanTourAPI["Korean Tourism API"]
        NaverMapsREST["Naver Maps REST API"]
    end

    User -->|"interacts"| ChatUI
    ChatUI -->|"user input"| Playground
    Playground --> APIConnector
    APIConnector --> FunctionCalling
    FunctionCalling -->|"calls GET /departure, /waypoint, /done"| RouteController
    RouteController -->|"delegates"| RouteService
    RouteService -->|"REST call"| KoreanTourAPI & NaverMapsREST
    RouteController -->|"renders SSR"| ThymeleafSSR
    ThymeleafSSR -->|"response"| Browser
    Browser -->|"requests tiles"| NaverMapsREST

    classDef client fill:#A9DFBF,stroke:#2E7D32,stroke-width:2px,color:#111111
    classDef llm fill:#F5B7B1,stroke:#922B21,stroke-width:2px,color:#111111
    classDef backend fill:#D6EAF8,stroke:#1B4F72,stroke-width:2px,color:#111111
    classDef external fill:#FAD7A0,stroke:#B9770E,stroke-width:2px,color:#111111

    style ClientLayer color:#111111
    style LLMPlatform color:#111111
    style Backend color:#111111
    style ExternalAPIs color:#111111

    class User,ChatUI,Browser client
    class Playground,APIConnector,FunctionCalling llm
    class RouteController,RouteService,ThymeleafSSR backend
    class KoreanTourAPI,NaverMapsREST external
```

> 현재 폴리라인과 방문 순서는 도로·교통 정보를 반영한 길찾기 결과가 아니라, 관광지 좌표를 이은 직선 및 최근접 이웃 정렬입니다.

## 📁 프로젝트 구조

```text
GGI/
├── ggi-server/
│   ├── src/main/java/urbanNomadServer/
│   │   ├── controller/          # LaaS 호출 엔드포인트
│   │   ├── service/             # TourAPI·Geocoding·경로 계산
│   │   └── dto/                 # 외부 API 응답 DTO
│   ├── src/main/resources/
│   │   ├── templates/           # Thymeleaf 결과 화면
│   │   └── static/              # CSS, JavaScript, 이미지
│   └── build.gradle
└── README.md
```

## 🚀 시작하기

### 요구 사항

- JDK 17
- 한국관광공사 TourAPI 서비스 키
- 네이버 Maps Geocoding 및 Web Dynamic Map 사용 설정
- LaaS에서 API Connector를 구성할 수 있는 Wanted LaaS 접근 권한(대화형 연동을 사용할 경우)

### 1. 저장소 내려받기

```bash
git clone https://github.com/Urvan-Nomads/GGI.git
cd GGI/ggi-server
```

### 2. 설정하기

애플리케이션은 `application.yml`에서 환경 변수를 읽습니다. 설정 구조는 [`application.yml.example`](ggi-server/src/main/resources/application.yml.example)에서 확인할 수 있으며, 실제 자격 증명은 YAML 파일에 기록하거나 커밋하지 마세요.

| 환경 변수 | 설정 키 | 용도 |
| --- | --- |
| `TOURAPI_SERVICE_KEY` | `tourapi.service-key` | 한국관광공사 TourAPI 서비스 키 |
| `NAVER_MAP_CLIENT_ID` | `naver.map.client-id` | 네이버 Maps API 클라이언트 ID |
| `NAVER_MAP_CLIENT_SECRET` | `naver.map.client-secret` | 네이버 Maps API 클라이언트 시크릿 |

실행 전 셸 환경에 값을 설정합니다.

```bash
export TOURAPI_SERVICE_KEY="발급받은_TourAPI_서비스_키"
export NAVER_MAP_CLIENT_ID="네이버_Maps_클라이언트_ID"
export NAVER_MAP_CLIENT_SECRET="네이버_Maps_클라이언트_시크릿"
```

Web Dynamic Map JavaScript 클라이언트 ID는 현재 `templates/result.html`의 지도 SDK 스크립트에서 별도로 참조합니다. 배포 환경에서는 이 값도 안전한 설정 방식으로 분리하세요.

대화형 연동을 사용한다면 LaaS 콘솔에서 아래 API Connector를 순서대로 구성합니다. LaaS 시스템 프롬프트·API Connector·RAG 설정은 이 저장소 밖에서 관리됩니다.

| 순서 | 메서드·경로 | 파라미터 | 설명 |
| --- | --- | --- | --- |
| 1 | `GET /departure` | `address` | 출발지를 주소로 설정합니다. |
| 2 | `GET /waypoint` | `contentId` | TourAPI 콘텐츠 ID에 해당하는 관광지를 추가합니다. |
| 3 | `GET /done` | 없음 | 경로를 계산하고 결과 페이지를 반환합니다. |

관광지는 출발지를 포함해 최대 11개까지 저장되며, 출발지 외 관광지는 최대 10개입니다.

### 3. 실행하기

```bash
bash ./gradlew bootRun
```

애플리케이션은 설정된 포트에서 시작합니다. 기본 설정은 `8080`입니다.

### 4. 검증하기

```bash
bash ./gradlew test
```

프로젝트는 Java 17 toolchain을 사용합니다. 시스템 기본 Java가 17보다 높은 경우에는 JDK 17을 선택한 뒤 Gradle 명령을 실행하세요.
