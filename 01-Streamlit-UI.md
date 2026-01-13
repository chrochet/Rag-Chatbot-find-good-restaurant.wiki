## 01 Streamlit UI

### 📌 목적
사용자가 **가게명(및 지점명)** 을 입력하면, RAG 기반 리뷰 분석 결과를 **Streamlit 화면에서 즉시 판별·요약 출력**하는 UI를 구현했습니다.  
인턴 포트폴리오 관점에서 **AI 서비스 UI 구성 경험(입력 → 추론 실행 → 결과 출력)** 을 보여주기 위한 파트입니다.

---

### ✅ 주요 기능
- **가게명 입력 UI** 제공 (예: `가타쯔무리`, `만득이네`)
- **체인점 예외 처리**: 특정 체인 리스트 포함 시 지점명 입력칸 추가
- 버튼 클릭 시 **RAG 판별 실행(run_rag)** → 결과를 화면에 출력
- **VectorDB 자동 탐색**: `vectordb4 / vectordb5` 존재 여부 확인
- `.env`의 `VDB_DIR` 환경변수로 벡터DB 경로 지정 가능
- 입력이 바뀌면 **이전 결과 자동 초기화(세션 상태 관리)**

---

### 🧩 UI 흐름
1) 사용자 입력(가게명 / 지점명)  
2) `판별 시작` 버튼 클릭  
3) `run_rag(query)` 실행  
4) 결과 텍스트(평균점수/맛집여부/근거 요약)를 하단에 출력  

---

### ⚙️ 실행 방법
```bash
streamlit run app_streamlit4.py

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