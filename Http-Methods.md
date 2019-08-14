* HCL은 **GET, POST, PUT, DELETE, HEAD**의 Http Method를 지원합니다.  
* 각 메소드는 _@RequestMapping_, _@DynamicURL_ 을 사용하여 Http Method를 지정합니다.
    * ex) _@RequestMapping(method=RequestMethod.GET)_, _@DynamicURL(method=RequestMethod.GET)_ 등

다음은 각 메소드별 특징 및 주의사항입니다.  
자세한 사용법은 [Examples](https://oss.navercorp.com/da-intern-2019-1h/http-client-lib/wiki/Examples)를 참고하시기 바랍니다.  

GET, DELETE, HEAD
-----
* Request Body를 포함할 수 없습니다.
* 사용할 수 없는 어노테이션
    * _@RequestBody_, _@FormUrlEncoded_, _@Field_, _@FieldMap_

### 주의사항
* HEAD HTTP Method의 경우 Response Body가 없으므로, 메소드의 리턴 타입인 CallTask<T>의 제네릭 타입이 반드시 Void 여야 합니다.

POST, PUT
-----
* Request Body를 반드시 포함해야 합니다.
* Request Body를 구성하는 방법은 **2가지**입니다.
    1. 메소드 파라미터 수준에 _@RequestBody_ 를 사용하여 데이터 객체를 넘기는 방법
    2. 메소드 수준에 _@FormUrlEncoded_ 을 추가하고, 파라미터 수준에 _@Field_ 나 _@FieldMap_ 을 사용하여 Body를 구성하는 방법

