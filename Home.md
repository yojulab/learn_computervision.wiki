## 컴퓨터 비전이란
- refer : https://heung-bae-lee.github.io/2020/06/22/computer_vision_01/
![](https://heung-bae-lee.github.io/image/related_in_with_computer_vision.png)

## 처리 과정
- refer : https://eehoeskrap.tistory.com/282
![](https://blog.kakaocdn.net/dn/pOWHQ/btqEbuJPnNm/QVHrv1zbqqIiuJ4uavo1Yk/img.gif)

## 기본 원리
- 삼원 자극 이론 : 원추 세포 색광 반응 모형
- 휘도 인식 : 
   + 조도 * 반사율
   + https://en.wikipedia.org/wiki/Checker_shadow_illusion
   + 인지 휘도 착시 현상 : 동시대비 효과, 마하밴드 효과 

## 영상 입력
- 표본화(Sampling) : 아날로그를 이진화로 변환
   + [Nyquist-Shannon Sampling Theory](https://en.wikipedia.org/wiki/Nyquist%E2%80%93Shannon_sampling_theorem) : 에일리싱 피하기 위한 이론
- 양자화(quantization)
- 색 정보 표현 : 흑백 or 그래이스케일(휘도만 포함), RGB(컬러), YCbCr(