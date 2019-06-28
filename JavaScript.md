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


      # 산술연산자
        1. 덧셈(+) : 피연산자의 한 쪽이 문자열일 경우 나머지 피연산자도 문자열로 변환되어 문자열 접합 연산을 한다.
        2. 뺄셈, 곱셈, 나눗셈, 나머지 연산(%) : 피연산자 모두가 숫자일 경우에만 연산을 행한다.
        3. 피연산자의 한 쪽이 객체일 경우 객체는 문자열로 변환되고, 문자열 접합연산을 행한다.
        4. 후치증가연산(x++)은 먼저 피연산자의 값을 반환하고, 피연산자의 값을 1증가시킨다.
           -> 반환 후 증가
        5. 전치증가연산(++x)은 먼저 피연산자의 값을 1증가시키고, 피연산자의 값을 반환한다.
           -> 증가 후 반환


      # 대입연산자
        1. x += 3; -> x = x + 3; (-, *, /, % 동일하다)
  

      # 비교연산자
        1. = : 1) undefined와 null을 동등하다고 평가한다.
               2) 문자열과 숫자를 비교할 경우 숫자를 문자열로 변환한 다음 평가한다.
               3) 숫자와 불리언 값을 비교할 경우 true는 1, false는 0으로 변환한 다음 평가한다.
               4) 객체를 숫자 또는 문자열과 비교할 경우 객체의 valueOf() 또는 toString() 변환 값인 기본 타입 값으로 평가한다.
        2. === : 좌우 표현식의 평가가 동일하고, 데이터 타입도 같을 경우 true를 반환한다. (데이터 타입 변환이 이루어지지 않는다.)
        3. 배열 비교 시 내용이 같더라도 다른 객체이면 false이다.
      

      # 논리연산자
        1. && : 1) 좌우 표현식의 평가가 모두 true인 경우 true 반환한다.
                2) 좌측 표현식의 평가가 false이면 우측 표현식은 실행되지 않는다.
        2. || : 1) 좌우 표현식의 평가 중 어느 하나가 true인 경우 true 반환한다.
                2) 좌측 표현식의 평가가 true인 경우 우측 표현식은 실행되지 않는다.
        3. ! : 표현식의 결과가 true일 경우 false를, false일 경우 true를 반환한다.
      

      # 기타연산자
        1. delete : 피연산자로 지정된 객체의 프로퍼티나 배열의 원소를 삭제한다.
                    ex) delete arr[2] : true, false 반환한다.
        2. instanceof : 피연산자의 객체 타입을 조사한다.
                        ex) arr instanceof Array : true, false 반환한다.
        3. new : 새로운 객체를 생성하고, 이를 초기화하기 위한 생성자 함수를 호출한다.
                 ex) var arr = new Array(); : 참초값을 반환한다.
        4. typeof : 피연산자의 데이터 타입을 문자열로 반환한다.
                    ex) typeof '문자열' -> String 반환한다.
        5. void : 피연산자의 값을 무시하고 undefined를 반환한다.
                  ex) void 0
        6. ?: : 1) 조건식 ? 식1 : 식2
                2) 조건식이 참이면 식1, 거짓이면 식2를 평가한다.
                   ex) (score >= 70) ? '합격' : '불합격'
      

      # switch문 : break가 없으면 다음 case로 계속 실행이되고, case문과 일치하는 조건이 없을 때에는 default문이 실행된다.


      # &&와 ||를 이용한 조건문
        1. &&연산자 : 좌측 피연산자의 평가 값이 true로 변환할 수 있으면 우측 피연산자의 표현식을 평가할 수 있어 if문과 같은 기능을 
                      수행한다.
        2. ||연산자 : 좌측 피연산자의 평가 값이 false로 변환할 수 있으면 우측 피연산자의 표현식을 평가할 수 있다.
        3. arr || []; : arr가 undefined로 false로 평가되어 비어있는 배열 객체를 대입한다.
      
      
      # while문
        1. 반복문으로, 표현식이 true로 평가되면 블록 내의 문장들을 실행한다.
        2. 문장을 모두 실행한 뒤 다시 표현식을 평가하는데 이 때 false로 평가되면 while문이 종료되고 프로그램의 다음 문장이 실행된 
           다.
        3. 평가식을 false로 만들 수 있는 종료 조건을 만들어야 한다.
           -> 종료 조건이 없으면 무한 루프에 빠지게 된다.
      
      
      # do while문
        1. 표현식이 true로 평가되면 몸체에 해당하는 블록 내의 문장들을 실행한다.
        2. while문과 차이점은 최소한 한번은 블록 내의 문장들을 실행한다.
           -> while문은 조건문을 먼저 체크하고, do while문은 조건식보다 먼저 블록 내의 문장들을 실행한 후 조건을 체크한다.
        3. do while문 끝에 세미콜론(;)을 붙인다.
        4. 문장을 모두 실행한 뒤 다시 표현식을 평가하는데 이 때 false로 평가되면 do while문이 종료되고 프로그램의 다음 문장이 실행 
           된다.
      
      
      # for in 문
        1. 객체 프로퍼티나 배열의 원소에 대해 순서대로 반복처리를 실행한다.
           -> 대부분 객체가 사용 대상이다.
        2. 변수에는 객체로부터 취한 프로퍼티명이 저장되거나, 배열로부터 취한 인덱스 번호가 저장된다.
        3. for (변수 in 객체 혹은 배열) {문장들}
      
      
      # 예외
        1. 예외적인 상황이나 에러가 발생했음을 나타내는 객체이다.
        2. 자바스크립트는 런타임에서 에러가 발생할 때마다 예외를 발생시킨다.
        3. throw문을 사용하여 명시적으로 예외를 발생시킬 수도 있다.
        4. 예외가 발생하면 자바스크립트 인터프리터는 정상적인 프로그램 실행을 즉시 중단하고 가장 가까운 예외처리기(catch문)로 처리를 
           넘긴다.
        5. 어떠한 예외처리기도 찾기 못하면 이 예외는 에러로 취급한다.
      
        - try : 정상적으로 처리되어야 할 코드들을 기술한다.
        - catch (e) : 1) 예외가 발생할 경우에만 실행되는 블록이다.
                      2) 예외와 관련된 정보를 ()에 선언된 변수 e를 통해 참조한다.
                      3) 이 블록에서 예외를 처리할 수도, 무시할 수도 있다.
                      4) throw문을 통해 예외를 다시 발생시킬 수 있다.
        - finally : 1) try 블록이 모두 실행 완료되거나, 예외가 발생하여 catch 블록이 실행된 후에도 실행된다.
                    2) 무조건 실행이 필요한 코드를 이 블록에 기술한다.

      # JavaScript에서 함수의 역할
        1. 호출 루틴으로서의 함수 : 호출에 의해 실행되며, 매개변수에 전달된 값을 이용해 미리 정의된 로직을 처리하여 결과를 반환하는 
                                   코드 블록이다.
        2. 데이터로서의 함수 : 변수, 객체 프로퍼티, 배열원소에 저장될 수 있고, 매개변수의 전달 값 또는 다른 함수의 반환 값으로도 사 
                              용이 가능하다.
        3. 메소드로서의 함수 : 객체 프로퍼티에 저장되어 객체를 통해 호출하는데 사용한다.
        4. 생성자 함수 : new 연산자와 함께 사용하여 객체를 생성하고 초기화하는데 사용한다.


      # 함수를 정의하는 3가지 방법
        1. function 문을 이용해 함수를 정의
           ex) function 함수명([매개변수 목록]) {
                 문장들
                 [return 반환값;]
               };
               -> return문이 생략되면 undefined를 반환한다.

         2. 함수 리터럴을 이용해 함수를 정의
            ex) var 변수명 = function([매개변수 목록]) {
                  문장들
                  [return 반환값;]
                };
                -> 다른 메소드의 전달 인자나 반환값으로 사용할 수 있다.
         3. Function 생성자를 이용해 함수를 정의
            ex) var 변수명 = new Function(['매개변수'[,'매개변수'[,...]]],'문장들');
                var 변수명 = new Function('[매개변수 목록]','문장들');


      # 변수의 전역스코프와 지역스코프
        1. 스코프란? 코드에서 변수를 참조할 수 있는 해당 변수의 유효 범위이다.
        2. 자바스크립트에서는 코드 전체에서 접근 가능한 전역 스코프와 함수 내의 코드에서만 접근 가능한 지역 스코프만 존재한다.
           -> 자바스크립트에서는 블록({})스코프가 존재하지 않는다.
        3. 전역 스코프를 가진 변수를 전역 변수, 지역 스코프를 가진 변수를 지역 변수라고 한다.
        

      # 함수의 매개변수와 스코프
        1. 함수의 매개변수는 지역스코프를 갖는 지역변수로, 함수를 호출하는 표현식으로부터 그 값을 전달 받는다.
        2. 전역스코프의 전역변수 값을 함수의 매개변수로 전달할 때 그 값이 함수의 지역스코프의 매개변수로 복사된다.
           -> 전달된 값이 기본형일 경우 전역변수와 매개변수는 상호 독립적인 값이 된다.
              객체, 배열 등 참조값이 전달된 경우 전역변수와 매개변수가 동일 객체를 참조하게 된다.

            
      # 함수의 매개변수와 인자
        1. 자바스크립트 함수는 함수 정의 시 선언된 매개변수에 상관없이 인자를 전달할 수 있으며, 어떤 데이터 타입의 값이라도 전달할 
           수 있다.
        2. 선언된 매개변수보다 적은 수의 인자 값들을 전달하면, 값을 전달받지 못한 남은 매개변수들은 undefined 값을 갖게 된다.
        3. 생략이 가능한 매개변수는 매개변수 목록의 끝에 위치하도록 하여 임의로 생략할 수 있게 만드는 것이 중요하다.

    
      # 함수와 명시적인 이름을 가진 인자 전달
        - 함수 호출 시 매개변수를 객체로 전달하여, 메소드 내에서 전달된 객체의 프로퍼티를 인자로 활용하는 방법이다.
          -> 1) 코드의 가독성을 높일 수 있다.
             2) 매개변수의 순서에 상관없이 값을 자유롭게 전달할 수 있다.
             3) 생략된 매개변수를 명확히 표현할 수 있다.


      # 함수에 인자로 함수를 전달
        1. 자바스크립트에서 함수는 데이터의 속성을 가지고 있다.
        2. 변수, 객체의 프로퍼티에도 저장될 수 있다.
        3. 함수의 전달 인자로도 사용될 수 있다.


      # 함수에 함수 리터럴을 전달하는 익명함수
        - 함수 리터럴을 이용해 정의한 함수를 이름 없는 함수, 즉 익명함수(unnamed function)라고 부른다.
          -> 1) 이름이 없기 때문에 주로 변수, 객체 프로퍼티에 저장하거나, 함수의 인자 혹은 반환 값으로 주로 사용된다.
                ex) 익명함수(이름없는 함수) : function(x, y){return x + y;}
             2) 익명함수를 정의하고 바로 호출해 결과를 얻을 수 있다.
                ex) var result3 = (function(x, y){return x + y;})(2, 3);



      # 중첩함수(inner function)
        1. 자바스크립트에서 함수는 다른 함수 안에 중첩되어 정의될 수 있다.
        2. 중첩함수는 함수 내에서만 호출할 수 있으며, 함수 외부에서는 직접 호출할 수 없다.
           -> 1) 이런 특징으로 특정 함수에서만 필요한 기능을 외부에 노출시키지 않고 구현할 수 있다.
              2) 함수 내부에 선언된 변수에 접근할 수 있기 때문에 객체지향의 정보은닉이라는 특징을 구현하는데 사용할 수 있다.


      # 스코프 체인
        1. 지역 스코프는 함수 단위로 관리되며, 이 지역 스코프를 관리하는 객체를 호출 객체라고 한다.
        2. 함수의 매개변수, 지역변수가 호출 객체의 프로퍼티이다.
        3. 전역 스코프를 나타내는 객체를 전역 객체, 루트(root) 객체라고 한다.
        4. 전역 변수와 전역 함수는 전역 객체의 프로퍼티와 메소드이다.
        5. var 키워드 없이 변수를 선언하면 전역 객체에 등록되어 전역 변수가 되므로, 함수의 지역 변수로 선언하기 위해선 반드시 var 
           키워드를 사용해 변수를 선언해야 한다.
        6. 스코프 체인은 전역 객체와 함수 호출 시 생성된 호출 객체를 생성 순서대로 연결한 리스트이다.
        7. 함수는 함수가 호출되는 시점을 기준으로 스코프 체인에 연결되어 있는 모든 것들에 접근 가능하다.


      # 콜백 함수
        - 직접 호출하는 함수가 아닌 어떤 특점 시점이나 조건을 만족했을 때 호출될 수 있도록 라이브러리 함수의 인자로 전달되는 함수이 
          다.


      # 비공개 속성/함수를 만들 수 있는 함수 클로저
        - 클로저 : 실행될 코드와 함수의 유효 범위, 다시 말해 함수의 호출 객체와 연결된 스코프 체인의 조합이다.
                   -> 함수의 지역변수에 대한 중첩함수를 만들면 비공개 속성과 접근자 메소드를 구현해 객체지향의 정보은닉을 실현할 수 
                      있다.


      # 자바스크립트의 객체
        1. 이름과 값으로 구성된 프로퍼티들의 집합이다.
        2. 이름이 붙어 있는 데이터 값들의 모음이며, 복합 타입이다.
        3. 자바스크립트의 모든 객체는 Object 생성자 함수를 상속하며, 공통으로 Object에서 상속받은 프로퍼티와 메소드가 있다.


      # 객체를 정의하는 방법
        - 객체 리터럴을 사용한다.
          ex) var empty = {};

              var point = {x : 20, y : 30};

              var student = {
                  name : '홍길동',
                  age : 20,
                  phone : '010-1234-5678',
                  toString : function() {
                      return '{name : ' + this.name + ', age : ' + this.age + ', phone : ' + this.phone + '}';
                  }
              };


      # 생성자 객체를 정의하는 방법
        - new 연산자와 Object() 생성자 함수 호출을 이용해 객체를 만들고, 그 객체에 프로퍼티를 추가한다.
          -> Object() 생성자 함수를 사용하면 객체 리터럴 {}와 같이 빈 객체를 생성할 수 있다.
             ex) var empty = new Object();

                 var point = new Object();
                 point.x = 20;
                 point.y = 30;
                 
                 var student = new Object();
                 student.name = '홍길동';
                 student.age = 20;
                 student.phone = '010-1234-5678';
                 student.toString = function() {
                     return '{name : ' + this.name + ', age : ' + this.age + ', phone : ' + this.phone + '}';
                 };

        - 원하는 타입의 객체를 생성하고 초기화하기 위해서 필요한 것이 생성자 함수를 직접 정의하는 것이다.
        - 생성자 함수는 객체를 만드는 틀이다.
        - 생성자의 이름은 new 연산자와 생성자 함수 호출을 통해 만들게 될 객체의 타입을 분명하게 나타내는 것이 좋다.
        - 생성자의 이름 첫문자를 대문자로 하는 이유도 다른 함수와 구별하기 위해서이다.
        - 생성자 함수의 역할은 this 키워드가 나타내는 객체를 초기화할 뿐, 다른 역할은 수행하지 않는 것을 원칙으로 한다.
        - 생성자 함수의 구현 시 return문은 사용하지 않는다.


       # 생성자 함수
         ex) function student(n, a, p) {
             this.name = n;
             this.age = a;
             this.phone = p;
             this.toString = function() {
                 return '{name : ' + this.name + ', age : ' + this.age + ', phone : ' + this.phone + '}';
             }
         }


       # new 연산자, 생성자 함수, this
         1. new 연산자가 생성하는 객체에는 아무런 프로퍼티도 정의되어 있지 않다.
         2. 객체 생성 이후 new 연산자는 지정된 생성자 함수를 호출하여 명시된 인자들을 전달하고, 방금 생성된 새 객체도 this 키워드를 
            통해 전달한다.
         3. 생성자 함수는 이 this 키워드를 사용하여 나름대로의 새 객체를 초기화하는데  이때 this는 생략할 수 없다.


       # 기본 생성자 함수들이 아닌 사용자 정의 생성자 함수를 이용해 객체를 생성하는 방법
         ex) var student1 = new Student('홍길동', 20, '010-1234-5678');
             -> new 다음 생성자이름은 구별하기 위해 첫 글자 대문자로 작성한다.
             var student2 = new Student('이순신', 40, '010-5678-1234');


       # 객체의 멤버
         1. 객체의 프로퍼티와 메소드가 객체의 멤버이다.
         2. 객체의 멤버는 일반적으로 생성자 함수 내에서 this 키워드를 이용해 추가된다.
         3. this 키워드는 new 연산자에 의해 새로 생성된 객체를 나타낸다.
         4. 자바스크립트에서 객체의 멤버는 런타임 시 동적으로 추가와 삭제가 가능하다.
         ex) var rect1 = new Rectangle (100, 120, 20, 30);
             var rect2 = new Rectangle (200, 300, 30, 50);

             rect1.area = function() {
                 return this.width * this.height;
             };

             document.writeln('rect1.area() : ' + rect1.area() + '<br/>');
             document.writeln('rect2.area() : ' + rect2.area() + '<br/>');
             -> rect2.area()에서 TypeError 발생한다. 위에 정의된 함수가 rect1.area의 이름으로된 함수이기 때문이다.


       # 멤버 접근
         1. 객체 생성 후에 객체명 다음 점(.)과 프로퍼티명을 붙이거나, 객체명 다음 대괄호([])로 둘러싼 프로퍼티명을 붙여 사용한다.
         2. 특정 객체를 통하지 않고 생성자 함수를 통해서 접근되는 프로퍼티나, 호출되는 메소드가 필요할 경우도 있다.
            -> Math() 생성자 함수의 모든 메소드는 생성자 함수를 통해 호출된다.
               -> 이러한 멤버 접근 방법은 생성자 함수의 프로퍼티나 메소드를 만들면 전역변수나 전역함수를 사용하는 것보다 이름 충돌 
                  의 문제를 해결할 수 있다.
                  ex) Math().random();
                      -> 0 ~ 1 사이의 수르 반환한다.
                      Math().round(1.58);
                      -> 2를 반환한다.
                      Math().PI;
                      -> 원주율을 반환한다.

             -> 2번 보충 설명
                ex) function Area() {}
                    
                    Area.triangle = function(base, height) {
                        return base * height / 2;
                    };
                    -> Area 생성자 함수의 프로퍼티로 추가되어, Area 생성자 함수를 통해서만 접근가능하다.


       # 프로토타입 객체
         1. 자바스크립트의 모든 객체는 프로토타입이라 불리는 객체를 내부적으로 참조한다.
         2. 프로토타입의 객체의 실제는 new 연산자와 Object 생성자 함수 호출을 통해 생성한 Object 객체이다.
         3. 객체는 프로토타입 객체에 있는 프로퍼티를 상속한다.
         4. 프로토타입 객체를 이용하면 좀 더 효율적으로 메소드를 추가할 수 있다.


       # prototype 프로퍼티
         1. new 연산자는 빈 객체를 생성하고, 해당 객체의 prototype 프로퍼티를 생성자 함수의 prototype 프로퍼티 값을 이용해 설정한 
            다.
         2. 모든 함수에는 prototype 프로퍼티가 있으며, 함수가 정의될 때 생성되고 초기화된다.
         3. 프로토타입 객체는 생성자 함수와 연결되고, 이 생성자 함수를 통해서 생성되는 객체들은 생성자 함수와 연결된 프로토타입 객체 
            의 프로퍼티들을 똑같이 상속한다.
         4. 프로토타입 객체가 메소드나 상수와 같은 프로퍼티들을 위치시키기에 적합한 곳이다.
         5. 프로토 타입 객체에 의한 상속을 통해 메모리 사용량을 줄일 수 있다.
            -> 실행 코드의 중복이 되지 않기 때문이다.
         6. 프로토타입 객체에 프로퍼티가 변경되거나 추가되어도 기존 객체들 역시 변경되거나 추가된 프로퍼티를 바로 사용할 수 있다는 
            장점이 있다.
         ex) Rectangle.prototype.area = function() {
             return this.width *  this.hegiht;
         };


       # constuctor 속성
         1. 자바스크립트의 모든 객체는 객체를 초기화하는데 사용하는, 생성자 함수를 참조하는 constuctor 프로퍼티를 가지고 있다.
         2. constuctor 프로퍼티를 이용해 객체의 타입을 판단할 수 있으며, 객체 생성도 가능하다.


       # 네임스페이스
         - 네임스페이스란 ? 이름공간 또는 개체를 구분할 수 있는 범위를 나타내는 말로, 일반적으로 하나의 이름 공간에서는 하나의 이름 
                           이 단 하나의 개체만을 가리키게 된다.
                           ex) 철수네 강아지 이름은 멍멍이이다., 영희네 강아지 이름도 멍멍이이다.
                               -> 두 강아지를 구별하기 위해 철수네 멍멍이, 영희네 멍멍이라고 부르는데 철수네, 영희네와 같은 '소 
                                  속'을 네임스페이스라고 한다.
         1. 자바스크립트에는 네임스페이스 구조가 없다, 지원하지 않는다.
         2. 빈 객체를 이용해 네임스페이스와 같은 기능을 제공할 수 있다.
         3. 네임스페이스를 정의하기 위해 구현 코드가 없는 생성자 함수를 작성하고, 생성자 함수에 프로퍼티를 추가하는 것과 동일한 방법 
            으로 하위의 생성자 함수를 정의한다.
         4. 네임스페이스를 사용할 경우 하위 생성자 함수를 이용해 객체를 생성할 경우, 네임스페이스를 포함한 FQN#으로 생성자 함수를 
            호출해야 한다.
            -> 네임스페이스를 포함한 FQN# = 네임스페이스를 포함한 풀네임


      # 객체 생성 과정
        1. new 연산자는 빈 객체를 생성한다.
        2. 생성자 함수는 this 키워드를 통해 전달된 새로운 객체에 생성자 함수 내에 작성된 프로퍼티 혹은 메소드를 추가하는 초기화 작 
           업을 수행한다.
        3. 새로운 객체의 prototype 프로퍼티에 생성자 함수의 prototype 프로퍼티 값이 전달되어 객체와 생성자 함수는 동일한 프로토타 
           입 객체를 참조하게 된다.
        4. this가 가리키는 객체를 반환한다.

      
      # 프로토타입 체인과 프로토타입 멤버 상속
        1. 자바스크립트는 프로토타입 기반의 상속 메커니즘을 제공한다.
        2. 객체를 생성하면, 객체의 생성자 함수의 프로토타입 객체에 정의된 멤버를 상속한다.
        3. 객체의 생성자 함수의 프로토타입 객체와 Object() 생성자 함수의 프로토타입 객체가 연결되어 있다.
        4. 객체를 거쳐 프로토타입 객체로 멤버를 검색할 수 있는 연결을 프로토타입 체인(prototype chain)이라고 한다.
        5. 멤버에 대한 검색은 1) 가장 먼저 객체를 대상으로 수행한다.
                             2) 만일 해당 멤버를 찾지 못하면 프로토타입 객체를 다음으로 검색한다.
                             3) 마지막으로 Object 생성자 함수의 프로토타입 객체 까지 검색한다.


      # Object 객체의 주요 멤버
        1. constructor : 객체 생성자 함수를 참조하는 프로퍼티
        2. toString() : 객체의 문자열 표현을 반환
        3. valueOf() : 객체의 기본형 표현을 반환
        4. hasOwnProperty(prop) : 객체가 직접 prop 프로퍼티를 갖고 있는지를 판단하여 프로토타입 객체의 프로퍼티는 false를 반환한 
                                  다.
        5. propertyIsEnumerable(prop) : for in문으로 prop 프로퍼티/메소드를 열거할 수 있는지를 판단한다.
        6. isPrototypeOf(obj) : 호출 객체가 obj 객체의 프로토타입인지를 판단한다.


      # Function 객체의 주요 멤버
        1. apply(obj, [arg1, arg2, ... argn]) : 1) 첫 번째 매개변수 obj는 객체를 전달해 함수 내부의 this에 할당된다.
                                                   -> 만일 obj 값이 null인 경우 전역 객체가 this에 할당된다.
                                                2) 두 번째 매개변수는 함수의 인자들을 저장한 배열 객체로 호출 함수에 전달된다.
                                                   -> 배열로 전달

        2. call(obj, arg1, arg2, ... argn) : 1) 첫 번째 매개변수 obj는 객체를 전달해 함수 내부의 this에 할당된다.
                                                -> 만일 obj 값이 null인 경우 전역 객체가 this에 할당된다.
                                             2) 두 번째 매개변수부터는 함수의 인자들로 호출 함수에 전달된다.
                                                -> 매개변수 목록으로 전달

        3. toString() : 함수를 정의하는 코드를 반환한다.


      # 프로토타입 체인과 프로토타입 멤버 상속
        1. 모든 함수는 Funcion 객체의 프로토타입 멤버를 상속하고, 모든 함수의 프로토타입 객체는 Object 객체의 프로토타입 객체를 상 
           속하며, 모든 생성자 함수의 객체는 Object 객체의 프로퍼티를 상속한다.
        2. 프로토타입 멤버 상속은 하위 생성자 함수의 prototype 프로퍼티가 new 연산자와 상위 생성자 함수 호출을 통해 생성된 객체를 
           참조해서 구현하며, 상위 생성자 함수의 프로토타입 멤버를 상속하게 된다.
        3. 프로토타입 객체가 상위 생성자 함수를 통해 만들어졌기 때문에 constructor 프로퍼티는 상위 생성자 함수를 참조하고 있어 
           constructor 프로퍼티를 하위 생성자 함수로 변경한다.


      # 객체 멤버 상속
        1. 프로토타입 멤버뿐만 아니라 특정 객체의 멤버를 상속해야 하는 경우 Function 객체의 메소드 apply() 혹은 call()을 사용해 생 
           성자 체이닝(constructor chaining)을 구현한다.
        2. 상위 생성자 함수의 멤버를 new 연산자와 하위 생성자 함수를 통해 생성할 객체의 멤버로 추가하는 객체 멤버 상속을 수행한다.
        3. 하위 생성자 함수의 프로토타입 객체가 new 연산자와 상위 생성자 호출을 통해 생성된 객체가 된다.
           -> 이 객체 내에는 이미 객체 멤버 상속을 통해 프로퍼티를 가지고 있으므로 프로토타입 객체의 프로퍼티를 제거하는 과정이 필요 
              하다.


      # 객체의 타입 검사
        1. 자바스크립트는 타입에 대한 제약이 약해 직접 타입을 검사하는 방법을 익힐 필요가 있다.
        2. 특히 프로토타입 상속을 한 사용자 정의 객체를 사용할 때는 typeOf 연산자, instanceof 연산자, constructor 프로퍼티, 
           toString() 메소드 등의 도움을 얻어 판단할 필요가 있다.


      # 내장 객체 Array 
        1. Array 객체는 배열을 다루기 위한 객체이다.
        2. 배열의 원소에 대한 추가, 삭제, 정렬 등의 조작 기능을 제공한다.
        3. new 연산자와 생성자 함수 호출을 이용해 Array 객체를 생성할 수 있지만, 배열 리터럴로도 많이 사용한다.
        4. 자바스크립트에서 배열은 크키가 자동으로 증가되는 특징을 가지고 있다.


      # Array 객체 메소드
        1. concat(arr) : 매개변수로 전달된 배열 객체를 현재 배열 객체에 연결한다.
        2. join(del) : 배열의 원소를 구분문자열 del로 연결해 문자열을 반환한다.
        3. slice(start [,end]) : start 인덱스에서 end -1 인덱스의 원소로 배열을 생성하여 반환한다.
        4. splice(start, cnt [,rep [,...]]) : start 인덱스에서 cnt 개의 원소를 rep,...로 치환한다.
        5. pop() : 배열 끝의 원소를 꺼내 배열에서 삭제한다.
        6. push(data1 [,data2,...]) : 배열 끝에 원소를 추가한다.
        7. shift() : 배열 처음에서 원소를 꺼내 삭제한다.
        8. unshift(data1 [,data2,...] : 배열 처음에 원소들을 추가한다.
        9. reverse() : 인덱스의 역순으로 배열을 정렬한다.
        10. sort([func]) : 기본 오름차순으로 정렬한다.
                           -> func은 두 인자를 가지며, 두 인자가 같을 때 0을, 첫 번째 인자가 크면 1을, 두 번째 인자가 크면 -1을 
                              반환하는 콜백함수이다.
        11. length : 배열의 크기를 나타낸다.
        12. toString() : [원소1, 원2, ...] 형식의 문자열을 반환한다.


      # 내장 객체 String
        1. String 객체는 문자열을 다루기 위한 랩퍼(wrapper) 객체로, 문자열의 검색, 부분 문자열의 추출, 변환 등의 조작 기능을 제공 
           한다.
        2. new 연산자와 생성자 함수를 이용해 String 객체를 생성할 수 있지만 리터럴로 표현하는 것이 일반적이다.


      # String 객체 메소드
        1. indexOf(substr, [, start]) : start 인덱스로부터 정방향으로 부분문자열 substr과 일치하는 인덱스를 반환한다.
        2. lastIndexOf(substr [,start]) : start 인덱스로부터 역방향으로 부분문자열 substr과 일치하는 인덱스를 반환한다.
        3. charAt(n) : n번 인덱스의 문자를 반환한다.
        4. slice(start [,end]) : 문자열에서 start 인덱스에서 end-1 인덱스 사이의 문자를 반환한다.
        5. subString(start [,end]) : 문자열에서 start 인덱스에서의 end-1 인덱스 사이의 문자를 반환한다.
        6. substr(start [,cnt]) : 문자열에서 start 인덱스에서 cnt개의 문자를 반환한다.
        7. split(str [,limit]) : 문자열을 분할문자열 str로 분할하여 그 결과를 배열로 반환한다. (limit은 최대 분할수)
        8. match(reg) : 정규표현 reg로 문자열을 검색, 일치한 부분문자열을 반환한다.
        9. replace(reg, rep) : 정규표현 reg로 문자열을 검색, 일치한 부분을 rep로 치환한다.
        10. search(reg) : 정규표현 reg로 문자열을 검색, 일치한 맨 처음 문자위치를 반환한다.
        11. toLowerCase() : 소문자로 치환한다.
        12. toUpperCase() : 대문자로 치환한다.
        13. concat(str) : 문자열 뒤에 문자열 str을 연결한 새로운 문자열을 반환한다.
        14. length : 문자열 길이를 반환한다.


      # 내장 객체 Number
        1. Number 객체는 숫자를 다루기 위한 랩퍼 객체이다.
        2. new 연ㅅ안자와 생성자 함수를 이용해 Number 객체를 생성할 수 있지만 리터럴로 표현하는 것이 일반적이다.


      # Number 객체 메소드
        1. MAX_VALUE : 최대값 (생성자 함수의 프로퍼티)
        2. MIN_VALUE : 최소값 (생성자 함수의 프로퍼티)
        3. NaN : 숫자값이 아님 (생성자 함수의 프로퍼티)
        4. NEGATIVE_INFINITY : 음수의 무한대 (생성자 함수의 프로퍼티)
        5. POSITIVE_INFINITY : 양수의 무한대 (생성자 함수의 프로퍼티)
        6. toString(n) : n진수 값으로 변환
        7. toExponential(n) : 지수형식으로 변환 (n은 소수점 이하의 행수)
        8. toFixed(n) : 소수점 이하 자리수 n에 맞춰 변환 (자리수가 부족한 경우 0으로 채운다.)
        9. toPrecision(n) : 전체 유효 자리수 n에 맞춰 변환 (자리수가 부족한 경우 0으로 채운다.)


      # Math 객체 메소드
        1. abs(n) : n에 대한 절대값을 반환한다.
        2. max(n1, n2) : n1과 n2 중 큰 값을 반환한다.
        3. min(n1, n2) : n1과 n2 중 작은 값을 반환한다.
        4. pow(base, n) : base값의 n제곱을 반환한다.
        5. random() : 0 ~ 1 사이의 난수를 반환한다.
        6. ceil(n) : n 이상의 최소 정수를 반환한다.
        7. floor(n) : n 이하의 최대 정수를 반환다.
        8. round(n) : 반올림 값을 반환한다.
        9. SQRT1_2 : 1/2의 제곱근을 반환한다.
        10. SQRT2 : 2의 제곱근을 반환한다.
        11. sqrt(n) : n의 제곱근을 반환한다.
        12. PI : 원주율을 반환한다.
        13. con(n) : n의 코사인 값을 반환한다.
        14. sin(n) : n의 사인 값을 반환한다.
        15. tan(n) : n의 탄젠트 값을 반환한다.
        16. acos(n) : n의 아크 코사인 값을 반환한다.
        17. asin(n) : n의 아크 사인 값을 반환한다.
        18. atan(n) : n의 아크 탄젠트 값을 반환한다.
        19. E : 상용로그 밑에 해당하는 상수 e
        20. LN2 : 2의 상용로그 값
        21. LN10 : 10의 상용로그 값
        22. LOG2E : 2를 밑으로 한 e의 로그 값
        23. LOG10E : 10을 밑으로한 e의 로그 값
        24. log(n) : n의 상용로그 값
        25. exp(n) : 지수함수로 e의 n승 값


      # 내장 객체 Date
        1. Date 객체는 리터럴 표현이 존재하지 않으며, new 연산자와 생성자 호출을 통해 객체를 생성해야 한다.
           ex) var d = new Date();
               var d = new Date('2012/12/10');
               var d = new Date(2012, 11, 10, 22, 10, 33, 500);
               -> 여기서 11은 12월을 의미한다.
        2. Date 객체는 1970년 1월 1일 0시 0분 0초를 기준으로 시각을 관리하며, Date 객체의 월 지정값은 0~11이다.
           -> 1월은 0, 12월은 11


      # Date 객체 메소드
        1. getFullYear() : 년 (4자리)
        2. getMonth() : 월 (0 ~ 11)
        3. getDate() : 일 (1 ~ 31)
        4. getDay() : 요일 (0 : 일요일, ~ 6 : 토요일)
        5. getHours() : 시 (0 ~ 23)
        6. getMinutes() : 분 (0 ~ 59)
        7. getSeconds() : 초 (0 ~ 59)
        8. getMilliseconds() : 밀리초 (0 ~ 999)
        9. getTime() : 1970년 1월 1일 0시를 기준으로 경과된 밀리초
        10. getTimezoneOffset() : 세계협정시와의 시차
        11. getFullYear(y) : 년(4자리)
        12. setMonth(m) : 월 (0 ~ 11)
        13. setDate(d) : 일 (1 ~ 31)
        14. setHours(h) : 시 (0 ~ 23)
        15. setMinutes(m) : 분 (0 ~ 59)
        16. setSeconds(s) : 초 (0 ~ 59)
        17. setMilliseconds(ms) : 밀리초 (0 ~ 999)
        18. setTime(ts) : 1970년 1월 1일 0시를 기준으로 경과된 밀리초
        19. parse(str) : 문자열을 해석해 1970년 1월 1일 0시를 기준으로 경과된 밀리초를 반환한다. (생성자 함수를 통해 호출)
        20. UTC(y, m, d [,h [,mm [,s [,ms]]]]) : 전달 인자를 이용, 1970년 1월 1일 0시를 기준으로 경과된 밀리초를 반환한다. (생성 
            자 함수를 통해 호출)
        21. toGMTString() : 그리니치 표준시를 문자열로 반환한다.
        22. toUTCString() : 세계협정시를 문자열로 반환한다.
        23. toLocaleString() : 지역정보에 따른 날짜와 시각을 문자열로 반환한다.
        24. toDateString() : 날짜부분을 문자열로 반환한다.
        25. toTimeString() : 시각부분을 문자열로 반환한다.
        26. toLocaleDateString() : 지역정보에 따른 날짜부분을 문자열로 반환한다.
        27. toLocaleTimeString() : 지역정보에 따른 시각부분을 문자열로 반환한다.
        28. toString() : 일시를 문자열로 반환한다.


      # JSON
        1. 자바스크립트에서 객체를 텍스트(plain text)로 표현하는 방식이다.
        2. 시스템 간의 데이터 교환의 수단으로 사용되고 있는 XML보다 용량이 작고, 파싱에 걸리는 시간이 절약되는 이유로 시스템 간의 
           데이터 교환에 많이 사용되고 있다.
        3. 웹 환경에 최적화되어 있는 자바스크립트에서 바로 객체화해 사용할 수 있기 때문에 생산성과 편의성 또한 높다.
        4. 숫자, 문자열, 불리언, 배열, 객체를 표현할 수 있다.
        ex) '{
                "name" : "홍길동",
                "orderItems" : [
                    {"item" : "멈추면, 비로소 보이는 것들", "price" : 15000, "qty" : 1},
                    {"item" : "어떻게 원하는 것을 얻는가?", "price" : 18000, "qty" : 1},
                ],
                "baroOn" : true
             }'
        5. JSON.parse() : JSON 문자열을 파싱하고, 자바스크립트 객체로 변환한다.
        6. JSON.stringify() : 자바스크립트 객체를 JSON 문자열로 변환한다.


      # 웹 브라우저 객체
        - 레벨 0 DOM에서는 클라이언트 측 객체 계층 구조를 통해 다양하게 접근 가능하다.
          ex) <body>
              <form name = "fm">
              이름 : <input type = "text" name = "name" size = 10 />
              <input type = "submit" value = "송신" />
              </form>
              </body>
              ...

              -> document.fm.name.value
                 document.forms[0].elements[0].value
                 document.forms['fm'].elements['name'].value
                 document['fm']['name'].value


      # HTML DOM
        - DOM 표준 레벨 1 : 1) Node와 Element.Attr, Document 같은 코어 DOM 인터페이스들이 정의되어 있다.
                           2) HTML에 특화되어 있는 다양한 인터페이스들도 정의되어 있다.

        - DOM 표준 레벨 2 : 레빌 1을 확장하고, 문서 이벤트와 CSS 관련 표준 API를 정의하고, Core 모듈, HTML 모듈, CSS 모듈, 
                            Events 모듈과 같은 모듈화로 구성되어있다.


      # 주요 노드 타입 (아래 표 참고↓)
