Welcome to the naverWeather wiki!
-------------
# 지역 정보 조회 프로그램
 이 프로그램은 사용자에게 입력 받은 지역의 여러 정보(날씨, 맛집 등)를 알려주는 프로그램입니다.

## 실행 방식
* 사용자로부터 입력 받은 지역의 [네이버 날씨](http://weather.naver.com/rgn/cityWetrCity.nhn?cityRgnCd=CT001001) 정보를 가져옵니다.
* 출력결과:
 
![image](https://github.com/jjjunho/naverWeather/assets/129020615/d404032a-7391-4b18-917e-53ac1bf003ec)

* 날씨 정보를 알려 준 다음 해당 지역의 [네이버 여행](https://travel.naver.com/domestic/06/info) 정보를 알려준다:

![image](https://github.com/jjjunho/naverWeather/assets/129020615/09d174a7-3aae-4984-9107-d44ddd1d0454)

* 사용자가 원하는 정보를 선택받는다:

![image](https://github.com/jjjunho/naverWeather/assets/129020615/a300679f-b7b7-44ae-b020-9f3eb51e8ef3)

* 선택지를 입력하면 [네이버 검색 API](https://developers.naver.com/products/service-api/search/search.md)를 이용하여 정보를 받는다.
 
출력 예(1번을 선택해 관광지 정보를 받는다):

![image](https://github.com/jjjunho/naverWeather/assets/129020615/29e8469e-ebea-4fb1-b9a7-e5cb3b1980f5)


# 참고 오픈소스
 * [네이버 날씨 크롤링](https://github.com/norangLemon/naverWeather)

 * [네이버 검색 API](https://developers.naver.com/products/service-api/search/search.md)