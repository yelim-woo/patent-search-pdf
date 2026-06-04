# /patent-search-pdf

> 특허 전문(PDF)을 입력하면 AI가 해당 발명의 핵심 기술요소를 분석하고,
> 선행기술·유사특허 탐색용 WIPS ON 검색식을 자동 설계해
> 웹 대시보드에서 결과를 확인/편집할 수 있는 Claude Code 스킬입니다.

---

## 사용법

```
/patent-search-pdf C:\path\to\특허전문.pdf
```

---

## 실행 흐름

| 단계 | 내용 |
|:---:|------|
| 1 | `/patent-search-pdf PDF경로` 입력 |
| 2 | Read 도구로 특허 전문 인식 (한글 CID 폰트도 OK) |
| 3 | 발명의 명칭·청구항·IPC 등 핵심 구성요소 분해 |
| 4 | 선행기술 탐색용 검색식 JSON 자동 생성 |
| 5 | 웹 대시보드 자동 실행 → 브라우저에서 확인/편집 |
| 6 | 검색식 복사 → WIPS ON에서 검색 |

---

## patent-search와의 차이

| 구분 | patent-search | patent-search-pdf |
|------|---------------|-------------------|
| 입력 | 연구 주제 (텍스트) | 특허 전문 (PDF) |
| 목적 | 기술 전체 랜드스케이프 | 입력 특허의 선행기술/유사기술 탐색 |
| 분류 기준 | 기술 분야별 | 청구항 핵심 구성요소별 |
| 검색 전략 | 넓은 커버리지 | 정확한 매칭 우선 |

JSON 스키마와 대시보드 화면은 patent-search와 동일합니다.

---

## 폴더 구조

```
patent-search-pdf/
├── SKILL.md        Claude가 읽는 스킬 명세서 (수정 불필요)
├── README.md       이 파일
└── dashboard/      검색식 결과 웹 화면 (자동 실행)
    ├── app/        페이지 및 API
    ├── components/ UI 컴포넌트
    ├── lib/        유틸리티
    └── package.json
```

---

## 설치

이 저장소 URL을 Claude Code에 `이 스킬 설치해줘` 와 함께 붙여넣으면 됩니다.
`dashboard/`의 `npm install`은 최초 실행 시 자동 처리됩니다.
