## 02 RAG 판별 로직

### 📌 목적
- 사용자 입력(가게명/지점명)을 기반으로 **VectorDB(ChromaDB)에서 리뷰 문서를 검색(Retrieval)** 하고  
  검색 결과를 종합하여 **맛집/비맛집을 판별**한 뒤, **LLM이 근거 요약(Explanation)** 을 생성하는 RAG 로직 구현

---

### 🧩 판별 흐름
1) 사용자 입력 Query 수신  
2) Query 확장(관련 검색어 3개 생성)  
3) ChromaDB 유사도 검색 및 문서 취합(중복 제거)  
4) Re-ranking(가게명 일치 문서 우선)  
5) Weighted Rating 기반 평균 점수 계산  
6) 임계값 기준 맛집/비맛집 분류  
7) LLM 기반 판별 근거(긍정/부정/신뢰도) 요약 생성  

---

### ✔️ 1. Prompt 설계 (판별 근거 요약)
 평균 점수 및 분류 결과를 바탕으로 긍정/부정 요약 + 신뢰도 키워드(내돈내산/재방문 등) 중심 근거 생성

<details>
<summary>💻 code | Prompt Template</summary>
<div markdown="1">

```
explanation_prompt_template = """
'{question}'은(는) 평균 점수 {average_score:.1f}점으로 '{classification}'으로 판별되었습니다.

아래 리뷰 요약을 바탕으로, 이 판별에 대한 구체적인 이유를 긍정적, 부정적 측면에서 요약해 주십시오.
'내돈내산', '재방문' 등의 신뢰도 관련 키워드가 있다면 강조해서 언급해주세요.

리뷰 요약:
{context}

출력 형식:
'{question}'는 [{classification}]으로 판별됩니다. (평균 점수: {average_score:.1f}점)
이유:
1. 긍정적 표현 요약:
2. 부정적 표현 요약:
3. 신뢰도 판단 근거:
"""
  ```
</div> </details>



### ✔️ 2. Query Expansion (검색 성능 개선)

단일 검색어 한계를 보완하기 위해 LLM이 추가 검색어 3개를 생성

확장된 검색어로 VectorDB 검색 Recall 향상

<details> <summary>💻 code | Query Expansion</summary> <div markdown="1">

  ```
query_expansion_prompt_template = """
당신은 사용자의 검색어를 확장하여 검색 성능을 높이는 AI 어시스턴트입니다.
사용자의 원래 검색어와 관련된, 검색에 도움이 될 만한 추가 검색어 3개를 쉼표(,)로 구분하여 생성해주세요.

입력: "{question}"
출력:
"""

query_expansion_prompt = PromptTemplate.from_template(query_expansion_prompt_template)
query_expansion_chain = query_expansion_prompt | llm | StrOutputParser()
expanded_queries_str = query_expansion_chain.invoke({"question": store_name})

search_queries = [store_name] + [q.strip() for q in expanded_queries_str.split(',')]
```

</div> </details>


### ✔️ 3. Retrieval + 문서 취합 (중복 제거/Threshold 적용)

확장된 쿼리들을 사용해 ChromaDB에서 문서 검색

유사도 기준(threshold) 미만 제거 및 중복 문서 제거

<details> <summary>💻 code | Retrieval & Filtering</summary> <div markdown="1">

  
  ```
emb = OpenAIEmbeddings(
    model=config.OPENAI_EMBEDDING_MODEL,
    openai_api_key=OPENAI_API_KEY
)

db = Chroma(
    persist_directory=vectordb_path,
    embedding_function=emb
)

unique_docs = {}

for query in search_queries:
    retrieved_docs_with_scores = db.similarity_search_with_relevance_scores(
        query=query,
        k=config.RETRIEVER_SEARCH_K
    )

    for doc, score in retrieved_docs_with_scores:
        # threshold(유사도 기준) 이하 문서는 제거
        if score >= config.SIMILARITY_THRESHOLD:
            doc_key = (
                doc.page_content,
                doc.metadata.get("score"),
                doc.metadata.get("label")
            )

            # 중복 문서 제거
            if doc_key not in unique_docs:
                unique_docs[doc_key] = doc

```

</div> </details>







### ✔️ 4. Re-ranking (가게명 일치 문서 우선순위)

문서 메타데이터(extracted_name)를 활용하여 사용자 검색어(store_name)와 일치하는 문서를 우선 배치하여 판별 신뢰도를 향상
<details> <summary>💻 code | Re-ranking</summary> <div markdown="1">   
  

```
python
priority_docs = []
other_docs = []

for doc in unique_docs.values():
    extracted_name = doc.metadata.get("extracted_name", "")

    # 가게명이 포함된 문서를 우선순위로 배치
    if store_name in extracted_name:
        priority_docs.append(doc)
    else:
        other_docs.append(doc)

# 최종 순서: 우선순위 문서 + 나머지 문서
relevant_docs = priority_docs + other_docs
```
  

</div> </details>

### ✔️ 5. Weighted Rating 기반 점수 계산 (리뷰 수 보정)

리뷰 수(v)가 적은 경우 단순 평균 왜곡을 방지하기 위해 IMDb 방식 가중 평점으로 평균 점수를 산출
<details> <summary>💻 code | Weighted Rating</summary> <div markdown="1">
  
```
v = len(relevant_docs)  # 리뷰(문서) 개수

total_score = sum(doc.metadata.get("score", 0) for doc in relevant_docs)
R = total_score / v if v > 0 else 0  # 단순 평균

# 가중 평점 파라미터
m = config.MIN_REVIEW_COUNT
C = config.GLOBAL_AVERAGE_SCORE

# IMDb Weighted Rating 방식
average_score = (v / (v + m)) * R + (m / (v + m)) * C


</div> </details>

### ✔️ 6. 분류(Classification) + LLM 근거 생성

평균 점수를 임계값 기준으로 맛집/비맛집으로 분류하고, 검색된 리뷰 문서를 context로 결합하여 LLM이 판별 근거를 생성
<details> <summary>💻 code | Classification & Explanation</summary> <div markdown="1">
  ```
# 임계값 기준 맛집/비맛집 분류
classification = "맛집" if average_score >= config.SCORE_THRESHOLD else "비맛집"

# 검색된 문서 내용을 LLM 컨텍스트로 결합
context = "\n\n---\n\n".join([doc.page_content for doc in relevant_docs])

prompt = PromptTemplate(
    template=explanation_prompt_template,
    input_variables=["question", "average_score", "classification", "context"]
)

chain = prompt | llm

result = chain.invoke({
    "question": store_name,
    "average_score": average_score,
    "classification": classification,
    "context": context
})

return result.content```

</div> </details> 
