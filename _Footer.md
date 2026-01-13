  
```
v = len(relevant_docs)  # 리뷰(문서) 개수

total_score = sum(doc.metadata.get("score", 0) for doc in relevant_docs)
R = total_score / v if v > 0 else 0  # 단순 평균

# 가중 평점 파라미터
m = config.MIN_REVIEW_COUNT
C = config.GLOBAL_AVERAGE_SCORE

# IMDb Weighted Rating 방식
average_score = (v / (v + m)) * R + (m / (v + m)) * C
  
```
