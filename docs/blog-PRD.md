# 개인 개발 블로그 PRD

## 프로젝트 개요

| 항목 | 내용 |
|------|------|
| **프로젝트명** | 개인 개발 블로그 |
| **목적** | Notion을 CMS로 활용한 개인 기술 블로그 |
| **CMS 선택 이유** | Notion에서 글 작성하면 자동으로 블로그에 반영 |

---

## 주요 기능

| ID | 기능명 | 설명 |
|----|--------|------|
| F001 | 글 목록 조회 | Notion 데이터베이스에서 블로그 글 목록 가져오기 |
| F002 | 글 상세 페이지 | 개별 글 상세 페이지 표시 |
| F003 | 카테고리 필터링 | 카테고리별 글 목록 필터링 |
| F004 | 검색 기능 | 제목 및 태그 기반 검색 |
| F005 | 반응형 디자인 | 모바일/태블릿/데스크톱 대응 |

---

## 기술 스택

### 프론트엔드
- **Framework**: Next.js 15 (App Router)
- **Language**: TypeScript
- **Styling**: Tailwind CSS, shadcn/ui
- **Icons**: Lucide React

### CMS 연동
- **CMS**: Notion API
- **SDK**: @notionhq/client

### 배포
- **Platform**: Vercel

---

## Notion 데이터베이스 구조

| 필드명 | 타입 | 설명 |
|--------|------|------|
| Title | title | 글 제목 |
| Category | select | 카테고리 (예: React, Next.js, TypeScript) |
| Tags | multi_select | 태그 목록 |
| Published | date | 발행일 |
| Status | select | 상태 (초안 / 발행됨) |
| Content | page content | 본문 (Notion 페이지 블록) |

---

## 화면 구성

### 홈 페이지 (`/`)
- 최근 발행된 글 목록 카드 표시
- 카테고리 필터 버튼
- 검색 입력창

### 글 상세 페이지 (`/blog/[slug]`)
- 글 제목, 발행일, 카테고리, 태그 표시
- Notion 페이지 블록 렌더링
- 이전/다음 글 네비게이션

### 카테고리 페이지 (`/category/[name]`)
- 선택한 카테고리의 글 목록 표시

---

## MVP 범위

- ✅ Notion API 연동
- ✅ 글 목록 및 상세 페이지
- ✅ 기본 스타일링
- ✅ 반응형 디자인

### MVP 제외 항목 (추후 구현)
- 댓글 기능
- 뉴스레터 구독
- 다크모드
- RSS 피드
- 글 조회수 카운터

---

## 구현 단계

### Step 1: 환경 설정
- `@notionhq/client` 패키지 설치
- `.env.local`에 Notion API 키 및 데이터베이스 ID 설정

### Step 2: Notion 데이터베이스 연결
- Notion에서 블로그용 데이터베이스 생성
- Integration 연결 및 API 키 발급

### Step 3: 글 목록 페이지 구현
- Notion API로 발행된 글 목록 조회
- 카드 형태 UI 구현

### Step 4: 글 상세 페이지 구현
- Notion 페이지 블록 조회 및 렌더링
- 동적 라우팅 (`/blog/[id]`) 설정

### Step 5: 스타일링 및 최적화
- 반응형 레이아웃 완성
- ISR(Incremental Static Regeneration) 적용
- SEO 메타태그 설정

---

## 환경 변수

```env
NOTION_API_KEY=secret_xxxxxxxxxxxxx
NOTION_BLOG_DATABASE_ID=xxxxxxxxxxxxx
```

---

**📝 문서 버전**: v1.0
**📅 작성일**: 2026-06-21
**🎯 목표**: Notion CMS 기반 개인 기술 블로그 MVP 구현
