### Transform의 구성

일단 먼저 예시 코드를 훑어보면, 다음과 같다.

```python
from valhalla import DataExtractor, FeatureConcat, Pipeline
from valhalla.transform import *

# DataExtractor 호출
dex = DataExtractor("../data/prep/textOnly.h5")

not_brands = ['','상품상세설명 참조','기타',
              '상세설명참조','없음','알수없음',
              '자체브랜드','상세정보참조', "상세페이지참조",
              '별도표기','[상품상세설명 참조]','알수 없음',
              "상세페이지 참조","브랜드없음",'(기타)','상세설명참고']

# 전처리 파이프라인 구성
brand_pp = Pipeline([
    ('column설정', ColumnSelector('brand')),
    ('불용어제거', StopWordRemover(stop_words=not_brands)),
    ('중복제거', WordLower())
])

product_pp = Pipeline([
    ('column설정', ColumnSelector('product')),
    ('PosTokenizer', PosTokenizer())
])

tot_pp = FeatureConcat([('brand 전처리',brand_pp),
              ('product 전처리',product_pp)])

# 전처리 하기
batch = dex[:,:10]
tot_pp.transform(batch)
"""
결과
        brand	product
0		마우스 Wireless Mouse GHz game Ergonomic Design V...
1		SB 몰 스 페리 Top Sider Songfish Python 여성 Flats O...
2	오피스메인	CRG 재생 토너 캐논 LBP K K K
3		중성 펜 젤러펜 필기구 볼펜 류 볼펜 심 제브라 Refill SK
4	마이비	마이비 마이비 무형 광 아기 세탁 망 원형 M cm 빨래 망
5	꽃배달늑대와여우	평택 안중 백병원 장례식 장 화환 추천 BZ
6		스카치 초 강력 폼 양 면 테이프 대 다용 도
7		Continental CrossContact LX 스포츠 R W BSW tire
8	에트로	롯데 백화점 에트 로 토트 겸 숄더백 H
9	얀케이스	KB 청구 할인 LG 옵티머스 G 스크린 House 젤리 핸드폰 케이스 F
"""
```
위의 코드를 도식화하면 아래처럼 구성된다.
![Imgur](https://i.imgur.com/JX7XT8u.png)
DataExtractor은 이제부터 온전히, 데이터를 가져오는 역할만 하게 된다. 
그리고 pipeline은 온전히 데이터를 원하는 형태로 변형시키는 역할만 하게 된다.

이런 식으로 코드를 구성하게 되면, 간단한 클래스의 호출과 조합만으로 전처리를 구성할 수 있고,
나중에 전처리 코드 부분을 마치 
Keras나 Tensorflow의 Load&Save처럼 저장하고 로드하는 기능까지 붙일 수 있게 된다.

Keras처럼 순수 조합과 hyper parameter 변경만으로 처리할 수 있는 파이프 라인을 구축하는 것이 최종목표이다.
