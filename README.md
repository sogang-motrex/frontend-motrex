# ALL OUT | 특허 기술 검토 웹

서강대학교 캡스톤디자인Ⅱ 모트렉스 산학연계프로젝트의 사용자 화면입니다. 부품 설계자가 기술 설명과 도면으로 특허를 찾고, 청구항 조건을 검토하고, 근거와 확인 결과를 보고서로 정리합니다.

## 사용자 흐름

**설계 입력 → 특허 검색 → 청구항 비교 → 설계자 답변 → 보고서**

| 단계 | 화면 | 구현 |
| --- | --- | --- |
| 설계 입력 | `/search` | [검색 폼](components/search/SearchForm.tsx), [도면 설명 확인](components/search/ImageDescribe.tsx) |
| 특허 검색 | `/searches/[searchId]` | [검색 결과와 비교 대상 선택](components/search/SearchResultView.tsx) |
| 청구항 검토 | `/reviews/[reviewId]` | [구성요소별 근거, 조건 상태, 확인 질문과 재판정](components/compare/ComparisonView.tsx) |
| 보고서 | `/reviews/[reviewId]/report` | [보고서 미리보기와 DOCX·PDF 다운로드](components/report/ExportView.tsx) |

**시연 예시.** 인출식 모니터 청구항 1e의 판스프링은 지지 부위와 고정 위치에 대한 답변을 받은 뒤 확인 조건이 3개에서 5개로 늘어났습니다. 별도 조건인 1c의 회전 결합 상충은 보고서에 남았습니다.

## 웹 개발 환경

[.node-version](.node-version)의 Node.js 버전과 npm을 사용합니다. 앱의 검색, 비교, 문서 내보내기는 Spring Boot API와 연결됩니다. 발급된 검색·검토 ID는 실행 중인 환경의 결과 화면에서 확인할 수 있습니다.

```bash
npm ci
cp .env.example .env.local
npm run dev
```

[localhost:3000](http://localhost:3000)에서 열고, [연결 점검 화면](http://localhost:3000/health)에서 백엔드 연결을 확인합니다. `.env.local`의 `BACKEND_URL`은 기본적으로 `http://localhost:8080`이며, [Next.js 설정](next.config.ts)이 `/api` 요청을 백엔드로 전달합니다. 기존 환경 파일이 있다면 해당 설정을 사용합니다.

전체 검색과 AI 검토를 실행하려면 **조직 저장소 접근 권한**이 필요합니다. 통합 실행과 기말 시연 안내는 조직 멤버용 개요에서 확인할 수 있습니다. [sogang-motrex 조직](https://github.com/sogang-motrex)

| 명령 | 동작 |
| --- | --- |
| `npm run dev` | 개발 서버 |
| `npm run lint` | ESLint 검사 |
| `npm run build` | Next.js 빌드 |

## 소스 구조

- [`app/`](app/) — Next.js App Router의 화면과 레이아웃
- [`components/`](components/) — 입력, 비교, 보고서용 화면 구성 요소
- [`lib/api/`](lib/api/) — 검색, 비동기 작업, 비교·재판정, 내보내기 API 호출
- [`hooks/`](hooks/) — 작업 상태 확인과 화면에서 사용하는 공통 로직

기능 변경은 작업 브랜치의 PR로 합칩니다.
