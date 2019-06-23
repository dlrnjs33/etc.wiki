### JavaScript


      # JavaScript 특징
        1. 웹 브라우저에 내장되어 있는 스크립트 언어이다.
           - JavaScript를 통해 html의 각 요소에 접근하고 제어할 수 있다.
        2. 객체지향(object oriented)프로그래밍
           - property 이름과 값을 쌍으로 구성되 관리한다.
           - property의 값을 저장하면 속성이되고, property에 함수(function)을 저장하면 행위가 된다.
        3. 인터프린트(Interpreter)방식이다.
           -컴파일 타임과 런타임이 따로 구분되어 있지 않다.
            (컴파일 방식은 구분되어 있다.)
        4. 동적이면서 약한 타입(dynamic and weak typing) 언어
           - 숫자를 넣으면 숫자 타입, 문자를 넣으면 문자타입으로 인식한다.
        5. 엔진 성능 문제를 해결하였다.
           - 서버 측에서 javascript 프로그래밍이 가능해졌다.
           - node.js 페이스북, 이베이 등에서 성공적으로 적용되면서 서버측 대규모 네트워크 어플레케이션 개발 가능한 언어임을 인정받        
             았다.
           - 웹 환경뿐만 아니라 모바일 환경까지 응용 범위를 확장하고 있다.


      # JavaScript 코드 실행 순서
        - 스크립트 코드 파싱 -> 스크립트 코드 실행 -> 함수 호출 -> 함수 파싱 -> 함수 실행


      # HTML 페이지에서의 기술 방식
      1. 인라인 스크립트 방식
         - <script> 태그 아래 자바스크립트 코드를 직접 작성
      2. 외부 스크립트 방식
         - 자바스크립트 코드를 확장자가 js인 외부 파일에 작성하고 파일 이름을 <script> 태그의 src 속성 값으로 지정한다.
      -> 외부 스크립트 내부에 인라인 스크립트는 동시에 작성할 수 없다.
         동시에 작성할 경우 인라인스크립트의 내용은 무시된다.
      3. <head> 태그 아래나 <body> 태그 아래 작성한다.
      
      
      # 문장 규칙
      1. 문장의 끝에 세미콜론(;)을 붙인다.
      2. 대소문자를 구별한다.
      3. 문장에서의 화이트 스페이스 문자는 무시된다.
      
      
      # 변수 선언
        - var 변수명 [=초기값]
          -> 초기값을 지정하지 않을 경우, 값을 저장할 때까지 그 변수는 undefinded 상태이다.
        - var 키워드를 생략 가능하지만 변수 스코프 문제가 발생할 수 있으므로 생략하지 않는 것이 좋다.
      
          ex) var a; -> undefinded
              var b,c; -> undefinded
              var d = 0;
              var e = 2, f = 4;
              var g = 6, h; -> h는 undefinded
              var i,j = 8; -> i는 undefinded
      
      
      # 식별자 규칙
      1. 첫번째 문자는 A-Z, a-z, _ , $ 만 사용 가능하다.
      2. 두번째 문자는 A-Z, a-z, _ , $, 0-9 만 사용 가능하다.
      ex) kor_score, averageScore, phone1, _amount, $val
      3. 자바스크립트 예약어 키워드는 사용할 수 없다.
      
      
      # JavaSCript는 저장되는 값에 따라 변수의 데이터 타입이 바뀐다.
        ex) var k = 10;
            var l = '문자열';
            l = 12;
            -> 가능하다.
      
      
      # 기본형 데이터 타입
        1. 숫자 : 1) 정수 값과 실수 값을 구분하지 않는다.
                  2) 모든 숫자는 IEEE 754 표준에 의해 정의된 8바이트 크기의 실수로 표현된다.
        2. 문자열(String) : 작은 따옴표나 큰 따옴표 쌍으로 문자열을 감싸 표현한다.
        3. 불리언(Boolean) : true 또는 false 값을 가진다.
        4. null : 예약어 null은 어떠한 객체도 나타내지 않는 특수한 값으로 사용한다.
        5. undefinded : 변수는 선언되었으나 값이 할당된 적이 없는 변수에 접근하거나, 존재하지 않는 객체 프로퍼티에 접근할 경우 반환      
                        되는 값이다.
      

      # JavaSCript 참조형 데이터 타입
        1. 배열(array) : 1)데이터 값들의 모음이다.
                         2)배열의 각 데이터 값에는 0부터 시작하는 인덱스라는 번호가 있어서 배열명 다음에 대괄호([])로 둘러싼 인덱 
                           스 를 써서 값을 가져올 수 있다.
        2. 객체(object) : 1) 이름이 붙는 값들의 모음이다.
                          2) 이 이름이 붙은 값들을 프로퍼티라고 한다.
                          3) 프로퍼티는 객체명 다음에 점(.)과 프로퍼티명을 붙이거나, 객체명 다음에 대괄호([])로 둘러싼 프로퍼티명 
                             의 문자열을 써서 접근할 수 있다.
        3. 함수(function) : 객체 프로퍼티에 할당될 수 있는 실행가능한 코드를 가지고 있는 데이터 타입이다.


      # JavaScript의 리터럴 
        - 리터럴이란 ? 프로그램의 코드 상에 데이터의 값을 표현하는 방식이다.
        - 숫자 리터럴, 문자열 리터럴, 배열 리터럴, 객체 리터럴, 함수 리터럴, 불리언 리터럴, undefinded와 null 리터럴이 있다.
          1. 숫자 리터럴 : Infinity와 NaN의 타입은 number이다.
          2. 객체 리터럴 : 프로퍼티명과 프로퍼티 값을 콜론(:)으로 구분한다. 각 각의 프로퍼티들은 콤마(,)로 구분한다.
          3. 함수 리터럴 : 함수도 데이터 타입의 하나로 다룰 수 있기 때문에 변수, 배열, 객체 프로퍼티에 저장할 수 있고, 다른 함수의       
                          전달인자로 넘겨줄 수 도 있다.
          4. 불리언 리터럴 : 1 )불리언 값은 산술연산에서 true는 1, false는 0로 변환된다.
                            2) 문자열 연산에서는 true는 "true"로, false는 "false"로 변환된다.
                            3) 0, undefined, null, NaN, ""은 논리연산에서 false로 변환되어 평가된다.
          5. undefined와 null : 1) undefined는 논리연산에서 false로, 산술연산에서는 NaN로, 문자열 연산에서는 "undefined"로 변환 
                                   되어 인식된다.
                                2) null은 예약어로, 논리연산에서는 false로, 산술연산에서는 0으로, 문자열에서는 "null"로 변환되어 
                                   인식된다.

  
      # 문자열 이스케이프 시퀀스
        1. \0 : 널문자
        2. \b : 백스페이스
        3. \t : 수평 탭
        4. \n : 줄바꿈 문자
        5. \v : 수직 탭
        6. \f : 폼 피드(새로운 페이지로 이동)
        7. \r : 캐리지 리턴(현재 행의 처음으로 이동)
        8. \" : 큰 따옴표
        9. \' : 작은 따옴표
        10. // : 역슬래시
      

      # Ajax : 1. Asynchronous Javascript And XML의 줄임말이다.
               2. 브라우저가 가지고있는 XMLHttpRequest 객체를 이용해서 전체 페이지를 새로 고치지 않고도 페이지의 일부만을 위한 데 
                  이터를 로드하는 기법이다.
               3. Ajax를 한마디로 정의하면 JavaScript를 사용한 비동기 통신, 클라이언트와 서버간에 XML 데이터를 주고받는 기술이라고 
                  할 수 있다.

               Ajax 동기 방식 : 요청이 들어오면 응답을 받기전까지 다음 요청을 처리하지 않는다. ex)은행업무
                               async = false (기본값 true로 비동기방식)
               Ajax 비동기 방식 : 웹페이지를 리로드하지 않고 데이터를 불러오는 방식이다.
                                 이 방식의 장점은 페이지 리로드의 경우 이미지, 스크립트 , 기타 코드등을 모두 재요청할 경우 전체 리               
                                 소스를 다시 불러와 불필요한 리소스 낭비가 발생하게 되지만
                                 비동기식 방식을 이용할 경우 필요한 부분만 불러와 사용할 수 있으므로 매우 큰 장점이 있다.
                                 서버의 처리가 완료 될때까지 기다리지 않고 처리 가능하다.
                                 (해당 기능이 데이터를 처리하는 동안 또다른 동작을 수행할 수 있다.)

               Ajax option
                       1. async (true , false)
                          : 비동기 통신 플래그로, 기본값은 true(비동기 통신)이다.
                            false(동기 통신)로 설정하면 통신에 응답이 있을 때까지 브라우저는 잠겨 조작을 받지 않는다.
               
                       2. type (GET, POST, DELETE, PUT)
                          : HTTP 통신의 종류를 설정하고, 기본값은 "GET"입니다. 
                            RESTful에 "PUT"또는 "DELETE"를 지정할 수 있지만 모든 브라우저가 지원하는 것은 아니기 때문에 주의가                
                            필요하다.

                       3. dataType (text, html, xml, json, jsonp, and script)
                          : 서버에서 반환되는 데이터 형식을 지정하고, 생략했을 경우는 jQuery MIME 타입 등을 보면서 자동으로 결정               
                            한다.
                            - xml : XML 문서
                            - html : HTML을 텍스트 데이터로. 여기에 script 태그가 포함된 경우 처리가 실행됩니다.
                            - script : JavaScript 코드를 텍스트 데이터로. cache 옵션 특히 지정이 없으면 캐시가 자동으로 비활성화               
                                       됩니다. 원격 도메인에 대한 요청의 경우 POST는 GET으로 변환됩니다.
                            - json : JSON 형식 데이터로 평가하고 JavaScript의 개체로 변환합니다.
                            - jsonp : JSONP로 요청을 부르고 callback 매개 변수에 지정된 함수 회수 값을 JSON 데이터로 처리합니다.                               
                                      (jQuery 1.2 추가)
                            - text : 일반 텍스트.
               
                       4. contentType
                          : 서버에 데이터를 보낼 때 사용 content-type 헤더의 값으로, 기본값은 "application/x-www-form-               
                            urlencoded" 대부분의 경우 이 설정으로 문제 없다.
                            option.data의 값이 JSON형태이고 서버에서도 JSON형태의 파라미터를 기대하고 있다면 적절한 http header                
                            content-type은 ‘application/json’ 이다.

                       5. success
                          : AJAX 통신이 성공하면 호출되는 Ajax Event로, 돌아온 데이터와 dataType 지정한 값 2개의 인수를 받는다.
               
                       6. complete
                          : AJAX 통신 완료될 때 호출되는 함수로, success이나 error가 호출된 후에 호출되는 Ajax Event이다.
               
                       7. beforeSend
                          : AJAX에 의해 요청이 전송되기 전에 불리는 Ajax Event로, 반환값을 false로 설정하면 AJAX 전송을 취소할                
                            수 있다.

                       8. error
                          : 통신에 실패했을 때 호출되는 Ajax Event이다.
               
                       그 외
                          - JSON.parse() : String 객체를 JSON객체로 변환한다.
                          - JSON.stringify() : JSON객체를 String 객체로 변환한다.
                            : contentType을 application/json으로 명시해줄 경우 반드시 Stringify를 해야 한다.
                              그렇지 않으면, 기본적으로 Ajax는 data값이 string이 아닐 경우 pre-process과정을 통해 data obejct를                
                              query String형태(?key=value&key=value&…)로 변경시킨다.
                              결국 서버에서는 JSON형태가 아니기에 잘못된 파라미터로 인식하고 400 error(Bad request)를 리턴한다.

              * multipart file은 ajax통신으로 할 수 없고 form submit을 통해 가능하다.


      # JSON : 1. JavaScript Object Notation의 약자로 네트워크를 통해 데이터를 주고받는 데 자주 사용되는 경량(Lightweight)의 
                  DATA 교환 형식이다.
               2. Javascript에서 객체를 만들 때 사용하는 표현식을 의미한다.
               3. JSON 표현식은 사람과 기계 모두 이해하기 쉬우며 용량이 작아서, 최근에는 JSON이 XML을 대체해서 데이터 전송 등에 많 
                  이 사용한다.
               4. 특정 언어에 종속되지 않으며, 대부분의 프로그래밍 언어에서 JSON 포맷의 데이터를 핸들링 할 수 있는 라이브러리를 제 
                  공한다.

        JSON Data구조 : 1. name/value 형태의 쌍으로 collection 타입이다. (object, record, struct(구조체), dictionary, hash         
                           table, 키가 있는 list, 또는 연상배열)
                        2. 값들의 순서화된 리스트이다. (array, vector, list, 또는 sequence)
                        3. object는 { 로 시작하고 } 로 끝내어 표현하고 각 name 뒤에 : (colon)을 붙이고 , (comma)로 name/value 
                           쌍들 간을 구분한다. (name/value 쌍들의 비순서화된 SET)
                        4. array는 [ 로 시작해서 ] 로 끝내어 표현하고 , (comma)로 array의 값들을 구분한다.
                           (값들의 순서화된 collection)
                        5. value는 큰따옴표안에 string, number ,true ,false , null, object ,array이 올수 있다.
                        6. string은 큰따옴표안에 둘러 싸인 zero 이상 Unicode 문자들의 조합이며, 쌍다옴표안에 감싸지며,backslash 
                           escape가 적용된다.

                        ex) { "users" : [
                                         {
                                                 "firstName" : "Ray",
                                                 "lastName" : "Villalobos",
                                                 "joined" : {
                                                         "month" : "January",
                                                         "day" : 12,
                                                         "year" : 2012
                                                }
                                         },
                                         {
                                                 "firstName" : "John",
                                                 "lastName" : "Jones",
                                                 "joined" : {
                                                         "month" : "April",
                                                         "day" : 28,
                                                         "year" : 2010
                                                }
                            ]}
                        --------------------------------------------------------------------------------------------------        
                            {
                                "이름": "테스트",
        
                                "나이": 25,
        
                                "성별": "여",
        
                                "주소": "서울특별시 양천구 목동",
        
                                "특기": ["농구", "도술"],
        
                                "가족관계": {"#": 2, "아버지": "홍판서", "어머니": "춘섬"},
        
                                "회사": "경기 수원시 팔달구 우만동"
                            }
                            ->"나이"가 name이고 value가 25
                               name은 무조건 String이기때문에 반드시 큰따옴표로 묶어줘야한다. 
                               만약 value도 String이라면, 큰따옴표로 묶어줘야지만 25는 String이 아니기 때문에 큰따옴표로 안묶어        
                               준 것이다.
                               객체(Object)는 반드시 name-value의 쌍


      # javascript에서 forEach, map, reduce 차이점
        ( 공통점은 배열을 이용한다는 점이다. 배열의 값을 조작해서 원하는 결과값을 도출하는데 의미가 있다. )
        1. forEach
           ex) var arr = [1,2,3,4,5];
               var a = arr.forEach(function(v){
                  return v;
               });
               console.log(a);  //undefined
               ->  forEach는 문밖으로 리턴값을 받지를 못한다.
        2. map
           ex) var arr = [1,2,3,4,5];
               var a = arr.map(function(v){
                  return v + 1;
               });
               console.log(a);  //[2,3,4,5,6]
               -> map은 리턴값을 출력할수 있다.
                  즉, forEach와 map의 큰 차이는 바로 리턴값에 있다.
                  성능면에 있어서도 map이 forEach보다 유리하고 가능하면 map을 사용하는게 좋다.
        3. reduce
           ex) [0, 1, 2, 3, 4].reduce(function(accumulator, currentValue, currentIndex, array) {
                return accumulator + currentValue;
               });
               -> reduce의 인자로는 총4개를 받을수가 있는데 이전값,현재값,index,배열을 받을수가 있다.