##Product review service through mobile barcode scanning technology (Our Graduation Project)
***
###**1. 연구 필요성 및 문제점**

인터넷의 보급과 통신 기술의 발달로 사람들은 다양하고 많은 정보들을 쉽게 접할 수 있게 되었으며, 멀티미디어의 발달로 일방적인 정보전달이 아닌 서로간의 정보를 상호작용하는 시대에 살게 되었다. 이는 소비시장에도 영향을 주었다. 소비자는 상품에 대한 실질적인 정보를 알고 싶은 갈증이 커졌으며, 기업은 소비자의 심리를 정확하게 파악해 상품의 품질을 향상 시킬 필요가 생겼다.

상품 관점에서 일반적으로 상품에 관한 정보를 담고 있는 것으로 barcode가 대표적이며, barcode에는 기본적으로 국가,제 조업체,상품,검증 등과 같은 일반적인 정보를 담고 있다. 하지만 소비자는 barcode가 가지고 있는 기본적인 정보 뿐 만 아니라, 실질적인 콘텐츠를(상품리뷰,상품평) 제공 받고 싶어 한다.

따라서 기존에 소비자에게 학습된 바코드를 통해 소비자는 친숙하게 모바일디바이스를 이용, barcode를 직접 인식하여 barcode의 기본적인 정보 뿐 만 아니라 상품에 대한 실질적인 콘텐츠를 제공받을 수 있는 커뮤니티 장을 제공하는 것이 우리의 목표이자 연구이다.
***


###**2. 연구내용과 방법**

모바일디바이스는 Zxing 바코드 스캔 라이브러리에서 제공되는 barcode 스캔 기술을 이용하여 검은색과 하얀색 bar의 간격으로 표현되는 아날로그 신호를 영상인식을 거쳐 디지털 디바이스가 인식할 수 있는 디지털 신호로 변환시키고 해당 콘텐츠에 접근한다.

<img src=https://github.com/Limky/Graduation/blob/master/Documentations/image/picture%201.PNG>
<p align="center">
그림 1. Mobile Barcode Scan을 통한 시스템 구조
</p>
  
변환된 디지털신호는 barcode의 고유한 번호로 추출되어 해독되고, 그림 1.에서 소비자 flow와 같이 고유한 바코드 번호는 다시 서버와 데이터베이스로부터 해당상품의 콘텐츠를 load 할 수 있는 key값으로 사용된다.

또한 연구 방법으로 기존의 바코드 연구를 토대로 barcode 값이 지역, 타 상품과 무관하게 고유하다는 특징을 이용, 새로운 barcode를 생성을 하지 않고 기존에 발행되는 barcode를 사용하여 시스템 구현에 드는 resource 부담을 현저히 줄였다.
***


###**3. 결론 및 향후 연구**

기존의 소비자들은 barcode에 있는 정보를 사용하지 못하는 구조와 다르게 application이 제공하는 barcode 인식 기능을 통해 커뮤니티에서 다른 소비자들이 작성 한 실질적인 contents를 제공 받도록 하였고, 기존의 상품에 대한 실질적인 contents 없이 행해졌던 불확실한 소비와 달리 커뮤니티에서 제공 하는 contents를 통해서 더 합리적인 소비를 할 수 있도록 도움을 줄 수 있다. 반면 기업은 커뮤니티에 작성 된 해당 기업의 상품에 대한 contents를 확인하고 그 상품과 같은 범주에 있는 경쟁 상품들을 비교 분석 하고, 품질을 소비자의 기호에 맞게 향상 시킬 수 있다. 

향후 빅 데이터 기술과 융합되어 소비시장에 하나의 소비지표로 발전할 수 있으며, barcode가 발행되어있는 모든 상품 범주로 확대 되며, 그 활용도는 대단히 클 것이다.
***



#### 참고문헌

[ 1 ] Mobile Barcode Scan Technology([Zxing](https://github.com/zxing)) (accessed January,20 ,2016)

[ 2 ] 해외 유사 프로젝트([Purchx](http://www.purchxapp.com)) (accessed March,15,2016)

[ 3 ] Google cloud Messaging service ([GCM](https://developers.google.com/cloud-messaging/)) (accessed April,1,2016)
***