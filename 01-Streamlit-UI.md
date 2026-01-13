## 01 Streamlit UI

### 📌 목적
- 사용자가 **가게명(및 지점명)** 을 입력하면, RAG 기반 리뷰 분석 결과를 **Streamlit 화면에서 즉시 판별·요약 출력**하는 UI


---

![](https://velog.velcdn.com/images/rgy200/post/c2158986-991e-450e-872f-150bef8842c3/image.png)

![](https://velog.velcdn.com/images/rgy200/post/b82db1b7-a71f-4891-89fc-fd4ac6a4e9c5/image.png)

---



### 🧩 UI 흐름
1) 사용자 입력(가게명 / 지점명)  
2) `판별 시작` 버튼 클릭  
3) `run_rag(query)` 실행  
4) 결과 텍스트(평균점수/맛집여부/근거 요약)를 하단에 출력  

---

### ⚙️ 실행 방법 

#### streamlit run app_streamlit4.py
---


### ✅ 1. Streamlit 기본 UI 구성
- Streamlit 페이지 메타 정보 설정 (`page_title`, `page_icon`)
- 서비스 타이틀 및 사용자 안내 문구 출력
### 💻 code

<details>
<summary>Streamlit 기본 UI 구성</summary>
<div markdown="1">

```
import streamlit as st

st.set_page_config(
    page_title="맛집 판별 AI",
    page_icon="🍚",
)

st.title("🍚 맛집 판별 AI")

st.markdown("""안녕하세요! 저는 맛집 판별 AI입니다.  
판별하고자 하는 가게 이름을 입력하고 '판별 시작' 버튼을 눌러주세요.
""")

```
</div>
</details>

---
### ✅ 기능 2. VectorDB 경로 자동 설정 (환경변수 + 로컬 탐색)

- .env의 VDB_DIR 환경변수가 있으면 해당 경로를 우선 적용

- 환경변수가 없을 경우 vectordb4 / vectordb5 폴더 존재 여부로 자동 탐색

- 현재 사용 중인 벡터DB 경로를 expander UI로 확인 가능



### 💻 code
<details>
<summary>VectorDB 경로 자동 설정 (환경변수 + 폴더 탐색)</summary>
<div markdown="1">

```
  import os
import streamlit as st

VDB_DIR = os.getenv("VDB_DIR")

if VDB_DIR:
    vectordb_path = VDB_DIR
elif os.path.isdir("vectordb4"):
    vectordb_path = "vectordb4"
elif os.path.isdir("vectordb5"):
    vectordb_path = "vectordb5"
else:
    vectordb_path = None

with st.expander("⚙️ 설정(현재 사용 중인 벡터DB)"):
    if vectordb_path:
        st.write(f"✅ vectordb_path = `{vectordb_path}`")
    else:
        st.error("❌ vectordb 폴더를 찾지 못했습니다.")

```
</div>
</details>

 ---

### ✅ 기능 3. 가게명 입력 UI + 체인점 예외 처리 (지점명 추가 입력)

- 사용자로부터 가게 이름 입력을 받음

- 입력된 가게가 체인점 리스트(CHAIN_RESTAURANTS)에 포함되면 지점명 입력 UI를 추가 노출

- 최종 쿼리는 가게명 + 지점명 형태로 결합하여 RAG 판별에 전달

### 💻 code

<details>
<summary>체인점 예외 처리 입력 UI (지점명 추가)</summary>
<div markdown="1">

```
  import config

store_name = st.text_input("가게 이름", placeholder="예: 가타쯔무리, 만득이네")
branch_name = ""

if store_name in config.CHAIN_RESTAURANTS:
    branch_name = st.text_input("지점명", placeholder="예: 강남점")

final_query = store_name.strip()
if branch_name.strip():
    final_query = f"{store_name.strip()} {branch_name.strip()}"

```
</div>
</details>

---
### ✅ 기능 4. 판별 실행 및 결과 출력 (세션 상태 기반)

- 판별 시작 클릭 시 run_rag(final_query) 실행

- 입력 값이 변경되면 이전 결과 자동 초기화하여 화면 혼동 방지

- 결과 출력 영역을 하단에 고정하여 UI 안정성 확보

### 💻 code
<details>
<summary>버튼 클릭 → RAG 실행 → 결과 출력 (세션 상태 관리)</summary>
<div markdown="1">

```
  from main_v4 import run_rag

if "last_query" not in st.session_state:
    st.session_state.last_query = ""
if "last_result" not in st.session_state:
    st.session_state.last_result = ""

# 입력 바뀌면 이전 결과 삭제
if final_query != st.session_state.last_query:
    st.session_state.last_result = ""

if st.button("판별 시작"):
    with st.spinner(f"'{final_query}'에 대한 리뷰를 분석 중입니다..."):
        result = run_rag(final_query, vectordb_path=vectordb_path)
        st.session_state.last_query = final_query
        st.session_state.last_result = result

# 결과 출력 영역 고정
result_box = st.empty()
if st.session_state.last_result:
    result_box.divider()
    result_box.markdown(st.session_state.last_result)

```
</div>
</details>


