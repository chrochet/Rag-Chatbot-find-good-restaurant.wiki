


### 📌 목적

* 전처리된 CSV 데이터를 **임베딩(Embedding)** 하여 **ChromaDB(VectorDB)** 로 저장
* 이후 Streamlit RAG 판별에서 **리뷰 문서 검색(Retrieval)** 용도로 사용
![](https://velog.velcdn.com/images/rgy200/post/68c0339b-3515-41e5-970c-730e50765f66/image.png)

---

### 🧩 처리 흐름

* CSV 로드 후 필수 컬럼 존재 여부 확인
* 검색 성능 향상을 위해 `search_text = title + description + description_clean` 생성
* `RecursiveCharacterTextSplitter`로 문서를 chunk 단위로 분할
* OpenAI Embedding 모델(`text-embedding-3-small`)로 벡터화
* ChromaDB에 persist_directory 경로로 저장

---

### ⚙️ 실행 방법

1. `.env` 설정

```python
OPENAI_API_KEY=발급받은_OPENAI_API_KEY
```

2. 실행 명령어

```python
# 기본 저장 경로: vectordb4
python embed_to_chroma.py data/naver_blog_preprocessed.csv

# 저장 경로 직접 지정
python embed_to_chroma.py data/naver_blog_preprocessed.csv vectordb4
```

---

### ✔️ 1. 입력 데이터 검증

* 전처리 결과 CSV에 필요한 컬럼이 있는지 확인 후 진행 

<details>
<summary>💻 code | 필수 컬럼 검증</summary>
<div markdown="1">

```python
required_cols = ["title", "description", "description_clean", "score", "label", "extracted_name"]
missing = [c for c in required_cols if c not in df.columns]
if missing:
    raise ValueError(
        f"❌ CSV 파일에 필요한 컬럼이 없습니다.
"
        f"- 누락된 컬럼: {missing}
"
        f"- 필요한 컬럼 전체: {required_cols}"
    )
```

</div>
</details>

---

### ✔️ 2. 검색용 텍스트 생성 (search_text)

* 문서 검색 Recall을 높이기 위해 핵심 텍스트를 하나로 결합 

<details>
<summary>💻 code | search_text 생성</summary>
<div markdown="1">

```python
df["search_text"] = (
    df["title"].fillna("").astype(str) + " " +
    df["description"].fillna("").astype(str) + " " +
    df["description_clean"].fillna("").astype(str)
)
```

</div>
</details>

---

### ✔️ 3. Chunking + 메타데이터 구성

* `chunk_size=500`, `chunk_overlap=100`으로 문서를 분할하고
* `score`, `label`, `extracted_name`를 metadata로 저장 

<details>
<summary>💻 code | chunking & metadata</summary>
<div markdown="1">

```python
splitter = RecursiveCharacterTextSplitter(chunk_size=500, chunk_overlap=100)

metadatas = [
    {"score": s, "label": l, "extracted_name": en}
    for s, l, en in zip(
        df["score"],
        df["label"],
        df["extracted_name"].fillna("").astype(str)
    )
]

docs = splitter.create_documents(
    texts=df["search_text"].tolist(),
    metadatas=metadatas
)
```

</div>
</details>

---

### ✔️ 4. 임베딩 + ChromaDB 저장

* OpenAI Embedding 모델로 벡터화 후 ChromaDB에 저장 

<details>
<summary>💻 code | Embedding & 저장</summary>
<div markdown="1">

```python
emb = OpenAIEmbeddings(
    model="text-embedding-3-small",
    api_key=OPENAI_API_KEY,
)

db = Chroma.from_documents(
    documents=docs,
    embedding=emb,
    persist_directory=persist_directory,
)

if hasattr(db, "persist"):
    db.persist()
```

</div>
</details>
