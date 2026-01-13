## 📌 목적

* 사용자 입력(가게명)을 기반으로 VectorDB(ChromaDB)에서 리뷰 문서를 검색하고,
* 검색된 리뷰들을 점수화하여 **맛집/비맛집을 판별**한 뒤,
* LLM이 **판별 근거 요약(긍정/부정/신뢰도)** 을 생성하도록 하는 RAG 로직

---

## 🧩 RAG 판별 로직 흐름

1. 사용자 입력(가게명) 받기
2. **Query Expansion**: 검색어를 3개 확장하여 검색 Recall 향상
3. ChromaDB에서 **유사도 기반 문서 검색**(Top-K) + threshold 필터링
4. 중복 문서 제거 후, **가게명(extracted_name) 일치 문서 우선 정렬(Re-ranking)**
5. 문서 메타데이터(score)로 평균 점수 계산 + **가중 평점(Weighted Rating)** 계산
6. 기준 점수 이상이면 맛집/미만이면 비맛집 판정
7. 검색된 리뷰를 context로 LLM에 전달 → 판별 이유 생성

---


---
## ✔️ 1. 프롬프트 템플릿

* 판별 결과(평균점수/맛집여부)와 검색된 리뷰 요약(context)를 바탕으로
* **긍정/부정/신뢰도 근거**를 구조화하여 출력

<details>
<summary>💻 code | explanation_prompt_template</summary>
<div markdown="1">

```python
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

</div>
</details>

---

## ✔️ 2. Query Expansion (검색어 확장)

* 사용자의 검색어와 관련된 추가 검색어 3개를 생성해
* "가게명" 단일 검색의 한계를 보완하고 검색 Recall을 높인다.

<details>
<summary>💻 code | query_expansion_prompt_template</summary>
<div markdown="1">

```python
query_expansion_prompt_template = """
당신은 사용자의 검색어를 확장하여 검색 성능을 높이는 AI 어시스턴트입니다.
사용자의 원래 검색어와 관련된, 검색에 도움이 될 만한 추가 검색어 3개를 쉼표(,)로 구분하여 생성해주세요.

예시:
- 입력: "만득이네 두루치기"
- 출력: "만득이네, 만득이네 후기, 남가좌동 만득이네"

- 입력: "스타벅스"
- 출력: "스타벅스 후기, 스타벅스 메뉴, 스타벅스 리뷰"

이제 다음 검색어에 대한 추가 검색어를 생성해주세요.
입력: "{question}"
출력:
"""
```

</div>
</details>

<details>
<summary>💻 code | 확장 쿼리 생성</summary>
<div markdown="1">

```python
query_expansion_prompt = PromptTemplate.from_template(query_expansion_prompt_template)
query_expansion_chain = query_expansion_prompt | llm | StrOutputParser()
expanded_queries_str = query_expansion_chain.invoke({"question": store_name})

search_queries = [store_name] + [q.strip() for q in expanded_queries_str.split(',')]
```

</div>
</details>

---

## ✔️ 3. 문서 검색 + 중복 제거

* ChromaDB에서 쿼리별 Top-K 문서를 가져오고
* 유사도 점수(threshold) 이상만 남긴 뒤
* (문서내용, score, label) 기준으로 중복을 제거한다.

<details>
<summary>💻 code | 검색 + threshold + 중복 제거</summary>
<div markdown="1">

```python
emb = OpenAIEmbeddings(model=config.OPENAI_EMBEDDING_MODEL, openai_api_key=OPENAI_API_KEY)
db = Chroma(persist_directory=vectordb_path, embedding_function=emb)

unique_docs = {}
for query in search_queries:
    retrieved_docs_with_scores = db.similarity_search_with_relevance_scores(
        query=query,
        k=config.RETRIEVER_SEARCH_K
    )
    for doc, score in retrieved_docs_with_scores:
        if score >= config.SIMILARITY_THRESHOLD:
            doc_key = (doc.page_content, doc.metadata.get('score'), doc.metadata.get('label'))
            if doc_key not in unique_docs:
                unique_docs[doc_key] = doc
```

</div>
</details>

---

## ✔️ 4. Re-ranking (가게명 일치 문서 우선)

* 전처리 단계에서 저장된 `extracted_name` 메타데이터를 활용해
* 사용자의 입력 가게명이 포함된 문서를 먼저 배치한다.

<details>
<summary>💻 code | re-ranking</summary>
<div markdown="1">

```python
priority_docs = []
other_docs = []
for doc in unique_docs.values():
    if store_name in doc.metadata.get('extracted_name', ''):
        priority_docs.append(doc)
    else:
        other_docs.append(doc)

relevant_docs = priority_docs + other_docs
```

</div>
</details>

---

## ✔️ 5. 가중 평점(Weighted Rating) 계산

* 검색된 문서 수(v)가 적을 때 점수가 과도하게 흔들리지 않도록
* IMDb 방식과 유사한 **가중 평균 보정**을 적용한다.

<details>
<summary>💻 code | Weighted Rating</summary>
<div markdown="1">

```python
v = len(relevant_docs)
total_score = sum(doc.metadata.get('score', 0) for doc in relevant_docs)
R = total_score / v if v > 0 else 0

m = config.MIN_REVIEW_COUNT
C = config.GLOBAL_AVERAGE_SCORE

average_score = (v / (v + m)) * R + (m / (v + m)) * C
```

</div>
</details>

---

## ✔️ 6. 맛집/비맛집 판정 + 근거 생성

* 평균 점수가 기준 이상이면 맛집, 아니면 비맛집
* 검색 문서 내용을 context로 LLM에 전달해 판별 이유를 생성한다.

<details>
<summary>💻 code | 판정 + 근거 생성</summary>
<div markdown="1">

```python
classification = "맛집" if average_score >= config.SCORE_THRESHOLD else "비맛집"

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

return result.content
```

</div>
</details>