| 인터페이스 | nodeType 상수 | nodeType 값 |
| ---------- | :--------- | :----------: |
| Element | Node.ELEMENT_NODE | 1 |
| Attr | Node.ATTRIBUTE_NODE | 2 |
| Text | Node.TEXT_NODE | 3 |
| Comment | Node.COMMENT_NODE | 8 |
| Document | Node.DOCUMENT | 9 |


      # DOM HTML API를 이용한 HTML 문서 요소 접근 및 조작
        1. API 용도 - 문서 순회
           1) Node.childNodes : Node 객체의 배열 객체처럼 작동하는 NodeList 객체로 자식 노드 객체들에 대한 참조를 가지고 있다.
           2) Node.firstChild : 첫 번째 자식노드 객체를 참조한다.
           3) Node.lastChild : 마지막 자식노드 객체를 참조한다.
           4) Node.nextSibling : 인접한 다음 형제노드 객체를 참조한다.
           5) Node.previousSibling : 인접한 이전 형제노드 객체를 참조한다.

        2. API 용도 - 문서 내 요소 찾기
           1) Document.getElementByTagName(tag) : 태그명을 문자열 tag로 전달해 해당 태그들의 NodeList 객체를 반환한다.
                                                  NodeList 객체는 배열 객체와 같은 방법으로 사용할 수 있다.
           2) Document.getElementByById(id) : id 속성이 같은 유일 노드 객체의 참조를 반환한다.
           3) HTMLDocument.getElementsByName(name) : name 속성이 같은 요소들의 HTMLCollection 객체를 반환한다.

        3. API용도 - 문서 수정하기
           1) CharacterData.data : data 프로퍼티에 문자열을 제공해 텍스트 노드의 텍스트를 변경할 수 있다.
           2) Node.appendChild() : 자식 노드 객체를 추가한다.
           3) Node.removeChild() : 자식 노드 객체를 제거한다.

        4. API용도 - 문서에 새로운 내용 추가하기
           1) Document.createElement() : 새로운 Element 객체를 생성한다.
           2) Document.createTextNode() : 새로운 TextNode 객체를 생성한다.
           3) Node.appendChild() : 자식노드 객체를 추가한다.
           4) Node.insertBefore() : 노드 객체를 앞에 추가한다.
           5) Node.replaceChild() : 자식노드 객체를 교체한다.
           6) Node.innerHTML : DOM 표준은 아니나 사실상의 표준 프로퍼티인 innerHTML에 HTML 텍스트 문자열을 기술하면 간단히 새로운 
              내용을 추가할 수 있다.


      # 이벤트와 이벤트 핸들러(아래 표 참고↓)
