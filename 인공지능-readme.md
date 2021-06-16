## 1. 인공지능 모델 소개

1. Category and Attribute Predictor : 의류 카테고리/속석 분류 모델
2. In-shop : 의류 유사도 분석 모델

## 2. Setup
+ MMfashion Github 주소 : https://github.com/open-mmlab/mmfashion

```
git clone --recursive https://github.com/open-mmlab/mmfashion.git
cd mmfashion
python setup.py install
```

## 3. Backbone
https://github.com/open-mmlab/mmfashion/blob/master/docs/MODEL_ZOO.md
| 구분 | 내용 |
| ------ | ------ |
| Backbone | VGG-16 |
| Pooling | Global Pooling | 
| Loss | Cross-Entropy | 
| Top-5 Recall | 13.70 | 
| Top-5 Acc. | 99.81 | 


## 4. 이미지 데이터

+ Readme : https://github.com/open-mmlab/mmfashion/blob/master/docs/DATA_PREPARATION.md
+ 데이터 다운로드 : http://mmlab.ie.cuhk.edu.hk/projects/DeepFashion/AttributePrediction.html

## 5. 이미지 & 데이터셋 테스트
https://github.com/open-mmlab/mmfashion/blob/master/docs/GETTING_STARTED.md






