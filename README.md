# Legal RAG

**Korean Legal Documents · Retrieval-Augmented Generation · Local LLM**

대한민국 법령 문서를 조문 단위로 전처리하고,
사용자의 자연어 질문에 관련 법령을 검색하여
근거 기반 답변을 생성하는 한국어 법령 RAG 프로젝트입니다.

## Project Overview

법령 문서는 일반적인 자연어 문서와 달리 법령명,
조문 번호, 시행령, 시행규칙 등 고유한 구조를 가지고 있습니다.

이러한 특성을 고려하여 조문 단위 문서 분할,
메타데이터 관리, Dense Retrieval 및 Reranking을 적용하고,
로컬 LLM 기반 답변 생성 파이프라인을 구축했습니다.

## Key Results

| Metric | Result |
| --- | ---: |
| Original PDF Corpus | 5,832 |
| Indexed PDF Documents | 5,402 |
| Indexed Chunks | 160,730 |
| Initial Evaluation Questions | 40 |

인덱싱 규모는 전체 법령 구축본입니다. 초기 40문항 평가는 별도의 5,397개 PDF·120,730개 청크 스냅샷을 사용했습니다.

## System Pipeline

```mermaid
flowchart TD
    A[Legal PDF Documents] --> B[Document Preprocessing]
    B --> C[Article-level Chunking]
    C --> D[Metadata Extraction]
    D --> E[Jina Embeddings v3]
    E --> F[(ChromaDB)]

    Q[User Query] --> R[Dense Retrieval]
    F --> R
    R --> S[Reranking]
    S --> T[Context Selection]
    T --> U[Local LLM]
    U --> V[Legal Answer with References]
```

## Key Engineering Decisions

### Article-level Chunking

- 법령의 구조를 고려한 조문 단위 문서 분할
- 검색에 불필요한 PDF 구성 요소 제거
- 법령명, 조문 번호 및 원본 문서 정보 관리

### Retrieval & Reranking

- Jina Embeddings v3 기반 의미 검색
- ChromaDB 기반 벡터 저장 및 검색
- Reranker를 활용한 후보 조문의 관련성 재평가
- 의미 검색의 한계와 직접 근거 조문 누락 사례 분석

### Answer Generation

- EEVE-Korean-Instruct-10.8B 기반 로컬 추론
- LM Studio 및 LangChain 연동
- 검색된 법령 조문을 기반으로 한국어 답변 생성
- 법적 근거 표기와 근거 없는 답변 제한을 위한 프롬프트 설계

## Evaluation

초기 평가에서는 단순 질문 20개와 복합 질문 20개,
총 40개 문항을 구성했습니다. 검색에는 Jina Embeddings v3 기반 Dense Retrieval(ChromaDB Top 10)과 BGE Reranker(`BAAI/bge-reranker-base`)를 사용했습니다.

주요 검토 항목은 다음과 같습니다.

- 질문과 검색된 법령 조문의 관련성
- 직접적인 근거 조문의 포함 여부
- 답변의 근거 활용 및 내용 정확성
- 법령명과 조문 번호의 인용 정확성

평가 과정에서 의미적으로 유사한 조문이 검색되더라도
질문에 필요한 직접 근거가 누락되거나,
답변에서 조문 번호가 잘못 인용될 수 있음을 확인했습니다.

## Tech Stack

| Category | Technology |
| --- | --- |
| Language | Python |
| PDF Processing | PyMuPDF |
| Embedding | Jina Embeddings v3 |
| Vector Database | ChromaDB |
| Retrieval | Dense Retrieval |
| Reranker | 초기 40문항 평가: BGE Reranker · 별도 생성 실험: GTE Reranker |
| LLM | EEVE-Korean-Instruct-10.8B |
| LLM Serving | LM Studio |
| Framework | LangChain |
| Development | Jupyter Notebook |

## Repository Structure

| File | Description |
| --- | --- |
| file_loading.ipynb | 법령 PDF 로딩 및 전처리 실험 |
| embedding.ipynb | 임베딩 및 벡터 데이터베이스 구축 |
| generator.ipynb | 로컬 LLM 연동 및 답변 생성 |
| elasticSearch_test.ipynb | Elasticsearch 기반 Hybrid Search 초기 실험 |
| model_score_check.ipynb | 모델 답변 및 검색 결과 평가 |

Elasticsearch 기반 검색은 초기 실험이며,
최종 Dense Retrieval 구성과 구분됩니다.

## Follow-up Research

초기 Dense Retrieval의 한계를 분석한 후,
도로교통법 관련 문서를 대상으로 별도의
Hybrid Search 실험을 진행했습니다.

### Legal RAG — Hybrid Search Experiment

- 한국어 형태소 기반 BM25
- Jina Embeddings v3 Dense Retrieval + BM25
- Reciprocal Rank Fusion (RRF)
- GTE Reranker
- 검색 결과 및 답변 실패 사례 분석

[Hybrid Search Experiment Repository](https://github.com/zczc729/legal-rag-hybrid-search)

후속 Hybrid Search의 적용 및 평가 범위는 도로교통법 계열 PDF 3개에서 구축한 553개 청크입니다.

## Limitations

- 법령 개정에 따른 최신성 관리 필요
- 정확한 법령 용어 및 조문 검색의 한계
- 복합 질문의 직접 근거 검색 개선 필요
- LLM의 조문 번호 오인용 가능성
- 전체 평가셋에 대한 정량적 검색 지표 검증 부족

## Note

개인 학습 및 포트폴리오 목적으로 개발한 프로젝트입니다.
현재 저장소는 개발 과정의 실험용 Notebook을 중심으로 구성되어 있습니다.

생성된 답변은 실제 법률 자문을 대체하지 않습니다.
