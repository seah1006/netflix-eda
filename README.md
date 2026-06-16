# 넷플릭스 콘텐츠 분석

넷플릭스에 등록된 영화·TV쇼 카탈로그를 정리하고, 무엇을·어디서·어떻게 늘려왔는지 탐색하는 데이터 분석 프로젝트.

- **데이터**: Netflix Titles (7,787편, 12개 컬럼). 출처: Kaggle `shivamb/netflix-shows` (미러: rfordatascience/tidytuesday 2021-04-20).
- **흐름**: 수집 → 전처리 → 탐색적 분석(EDA).
- **노트북**: `netflix_eda.ipynb` 하나로 위에서 아래로 재실행 가능.

## 실행

```bash
pip install -r requirements.txt
jupyter notebook   # netflix_eda.ipynb 열기 → 커널 재시작 → 전체 실행
```

## 분석 질문

1. 넷플릭스는 영화와 TV쇼 중 무엇을 더 늘려왔나? (연도별)
2. 어느 나라 콘텐츠가 많나?
3. 어떤 장르가 많나?
4. 관람등급 분포는?
5. 영화는 얼마나 길고, TV쇼는 몇 시즌짜리가 많나?
6. 넷플릭스는 신작을 올리나, 구작을 올리나? (제작→등록 시차)
7. 상위 국가들은 영화와 TV쇼 중 무엇에 치우쳐 있나?