| 이벤트 | 이벤트핸들러 프로퍼티 | 발생시점 |  대상요소 |
| ---------- | :--------- | :----------: | ----------: |
| abort | onabort | 이미지 로딩이 중단되었을 때 | img |
| load | onload | 문서, 이미지 로딩이 완료되었을 때 | body, img |
| unload | onunload | 다른 페이지로 이동할 때 | body |
| click | onclick | 마우스로 클릭할 때 | - |
| dbclick | ondbclick | 마우스로 더블클릭할 때 | - |
| mousedown | onmousedown | 마우스버튼을 눌렀을 때 | - |
| mouseup | onmouseup | 마우스버튼을 놓았을 때 | - |
| mousemove | onmousemove | 마우스의 포인터를 이동하였을 때 | - |
| mouseout | onmouseout | 요소로부터 마우스가 벗어날 때 | - |
| mouseover | onmouseover | 요소 안으로 마우스 포인터가 들어왔을 때 | - |
| contextmenu | oncontextmenu | 컨텍스트 메뉴가 표시되기 전 | body |
| keypress | onkeypress | 키를 눌렀을 때 | form 요소, body |
| keydown | onkeydown | 키를 누르고 있을 때 | form 요소, body |
| keyup | onkeyup | 키를 떼었을 때 | form 요소, body |
| change | onchange | 요소의 내용이 변경되었을 때 | input(text), select, textarea |
| reset | onreset | reset 버튼이 눌렸을 때 | form |
| submit | onsubmit | submit 버튼이 눌렸을 때 (form 내용을 전송하지 않으려면 false를 반환한다.) | form |
| blur | onblur | 요소가 포커스를 잃었을 때 | button, input, label, select, textarea, body |
| focus | onfocus | 요소가 포커스를 얻었을 때 |  button, input, label, select, textarea, body |
| resize | onresize | 요소의 사이즈가 변경되었을 때 | body |
| scroll | onscroll | 스크롤할 때 | body |


      # 이벤트 핸들러 등록과 load 이벤트
        1. 클라이언트 스크립트에서는 이벤트 처리를 위해 HTML 태그 내에 on 이벤트 속성값으로, 자바스크립트 코드나 이벤트 핸들러 함수 
           호출과 같은 코드를 삽입할 수 있다.
           -> 이런 방식은 레이아웃을 담당하는 HTML 코드와 자바스크립트 코드가 뒤섞여 있기 때문에 가독성이 떨어지고, 유지보수가 힘들 
              다. (사용하지 않는 것이 좋다.)
        2. HTML 문서가 파싱되고 외부 컨텐츠 로딩이 완료되면 웹 브라우저에서는 load 이벤트가 발생한다.
           -> 이 때 이벤트의 핸들러로 등록된 함수가 실행된다.
        3. load 이벤트 핸들러 함수를 자바스크립트 프로그램의 진입점으로 활용해 HTML 요소에 대한 이벤트 핸들러 등록을 하는 초기화 작 
           업을 수행할 수 있다.
           -> HTML 코드와의 분리가 용이하다.


      # 이벤트 핸들러 등록과 load 이벤트
        1. function 이벤트핸들러함수() {
               이벤트 발생 시 수행할 문장들
           }

           window.onload = function() {
               var htmlElement = document.getElementById('id');

               htmlElement.이벤트핸들러프로퍼티명 = function() {
                   이벤트 발생 시 수행할 문장들 };
               또는
               htmlElement.이벤트핸들러프로퍼티명 = 함수명;
               };
           }




      # 2. function 이벤트 핸들러함수() {
             이벤트 발생 시 수행할 문장들
           }

           function 초기화함수() {
               var htmlElement = document.getElementById('id값');

               htmlElement.이벤트핸들러프로퍼티명 = function() {이벤트 발생 시 수행할 문장들};
               또는
               htmlElement.이벤트핸들러프로퍼티명 = 이벤트핸들러함수명;
           }

           winddow.onload = 초기화함수명;


      # DOM 이벤트 핸들링
        1. DOM 레벨 2의 이벤트 리스너는 한 개의 HTML 요소에서 복수의 이벤트와 연관을 맺을 수 있도록 하는 기능을 제공하며, 설정했더 이벤트 리스너를 쉽게 제거할 수도 있다.
           -> 앞의 이벤트 핸들링 방식은 클라이언트측 자바스크립트에서 사용된 방식인데, 한 개의 HTML 요소에 둘 이상의 이벤트 처리가 되지 않는다는 문제점이 있다.
        2. 이벤트 리스너와 관련된 DOM API가 브라우저 호환성 문제가 있다.
           -> 이벤트 리스너를 사용하는 경우에는 크로스 브라우징을 고려한 코드를 작성해야 한다.
              (MS의 인터넷 익스플로러도 버전 9부터는 DOM 레벨 2 이벤트 모델 표준을 따르고 있다.)
           ex) var htmlElement = document.getElementById('id값');
               
               // FireFox, Chrome과 같은 비 IE 웹브라우저의 경우
               htmlElement.addEventListener(이벤트명, 이벤트핸들러함수명, false);
               -> 세 번째 매개변수 : 캡처 단계에서만 이벤트를 호출할지를 결정한다. defaul값 false

               // IE 웹 브라우저의 경우
               htmlElement.attachEvent(이벤트핸들러프로퍼티명, 이벤트핸들러함수명);
               -> 이벤트핸들러프로퍼티명 : 'on' + 이벤트핸들러함수명

               // FireFox, Chrome과 같은 비 IE 웹브라우저의 경우
               htmlElement.removeEventListener(이벤트명, 이벤트핸들러함수명, false);

               // IE 웹 브라우저의 경우
               htmlElement.detachEvent(이벤트핸들러프로퍼티명, 이벤트핸들러함수명);


      # DOM 이벤트 전파
        이벤트 흐름 단계     개요
        캡처 단계            웹 브라우저에서 이벤트가 발생하고, 문서의 최상위 객체인 Document 객체에서 이벤트가 발생한 타겟 객체의 상위 객체까지 이벤트가 전파되는 단계이다.
        타겟 단계            이벤트가 발생한 객체로 전파되는 단계이다.
        버블링 단계          타겟 객체의 상위 객체어서 다시 최상위 객체인 Document 객체까지 전파되는 단계이다.


      # 웹브라우저별 이벤트 핸들링 모델
        비교 항목                      
        1. 이벤트리스너 등록
           1) 비 IE (FireFox, Chrome 등) : addEventListener()
           2) IE : attachEvent()
           ex) function addListener(el, ev, handler) {
                 if (el.addEventListener) {
                     el.addEventListener(ev, handler, false);
                 } else {
                     el.attachEvent('on' + ev, handler);
                 }
               }

        2. 에빈트리스너 제거
           1) 비 IE : removeEventListener()
           2) IE : detachEvent()
           ex) function removeListener(el, ev, handler) {
                 if (el.removeEventListener) {
                     el.removeEventListener(ev, handler, false);
                 } else {
                     el.detachEvent('on' + ev, handler);
                 }
               }

        3. 이벤트 발생원 참조
           1) 비 IE : e.target
           2) IE : window.event.srcElement
           ex) function getElementSource(e) {
                 if (e.target) {
                     return e.target;
                 } else {
                     return window.event.srcElement;
                 }
               }

        4. 마우스 왼쪽 버튼
           1) 비 IE : e.button의 값이 0
           2) IE : window.event.button의 값이 1
        5. 마우스 가운데 버튼
           1) 비 IE : e.button의 값이 1
           2) IE : window.event.button의 값이 4
        6. 마우스 오른쪽 버튼
           1) 비 IE : e.button의 값이 2
           2) IE : window.event.button의 값이 2
           ex) function getButtonType(e) {
                 if (e.target) {
                     switch (e.button) {
                         case 0:
                           return '왼쪽 버튼';
                         case 1:
                           return '가운데 버튼';
                         case 2:
                           return '오른쪽 버튼';
                     }
                 } else {
                     switch (window.event.button) {
                         case 1:
                           return '왼쪽 버튼';
                         case 4:
                           return '가운데 버튼';
                         case 2:
                           return '오른쪽 버튼';
                     }
                 }
               }

        7. 이벤트버블링 억제
           1) 비 IE : e.stopPropagation()
           2) IE : window.event.cancelBubble = ture
           ex) function cancelBubble(e) {
                 if (e.stopPropagation) {
                   e.stopPropagation();
                 } else {
                     window.event.cancelBubble = true;
                 }
               }
        
        8. 이벤트디폴트동작 억제
           1) 비 IE : e.preventDefault()
           2) IE : window.event.returnValue = false
           ex) function cancelEvent(e) {
                 if (e.preventDefault) {
                     e.preventDefault();
                 } else {
                     window.event.returnValue = false;
                 }
               }


--------------------------------------------------------------------------------------------------------------------------      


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