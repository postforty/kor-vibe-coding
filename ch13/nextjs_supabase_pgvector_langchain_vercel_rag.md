# Next.js + Supabase(pgvector) + LangChain/LangGraph + Vercel RAG 아키텍처 구성서

## 1. 기술 스택 및 역할 (Tech Stack)
- **Frontend & Backend (Full-stack):** Next.js (App Router, TypeScript)
- **AI Orchestration & Agent Workflow:** LangChain.js (`@langchain/core`, `@langchain/openai`), LangGraph.js (`@langchain/langgraph`)
- **Database & Vector Store:** Supabase (PostgreSQL + `pgvector` extension)
- **Deployment & Hosting:** Vercel (단일 프로젝트 배포, Route Handlers 기반 서버리스 API)

---

## 2. 전체 시스템 아키텍처 흐름

```text
[Client (Next.js UI)]
       │
       ├── 1. 문서 등록 요청 (POST /api/ingest)
       │        └── Text Splitter ─▶ Embeddings API ─▶ Supabase (pgvector 저장)
       │
       └── 2. 채팅 질문 요청 (POST /api/chat)
                └── LangGraph Workflow 실행 (Streaming SSE)
                     ├── [Node 1: Retrieve] Supabase pgvector 유사도 검색
                     ├── [Node 2: Grade/Route] 검색 결과 관련성 평가 (조건부 분기)
                     └── [Node 3: Generate] 컨텍스트 기반 LLM 답변 생성
```

---

## 3. 디렉토리 구조 (Next.js App Router 기준)

```text
├── src/
│   ├── app/
│   │   ├── api/
│   │   │   ├── ingest/
│   │   │   │   └── route.ts          # 문서 청킹, 임베딩 및 Supabase 저장 API
│   │   │   └── chat/
│   │   │       └── route.ts          # LangGraph 실행 및 스트리밍 응답 API
│   │   └── page.tsx                  # 채팅 UI 페이지
│   ├── lib/
│   │   ├── supabase/
│   │   │   ├── client.ts             # 클라이언트용 Supabase 인스턴스
│   │   │   └── server.ts             # 서버용 Supabase 인스턴스 (Service Role Key)
│   │   ├── langchain/
│   │   │   ├── embeddings.ts         # 임베딩 모델 설정
│   │   │   └── vector-store.ts       # SupabaseVectorStore 래퍼
│   │   └── langgraph/
│   │       ├── state.ts              # Graph State 정의 (Annotation)
│   │       ├── nodes.ts              # retrieve, gradeDocuments, generate 노드
│   │       └── graph.ts              # StateGraph 빌드 및 컴파일
├── supabase/
│   └── schema.sql                    # pgvector 활성화, 테이블, HNSW 인덱스, 검색 RPC
├── .env.local                        # 로컬 환경 변수
└── package.json
```

---

## 4. 핵심 구성 요소 상세

### 4.1. Supabase (`pgvector`) 설정 (`supabase/schema.sql`)
- `vector` 확장 활성화
- `documents` 테이블 생성 (`id`, `content`, `metadata`, `embedding vector(1536)`)
- 빠른 검색을 위한 `HNSW` 인덱스 생성
- 유사도 검색용 RPC 함수(`match_documents`) 정의

### 4.2. 데이터 적재 파이프라인 (`POST /api/ingest`)
1. 원본 텍스트/문서 수신
2. `RecursiveCharacterTextSplitter`로 청크(Chunk) 분할
3. 임베딩 모델로 벡터 변환 후 `SupabaseVectorStore.fromDocuments()` 호출하여 DB 적재

### 4.3. LangGraph 기반 RAG 워크플로우 (`src/lib/langgraph/`)
단순 체인(Chain) 대신 **상태 기반 그래프(StateGraph)** 를 사용하여 검색 품질 제어 및 흐름 분기 처리:
- **State:** `question` (질문), `documents` (검색된 청크 배열), `generation` (최종 답변), `messages` (대화 이력)
- **Nodes:**
  - `retrieve`: 사용자 질문으로 Supabase `match_documents` 검색 수행
  - `gradeDocuments` *(선택)*: 검색된 문서가 질문과 관련 있는지 LLM으로 평가
  - `generate`: 유효한 문서 컨텍스트와 대화 이력을 조합하여 최종 답변 생성
- **Edges:** `START` -> `retrieve` -> (`gradeDocuments` 조건부 분기) -> `generate` -> `END`

### 4.4. Next.js API Route & 스트리밍 (`POST /api/chat`)
- `graph.streamEvents()` 또는 `graph.stream()`을 사용하여 토큰 단위로 `ReadableStream` 반환
- 프론트엔드에서는 `fetch`의 `body.getReader()`를 통해 실시간 타이핑 UI 구현

---

## 5. 필수 패키지 목록 (`package.json`)

```bash
npm install @langchain/core @langchain/openai @langchain/community @langchain/langgraph @supabase/supabase-js zod
```

---

## 6. 환경 변수 구성 (`.env.local` & Vercel Environment Variables)

```env
# Supabase (최신 API 키 체계)
NEXT_PUBLIC_SUPABASE_URL="https://supabase.co"
NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY="sb_publishable_..."
SUPABASE_SECRET_KEY="sb_secret_..." # 서버(Route Handler) 전용, 외부 노출 금지

# LLM & Embedding Provider
OPENAI_API_KEY="sk-..."
```

---

## 7. Vercel 배포 및 운영 체크리스트
1. **단일 프로젝트 배포:** GitHub 저장소를 Vercel에 연결하고 루트 디렉토리를 Next.js 프로젝트로 지정합니다.
2. **함수 타임아웃 설정:** LangGraph 멀티스텝 실행 시간을 고려해 Vercel 프로젝트 설정에서 Function Max Duration(Fluid Compute 활성화 시 최대 300초)을 넉넉히 확보합니다.
3. **보안 관리:** `SUPABASE_SERVICE_ROLE_KEY`와 `OPENAI_API_KEY`는 반드시 `NEXT_PUBLIC_` 접두사 없이 서버 환경 변수로만 등록합니다.
4. **무료 티어 관리:** Supabase Free 플랜(DB 500MB 한도) 사용 시 7일 비활성 일시정지 방지를 위해 필요 시 헬스체크 크론을 연동합니다.
