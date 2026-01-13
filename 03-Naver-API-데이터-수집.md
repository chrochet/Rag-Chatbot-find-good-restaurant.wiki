### 📌 목적

- 네이버 OpenAPI(블로그 검색 API)를 활용하여 지역 + 음식 카테고리 기반 맛집 관련 블로그 리뷰 데이터수집
- 수집된 결과를 CSV 파일로 저장

![](https://velog.velcdn.com/images/rgy200/post/e5307298-df39-4444-b691-418a4f6a0fc1/image.png)

![](https://velog.velcdn.com/images/rgy200/post/8b0c9bb7-a683-48b5-bd52-14f26059c74b/image.png)


---

### 🧩 데이터 수집 흐름

.env에서 네이버 API 인증키(Client ID/Secret) 로드

지역(regions) × 카테고리(categories) 기반으로 검색 쿼리 자동 생성

추가 쿼리(명지대/남가좌동 등) 수동 포함

네이버 블로그 검색 API 호출하여 결과 수집

HTML 태그 제거 후 필요한 필드만 정리

data/naver_blog_bigdata.csv 로 저장

---
### ⚙️ 실행 방법
1) 환경 변수 준비 (.env)

프로젝트 루트에 .env 파일을 만들고 아래처럼 작성한다. 

big_data_collector

NAVER_CLIENT_ID=발급받은_CLIENT_ID
NAVER_CLIENT_SECRET=발급받은_CLIENT_SECRET

2) 실행 명령어
python big_data_collector.py


실행 후 결과 파일은 아래 경로로 생성된다.

data/naver_blog_bigdata.csv

<br><br>

---
### ✔️ 1. API 인증키


dotenv를 통해 .env 파일에서 API 키를 로드

이후 API 호출 시 Request Header에 인증키 포함 




<details>
<summary>💻 code | API 인증키 로드</summary>
<div markdown="1">

```python

from dotenv import load_dotenv
import os

load_dotenv()
NAVER_CLIENT_ID = os.getenv("NAVER_CLIENT_ID")
NAVER_CLIENT_SECRET = os.getenv("NAVER_CLIENT_SECRET")
  
```

</div>
</details>

---

### ✔️ 2. 쿼리 자동 생성 + 추가 쿼리

- 지역 목록(regions)과 카테고리 목록(categories)을 조합해 검색 -쿼리 자동 생성

- 사용자 요구에 따라 명지대/남가좌동 중심 검색어를 추가로 확장 

<details>
<summary>💻 code | 쿼리 생성</summary>
<div markdown="1">

```python
regions = ["서울", "부산", "인천", "대전", "광주"]
categories = ["보쌈", "카페", "한식", "술집", "분식", "중식", "양식"]

queries = []
for region in regions:
    for cat in categories:
        queries.append({'query': f'{region} {cat}', 'region': region, 'category': cat})

# 추가 쿼리
queries.append({'query': '명지대 부근 맛집', 'region': '서울', 'category': '맛집'})
queries.append({'query': '남가좌동 맛집', 'region': '서울', 'category': '맛집'})
queries.append({'query': '남가좌동 보쌈', 'region': '서울', 'category': '보쌈'})
queries.append({'query': '남가좌동 카페', 'region': '서울', 'category': '카페'})
queries.append({'query': '명지대 맛집', 'region': '서울', 'category': '맛집'})
```

</div>
</details>


---

### ✔️ 3. 네이버 블로그 검색 API 요청 함수 구성


query를 URL 인코딩 처리

네이버 블로그 검색 API 엔드포인트 호출

Request Header에 Client ID/Secret 포함하여 인증 

<details>
<summary>💻 code | 블로그 검색 함수</summary>
<div markdown="1">

```python
import urllib.request
import urllib.parse
import json

def search_naver_blog(query, start=1, display=100):
    encText = urllib.parse.quote(query)
    url = f"https://openapi.naver.com/v1/search/blog.json?query={encText}&display={display}&start={start}"
    
    request = urllib.request.Request(url)
    request.add_header("X-Naver-Client-Id", NAVER_CLIENT_ID)
    request.add_header("X-Naver-Client-Secret", NAVER_CLIENT_SECRET)
    
    response = urllib.request.urlopen(request)
    return json.loads(response.read().decode('utf-8'))
```

</div>
</details>

---

### ✔️ 4. 페이지네이션 기반 대량 수집 + CSV 저장

- 각 query에 대해 start=1~1000까지 100단위로 반복 호출 (최대 1000개 수집)

- 전체 결과를 DataFrame으로 만들고 CSV 저장 

<details>
<summary>💻 code | 데이터 수집 루프 및 저장</summary>
<div markdown="1">

```python

import pandas as pd
import os
from time import sleep
import re

if __name__ == "__main__":
    all_posts = []
    for q_info in queries:
        query = q_info['query']
        region = q_info['region']
        cat = q_info['category']
        print(f"🔍 '{query}' 데이터 수집 중...")

        for start in range(1, 1001, 100):  # 1~1000까지 100단위 페이지
            try:
                data = search_naver_blog(query, start=start)

                for item in data['items']:
                    title = re.sub("<[^>]*>", "", item['title'])
                    desc = re.sub("<[^>]*>", "", item['description'])
                    link = item['link']

                    all_posts.append({
                        "region": region,
                        "category": cat,
                        "title": title,
                        "description": desc,
                        "link": link
                    })

                sleep(0.7)  # API 호출 간 딜레이
            except Exception as e:
                print(f"⚠️ {query} {start} 실패: {e}")
                break

        sleep(1.5)

    df = pd.DataFrame(all_posts)
    os.makedirs("data", exist_ok=True)
    df.to_csv("data/naver_blog_bigdata.csv", index=False, encoding="utf-8-sig")
    print(f"\n✅ 총 {len(df)}건 저장 완료 (data/naver_blog_bigdata.csv)")
```

</div>
</details>

