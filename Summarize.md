TextRank로 긍정&부정의 대표성을 띄는 상/하위 문장 추출.

# Reference

[한국어 텍스트마이닝 실습용 데이터셋과 실습 코드](https://lovit.github.io/dataset/2019/02/16/textmining_dataset/)
- 실습용 데이터셋 링크 있음.

[TextRank 를 이용한 키워드 추출과 핵심 문장 추출 (구현과 실험)](https://lovit.github.io/nlp/2019/04/30/textrank/)
- 소스코드 있고, 이거 응용하면 될듯.

[TextRank-Doc-Summary](https://github.com/wnsgml972/TextRank-Doc-Summary)
- TextRank를 이용한 문서요약시스템 구현 소스코드 깃헙.

[KR-WordRank 를 이용한 핵심 문장 추출과 ROUGE 를 이용한 요약문 성능 평가](https://lovit.github.io/nlp/2019/05/01/krwordrank_sentence/)
- TextRank를 통해서는 핵심문장이 너무 비슷한 문장만 선택되는 단점이 있다. 이를 개선하기 위해 `diversity`라는 argument를 통해 한번 선택된 문장과 매우 유사한 문장의 키워드 벡터와의 거리를 늘린다 --> '한번 선택된 문장과 매우 유사한 문장은 우선순위가 크게 밀리도록' 구현한 예제.