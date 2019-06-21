### Spring

      Connection : 웹 클라이언트로부터 요청이 있을 때마다 DB서버에 연결하기 위해 Connection 객체를 얻어 낸다.

      Connection Pool : Connection 객체를 프로그램이 실행될 때마다 생성하는 것이 아니라, 웹 애플리케이션이 서비스되기 전에 웹서버 
                        에서 미리 생성하여 준비한 다음, 필요할 때 준비된 Connection을 가져다 사용한다.

      DataSource : 1. 커넥션풀에는 여러개의 Connection 객체가 생성되어 운용되는데, 이를 직접 웹 애플리케이션에서 다루기 힘들기 때 
                      문에 DataSource라는 개념을 도입하여 사용한다.
                   2. 커넥션 풀의 Connection을 관리하기 위한 객체이고 Connection을 획득, 반납 등의 작업을 한다.

      선언적 어노테이션 : 선언적 어노테이션은 설정 파일이나 어노테이션을 이용해서 트랜잭션의 범위, 롤백 규칙 등을 정의

      static final : 1. static final로 선언한 변수는 클래스가 로딩되어 있는 동안 같은 값을 유지한다.
                     2. 보통 상수라는 것을 쉽게 알 수 있도록 변수 이름을 모두 대문자로 표기한다.

      SessionAttribute : 컨트롤러 메소드가 생성하는 모델 정보 중에서 @SessionAttributes에 지정한 이름과 동일한 이름이 있다면 이를 
                         세션에 저장해준다.

      propert : 어떤 값을 나타내는데 이 값이 다른 값과 연관을 가지고 있을 때 property라고 부릅니다.
                ex) length라는 property가 있는데 이 프로퍼티는 문자열 안에 있는 문자의 양을 정수로 나타낸 값을 담고 있다.

      Persistent Layer : 파일 또는 데이터베이스에 상태를 기록하여 시스템 실행의 지속성을 제공한다.

      DAO(Data Access Object) : 1. 커넥션을 하나만 가져오고 그 커넥션을 가져온 객체가 모든 DB와의 연결을 하는것이 바로 DAO 객체이 
                                   다.
                                2. DB에 접속하는 객체를 전용으로 하나만 만들고, 모든 페이지에서 그 객체를 호출해다 사용한다.
                                3. DB를 사용해 데이터를 조회하거나 조작하는 기능을 전담하도록 만든 오브젝트이다.

      VO(Value Object) : 1. 값을 생성 시 설정하면 그 값이 변하지 않는 객체이다.
                           (객체에 1이라는 값을 설정하고 생성했다면 그 객체의 값은 언제나 1)
                         2. DTO와 동일한 개념이나 차이 점은 read only 속성을 갖는다.
                         3. 관계데이터베이스의 레코드에 대응되는 자바클래스로 해당 변수에 접근 할 수 있는 Getter Setter메소드의 
                            조합으로 형성된 클래스이다.

      DTO(Data Transfer Object) : 1. 계층(Controller, View, Business Layer(비즈니스 로직, 계층), Persistent Layer)간 데이터 
                                     교환을 위한 객체이다.
                                  2. 데이터가 포함된 객체를 한 시스템에서 다른 시스템으로 전달하는 작업을 처리하는 객체이다.
                                  3. VO와 DTO의 차이점은 VO는 특정한 비즈니스 값을 담는 객체를 VO라 하고 DTO는 레이어간의 통신용 
                                     도로 오가는 객체이다.
                                  4. 로직을 갖고 있지 않는 순수한 데이터 객체이며 속성과 그 속성에 접근하기 위한 getter, setter 
                                     메소드만 가진 클래스를 말한다.

                                  ex)   VO a = new VO(1)       DTO a = new DTO(1)
                                        VO b = new VO(2)       DTO b = new DTO(2)
                                        -> a == b              -> a != b


      Entity(간단한 독립체, 개체) : 1. 데이터베이스에 표현하려고 하는 유형, 무형의 객체로서 서로 구별되는 것을 뜻한다.
                                      단독으로 존재할 수 있으며, 정보로서의 역할을 한다.
                                   2. 속성이 바뀌더라도 여전히 같은 것으로 인식되는 객체이다.
                                      (ex/ Database의 사람별 id)

      롬복(lombok) : 1. VO, DTO, Entity등의 Class을 만들 때 getter/setter 함수 등을 생성해야 하고, 변수명이 변경되면 다시             
                        getter/setter 함수를 변경해줘야 하는 것을 해결해주는 Getter/Setter 자동 생성라이브러리이다.
                     2. DTO, VO, Domain Object를 만들 때, Getter,Setter, ToString과 멤버필드에 주입하는 생성자를 만드는 등 반복 
                        적이고 길어지는 코드를 줄여준다.
                     3. 자바에서 @Getter, @Setter 같은 annotation 기반으로 DTO, VO, Domain Class 작성할 때, 멤버 변수에 대한 
                        Getter/Setter Method, Equals(), hashCode(), ToString()과 멤버 변수에 값을 설정하는 생성자 등을 자동으 
                        로 생성해 주는 라이브러리다.
                     4. @Getter는 getter() 함수, @Setter는 setter() 함수, @EqualsAndHashCode는 equals() 함수와 hashCode() 함 
                        수를 자동으로 생성한다.

                     @Data : 다음 어노테이션을 모두 한번에 처리한다.
                     @ToString : 모든 필드를 출력하는 tostring() 메소드 생성한다.
                     @EqualsAndHashCode : hashCode와 equals 메소드를 생성한다.
                     equals() : 두 객체의 내용이 같은 지 확인하는 메소드 / hashcode : 두 객체가 같은 객체인지 확인하는 메소드
                     @Getter/@Setter : getter, setter를 생성하지 않도록 지원한다.
                     @NoArgsConstructor : 인자 없는 생성자 생성
                     @RequiredArgsConstructor : 필수 인자만 있는 생성자 생성
                     @AllArgsConstructor : 모든 인자를 가진 생성자 생성
            
                     val : 로컬변수에 사용되며 final을 사용한 것과 비슷한 효과를 내고, 형식을 자동 유추하여 타입을 따로 쓰지 않고 
                           변수를 선언할 수 있다.
              
                     @cleanup : 로컬변수에 어노테이션을 붙여 사용하고, 메소드가 종료될 때 자동 호출되어 자원을 정리한다.

      buildgradle의 sourceSets : 배포시에는 빠지고, 컴파일시에는 들어가는 의존성을 provided에 지정한다.
      buildgradle의 def : Groovy에서 왔으며 변수에 지역 범위 가 있음을 의미한다.

      Querydsl : 1. 정적 타입을 이용해서 SQL과 같은 쿼리를 생성할 수 있도록 해 주는 프레임워크다.
                 2. 문자열로 작성하거나 XML 파일에 쿼리를 작성하는 대신, Querydsl이 제공하는 플루언트(Fluent) API를 이용해서 쿼리 
                    를 생성할 수 있다.

      API(Application Programming Interface) : 1. 응용 프로그램 프로그래밍 인터페이스는 응용 프로그램에서 사용할 수 있도록, 운영 
                                                  체제나 프로그래밍 언어가 제공하는 기능을 제어할 수 있게 만든 인터페이스를 뜻한 
                                                  다.
                                               2. 주로 파일 제어, 창 제어, 화상 처리, 문자 제어 등을 위한 인터페이스를 제공한다.

      Fluent API : 1. 함수들을 작성하고 나면, 마치 그 문장이 영어 문장처럼 읽히는 API를 말한다.
                   2. 사용할 때의 장점 : 1. IDE의 코드 자동 완성 기능 사용
                                        2. 문법적으로 잘못된 쿼리를 허용하지 않음
                                        3. 도메인 타입과 프로퍼티를 안전하게 참조할 수 있음
                                        4. 도메인 타입의 리팩토링을 더 잘 할 수 있음

      path : ?(한 문자와 일치), *(0 개 이상의 문자와 일치), **(경로에서 0 개 이상의 '디렉토리'와 일치)

      @SuppressWarnings : 컴파일러가 정적분석을 진행할 때 오류가 아니라고 마킹해주는 역할을 한다.

      Docker : 1. 컨테이너 기반의 오픈소스 가상화 플랫폼, 컨테이너를 위한 운영 체제이다.
               2. 가상 머신이 서버 하드웨어를 가상화하는 방식과 비슷하게 (직접 관리해야 하는 필요성 제거) 컨테이너는 서버 운영 체제 
                  를 가상화한다.
               3. 각 서버에 설치되며 컨테이너를 구축, 시작 또는 중단하는 데 사용할 수 있는 간단한 명령을 제공한다.

      Docker의 이미지 : 1. 컨테이너 실행에 필요한 파일과 설정값 등을 포함하고 있는 것으로 상태값을 가지지 않고 변하지 않는다.
                       2. 같은 이미지에서 여러개의 컨테이너를 생성할 수 있고, 컨테이너의 상태가 바뀌거나 컨테이너가 삭제되더라도 이 
                          미지는 변하지 않고 그대로 남아있다.

      Spring Container : 1. Bean들의 생명주기를 관리하고 어플리케이션을 구성하는 Bean들을 관리하기위해 IOC를 사용한다.
                         2. Spring 컨테이너 종류에는 BeanFactory와 이를 상속한 ApplicationContext가 존재하고 이 두개의 컨테이너 
                            로 의존성 주입된 빈들을 제어하고 관리할 수 있다.
                         3. 동작원리 : https://minwan1.github.io/2017/10/08/2017-10-08-Spring-Container,Servlet-Container/

      IoC(Inversion of Control) : 1. JAVA코딩시 New연산자, 인터페이스 호출,팩토리 호출방식으로 객체를 생성하고 소멸시킨다.
                                  2. IOC란 인스턴스의 생성부터 소멸까지의 객체 생명주기 관리를 개발자대신 스프링(컨테이너)가 관리 
                                     한다.

      DI(Dependency Injection) : 1. IoC를 실제로 구현하는 방법으로서 의존성있는 컴포넌트들 간의 관계를 개발자가 직접 코드로 명시하 
                                    지 않고 컨테이너인 Spring이 런타임에 찾아서 연결해주게 하는 것이다.
                                 2. 의존성 주입, Spring의 핵심 개념중 하나로 애플리케이션 모듈들 간의 결합도를 낮춰준다.

      argument(전달인자) : ex) main메소드의 public static void main(String[] args)의 args
      parameter(매개변수) : ex) upload.getUpload(upload); 의 upload

      Template : 일정한 틀, 형식을 의미한다.
      Web에서의 Template : 필요에 맞게 이미지나 동영상 혹은 다른 요소를 첨가해서 맞춤 제작하기 쉽도록 미리 만들어 놓 
                          은 웹페이지를 의미한다.
      Template Engine : 1. 서버에서 받아온 데이터를 효과적으로 보여줄 중간 매개체이다.
                        2. 비교적 간략한 표현(조건문, 변수, 반복문)을 통해 효과적으로 데이터를 가공하여 웹 페이지를 보여줄 수 있 
                           다.

                        *  기존의 방식에서는 서버에서 데이터베이스의 데이터를 가져온 뒤 HTML로 만들어 클라이언트에게 보냄.
                           - 페이지의 일부만 변할 때에도 전체 페이지를 다시 그려야(이것을 렌더링이라고 합니다)하는 비효율적인 방식
                        -> Ajax의 등장
                        -> Ajax로 요청을 보내면 서버는 요청한 데이터만 주고 프론트엔드단에서 해당 부분만 재가공하여 보여줌.
                           - 서버의 부담을 줄이는 혁신적인 방법이었지만 데이터를 가공하는데 손이 많이감.
                        -> 쉬운 표현으로 서버에서 받아온 데이터를 효과적으로 보여줄 중간 매개체를 원하게 됨 => Template Engine

      Thymeleaf : 1. java 라이브러리로 xml, xhtml, html5 문서를 생성하는 템플릿 엔진이다.
                  2. java에서 사용할 수 있는 뷰 템플릿 엔진이다.
                  3. 텍스트, HTML, XML, Javascript, CSS 그리고 텍스트를 생성할 수 있는 템플릿 엔진이다.
                  4. sml, valid xml, xhtml, valid xhtml, html5, legacy html5 총 여섯 종류의 템플릿을 Process할 수 있다.
                  5. html의 속성(attribute)를 기반으로 해서 작성된다.
                  6. th:xx 형식으로 속성을 html 태그에 추가하여 값이나 처리 등을 페이지에 심을 수 있다.

      OGNL(Object-Graph Navigation Language) : 1. 객체 그래프 탐색 언어, Java 객체의 속성을 가져 오거나 설정하기위한 표현 언어이 
                                                  며 목록 프로젝션, 선택 및 람다 식과 같은 다른 추가 기능이다.
                                               2. 같은 표현식을 사용하여 속성 값을 가져오고 설정한다.

      Tiles : 1. Tiles는 웹화면을 각 영역으로 나눠서, 템플릿을 구성하기 쉽게해주는 프레임워크이다.
              2. head처럼 자주 바뀌지 않는 영역은 내비두고, body처럼 내용이 바뀔 부분만 다른 jsp로 교체하기 용이하다.
              ex) <tiles:insertAttribute name="head" />
                  <tiles:insertAttribute name="body" />
      
              3. Composite View Pattern을 사용한다.
              4. 부모 뷰와 자식 뷰들을 전체와 부분 관계로 나타낸다.
              5. 모든 뷰는 자신보다 작은 부분들의 집합이며 여러 뷰에서 생기는 중복 코드를 감소시키는 역할을 한다.
              6. 각각의 뷰들 사이의 일관성을 높여 유지보수와 제어를 수월하게 할 수 있도록 한다.

      Sitemesh : 1. 웹페이지의 레이아웃을 효율적으로 처리할 수 있게 도와주는 프레임워크이다.
                 2. 웹페이지의 동일한 상단, 하단, 메뉴 등의 부분들은 한곳에서 관리하고 각각의 페이지는 실제 내용만을 관리한다.
                 3. 대형 웹사이트에서 많은 웹페이지가 일관된 사용자 룩앤필, 페이지이동, 페이지 레이아웃을 갖는데 용이하다.

                 4. Decorator Pattern을 사용한다.
                 5. 웹서버로부터 웹브라우저로 제공되는 원본 컨텐츠를 파싱하고, 컨텐츠로부터 속성과 데이타를 추출하여 최종 결과물을 
                    생산한다.
                    예를 들면 JSP페이지 수행결과가 웹브라우저에 가기 전에 중간에 가로채서 문서의 내용을 변경할 수 있게 한다.

      @RequestBody : HTTP 요청의 body 내용을 자바 객체로 매핑하는 역할을 한다.
      @ResponseBody : 자바 객체를 HTTP 요청의 body 내용으로 매핑하는 역할을 한다.

      쿠키(Cookie) : 클라이언트에 저장됨.
                    1. 쿠키는 클라이언트 로컬에 저장되는 키와 값이 들어 있는 작은 데이터 파일이다.
                    2. 쿠키에는 이름, 값, 만료날짜(쿠키 저장기간), 경로 정보가 들어있다.
                    3. 쿠키는 일정 시간동안 데이터를 저장할 수 있다. (로그인 상태 유지에 활용)
                    4. 쿠키는 클라이언트의 상태 정보를 로컬에 저장했다가 참조한다.

                    - 프로세스 : 브라우저에서 웹페이지 접속 -> 클라이언트가 요청한 웹페이지를 받으면서 쿠키를 클라이언트 로컬(하드) 
                                에 저장 -> 클라이언트가 재 요청시 웹페이지 요청과 함께 쿠키값도 전송 -> 지속적으로 로그인 정보를 
                                가지고 있는 것처럼 사용

                    - ex) 자동로그인, 팝업에서 "오늘 더 이상 이 창을 보지 않음" 체크, 쇼핑몰의 장바구니

      세션(Session) : 서버에 저장됨.
                      1. 정 시간동안 같은 브라우저로 부터 들어오는 일련의 요구를 하나의 상태로 보고 그 상태를 유지하는 기술이다.
                      2. 웹 브라우저를 통해 웹 서버에 접속한 이후로 브라우저를 종료할 때 까지 유지되는 상태다.
                      3. 클라이언트가 Request를 보내면, 해당 서버의 엔진이 클라이언트에게 유일한 ID를 부여하는 데 이것이 세션ID다.

                      - 프로세스 : 클라이언트가 서버에 접속시 세션 ID를 발급 -> 서버에서는 클라이언트로 발급해준 세션 ID를 쿠키를 
                                  사용해 저장 (JSESSIONID) -> 클라이언트는 다시 접속할 때, 이 쿠키(JSESSIONID)를 이용해서 세션 
                                  ID값을 서버에 전달
                      * 세션을 구별하기 위해 ID가 필요하고 그 ID만 쿠키를 이용해서 저장해놓는다. (쿠키사용) 쿠키는 자동으로 서버에 
                        전송되니까 서버에서 세션아이디에 따른 처리를 할 수 있음.

                      - ex) 로그인 정보 유지, 게시판에 글을 작성할 때 작성 버튼을 누르면 세션에 있는 아이디를 참조해서 작성자를 지 
                            정

      - 제한 : 1. 클라이언트에 300개까지 쿠키저장 가능, 하나의 도메인당 20개의 값만 가질 수 있음, 하나의 쿠키값은 4KB까지 저장한다.
               2. Response Header에 Set-Cookie 속성을 사용하면 클라이언트에 쿠키를 만들 수 있다.
               3. 쿠키는 사용자가 따로 요청하지 않아도 브라우저가 Request시에 Request Header를 넣어서 자동으로 서버에 전송한다.

      쿠키(Cookie)와 세션(Session)의 차이
      1. 저장 위치 : 쿠키는 클라이언트에 파일로 저장, 세션은 서버에 저장
      2. 보안      : 쿠키는 클라이언트 로컬에 저장되기 때문에 변질되거나 request에서 스나이핑 당할 우려가 있어서 보안에 취약하지만 
                    세션은 쿠키를 이용해서 sessionid 만 저장하고 그것으로 구분해서 서버에서 처리하기 때문에 비교적 보안성이 좋다.
      3. 라이프 사이클 : 쿠키도 만료시간이 있지만 파일로 저장되기 때문에 브라우저를 종료해도 계속해서 정보가 남아 있을 수 있다.
                        또한 만료기간을 넉넉하게 잡아두면 쿠키삭제를 할 때 까지 유지될 수도 있다.
                        반면에 세션도 만료시간을 정할 수 있지만 브라우저가 종료되면 만료시간에 상관없이 삭제된다.
      4. 속도 : 쿠키에 정보가 있기 때문에 서버에 요청시 속도가 빠르고 세션은 정보가 서버에 있기 때문에 처리가 요구되어 비교적 느린 
                속도를 낸다.

      세션을 주로 사용하지 않고 쿠키를 사용하는 이유
      - 세션은 서버의 자원을 사용하기때문에 무분별하게 만들다보면 서버의 메모리가 감당할 수 없어질 수가 있고 속도가 느려질 수 있기 
        때문이다.
      - 쿠키,세션은 캐시와 엄연히 다르다. 캐시는 이미지나 css, js파일 등이 사용자의 브라우저에 저장이 되는 것이다.
      - 자원이 아껴지는 것, 한번 캐시에 저장되면 브라우저를 참고하기 때문에 서버에서 변경이 되어도 사용자는 변경되지 않게 보일 수 있 
        는데 이런 부분을 캐시를 지워주거나 서버에서 클라이언트로 응답을 보낼 때 header에 캐시 만료시간을 명시하는 방법등을 이용할 수 
        있다.

      Spring Interceptor : 1. 특정 URI로 요청시 Controller에 들어오는 요청 HttpRequest와 컨트롤러가 응답하는 HttpResponse를 작 
                              업 전/후로 가로채는 역할을 한다.
                           2. HandlerInterceptor 인터페이스, HandlerInterceptorAdapter 추상 클래스를 지원한다.
                              -> HandlerInterceptor : Controller가 실행되기 전, 후에 공통적으로 추가해야하는 작업에 사용한다.
                              -> HandlerInterceptorAdapter : HandlerIntercetor을 구현하고 있는 클래스로 Adaptor패턴이 적용된 
                                 클래스이다.
                              -> Adaptor패턴 : A 인터페이스를 클라이언트에서 사용하고자하는 다른 B인터페이스로 변환한다.
                                               어댑터를 이용하면 인터페이스 호환성 문제 때문에 같이 쓸 수 없는 클래스들을 연결해 
                                               서 쓸 수 있다.
                                               클라이언트와 구현된 인터페이스를 분리시킬수 있다.
                                               ex) 콘센트 어댑터

      1. HandlerInterceptorAdapter는 3가지 메서드를 제공하고, 이 3가지 메서드를 오버라이딩해서 우리가 이용할 수 있다.
         - public boolean preHandle(HttpServletRequest request, HttpServletResponse response, Object handler)
           : Controller로 요청이 들어가기 전에 수행된다.
             Controller 메서드 실행되기 전
             -> 매개변수에서 Object handler : preHandle() 메서드를 수행하고 수행될 컨트롤러 메서드에 대한 정보를 담고 있는 
                handle이다.
        - postHandle(HttpServletRequest request, HttpServletResponse response, Object handler, ModelAndView modelAndView)
          : Controller의 메서드의 처리가 끝나 return되고 화면을 띄워주는 처리가 되기 직전에 이 메서드가 수행된다.
            Controller 메서드 실행직 후 view 페이지 렌더링 되기 전
            -> ModelAndView 객체에 컨트롤러에서 전달해온 Model 객체가 전달된다.
        - afterCompletion()
          : 컨트롤러가 수행되고 화면처리까지 끝난 뒤 호출된다.
            view페이지가 렌더링 되고 난 후

      2. Interceptor와 JSP Filter의 차이
         공통점 : 둘 다 Controller로 들어가는 요청을 가로채 특정 작업을 하기 위한 용도로 사용된다.
         차이점
         1) 범위 - Interceptor는 스프링에서 관리되기 때문에 스프링내의 모든 객체에 접근이 가능하다.
                   -> Interceptor는 Spring의 Context에 등록한다.
                      Filter는 같은 웹 어플리케이션 내에서만 접근이 가능하다.
                   -> Filter는 Web Application에 등록한다. 
         2) 사용 - Interceptor는 메서드 구현이 필요하고, 로그인 체크, 권한체크 등에 사용된다.
                   -> Interceptor를 로그인 처리에 사용하면 중복 코드가 줄어들 수 있는 장점이 있다.
                      Filter는 보통 Web.xml에 등록하고 인코딩 변환처리, xss방어 등의 요청에 대한 처리에 이용한다.
                   -> *XSS : 기초적인 취약점 공격 방법의 일종으로, 악의적인 사용자가 공격하려는 사이트에 스크립트를 넣는 기법을 말 
                             한다.
         3) Filter와 Interceptor는 실행되는 시점이 다르다.
            -> Interceptor는 Handler를 실행하기전(preHandle), Handler를 실행한 후(postHandle), view를 렌더링한 후 
               (afterCompletion) 등
               Servlet내에서도 메서드에 따라 실행 시점을 다르게 가져간다.
            -> Filter는 Servlet에서 처리하기 전후를 다룰 수 있다.

      3. Interceptor에서만 할 수 있는 것
         - AOP 흉내를 낼 수 있다.
           @RequestMapping 선언으로 요청에 대한 HandlerMethod(@Controller의 메서드)가 정해졌다면, handler라는 이름으로 
           HandlerMethod가 들어온다.
           HandlerMethod로 메서드 등 추가적인 정보를 파악해서 로직 실행 여부를 판단할 수 있다.
         - View를 렌더링하기 전에 추가 작업을 할 수 있다.
           예를 들어 웹 페이지가 권한에 따라 GNB(Global Navigation Bar)이 항목이 다르게 노출되어야 할 때 등의 처리를 하기 좋다.

      4. Filter에서만 할 수 있는 것
         ServletRequest 혹은 ServletResponse를 교체할 수 있다.
         ex) public class SomeFilter implements Filter {
             //...

                public void doFilter(ServletRequest request, ServletResponse response, FilterChain chain) {
                    chain.doFilter(new CustomServletRequest(), new CustomResponse());
                }
             }
             -> HttpServletRequest의 body(ServletInputStream의 내용)를 로깅하는 것을 예로 들 수 있다.
                HttpServletRequest는 body의 내용을 한 번만 읽을 수 있다.
                Rest API Application을 작성할 때, 흔히 json 형식으로 요청을 받는다.
                @Controller(Handler)에 요청이 들어오면서 body를 한 번 읽게 된다.
                때문에 Filter나 Interceptor에서는 body를 읽을 수 없다. (IOException이 발생)
                body를 로깅하기 위해서는 HttpServletRequest를 감싸서 여러 번 inputStream을 열 수 있도록 커스터마이징된 
                ServletRequest를 쓸 수 밖에 없다.
                ex) public class SomeFilter implements Filter {
                       //...

                       public void doFilter(ServletRequest request, ServletResponse response, FilterChain chain) {
                          chain.doFilter(new BodyCachedServletRequestWrapper(request), response);
                       }
                    }

      AOP(Aspect-Oriented Programming) : 1. 관점(관심) 지향 프로그래밍이란 뜻으로, DI와 달리 애플리케이션 전체에 걸쳐 사용되는 공 
                                         통 된 기능을 추출하여 재사용하도록 지원한다.
                                         2. 가로(횡단)영역의 공통된 부분을 잘라냈다고 하여, AOP를 크로스 컷팅(Cross-Cutting)이 
                                            라고 불리기도 한다.
                                            ex) 로깅, 트랜잭션, 보안 등

      WebContentInterceptor : 1. 요청을 검사하고 응답을 준비하는 인터셉터이다.
                              2. 지원되는 메소드 및 필수 세션을 점검하고 지정된 CacheControl 빌더를 적용한다.
                                 -> *Cache : 데이터나 값을 미리 복사해 놓는 임시 장소를 가리킨다
                                    *Cache-Control : 캐시 제어 지시문은 누가 어떤 조건에서 얼마나 오랫동안 응답을 캐시하는지 제 
                                                     어한다.
                                                     캐시 사이에서 브라우저가 개별 응답을 캐시하는 방법과 방법을 제어한다.
                               3. HandlerMapping에 의해 매핑된 컨트롤러 집합에 검사 및 준비를 적용하기위한 것이다.
                                  -> *HandlerMapping : 요청과 핸들러 객체간의 매핑을 정의하는 객체에 의해 구현되는 인터페이스이 
                                                       다.
                                     DispatcherServlet에 Client로부터 Http Request가 들어오면 HandlerMapping은 요청처리를 담 
                                     당할 Controller를 mapping한다.

      xml에서의 WebContentInterceptor 속성
      1. cacheSeconds : 응답을 캐싱할 수 있는 양의 시간(초)로, 캐싱을 방지하려면 0을 넣는다.
                        ex) <property name="cacheSeconds" value="0" />
      2. UseExpiresHeader : 현재 요청에 대해 캐싱이 활성화되어있거나 명시적으로 방지된 경우에만 캐시 헤더가 적용된다.
                            ex) <property name="useExpiresHeader" value="true" />
      3. useCacheControlHeader : 현재 요청에 대해 캐싱이 활성화되어 있거나 명시 적으로 방지 된 경우에만 캐시 헤더가 적용된다.
                                 ex) <property name="useCacheControlHeader" value="true" />
      4. useCacheControlNoStore : 캐싱을 방지 할 때 HTTP 1.1 캐시 제어 헤더 값 "no-store"를 사용할지 여부를 설정하고, 기본값은 
                                  "true"이다.
                                  ex) <property name="useCacheControlNoStore" value="true" />

      REST : - REST는 Representational State Transfer라는 용어의 약자로서 웹의 장점을 최대한 활용할 수 있는 아키텍처이다.
               아키텍쳐(컴퓨터를 기능면에서 본 구성 방식. 기억 장치의 번지 방식, 입출력 장치의 구성 방식 등을 가리킨다.)
             - 자원을 이름(자원의 표현)으로 구분하여 해당 자원의 상태(정보)를 주고 받는 모든 것을 의미한다. (자원(resource)의 표현 
               (representation)에 의한 상태 전달)
               (자원 : 해당 소프트웨어가 관리하는 모든 것 ex) 문서, 그림, 데이터, 해당 소프트웨어 자체 등)
               (자원의 표현 : 그 자원을 표현하기 위한 이름 ex) DB의 학생 정보가 자원일 때, ‘students’를 자원의 표현으로 정한다.)
             - HTTP URI(Uniform Resource Identifier)를 통해 자원을 명시하고, HTTP Method(POST, GET, PUT, DELETE)를 통해 해당 
               자원에 대한 CRUD Operation을 적용하는 것을 의미한다.
               -> URI와 HTTP 메소드를 이용해 객체화된 서비스에 접근하는것이다.
             - 웹사이트의 컨텐츠 전부를 각각 하나의 자원(Resource)로 간주하여 각 자원에 대한 URI를 부여하고 HTTP URI로 모든 
               Resource을 표현할 수 있다.

             - REST 장,단점
               1. 장점
                  - HTTP 프로토콜의 인프라를 그대로 사용하므로 REST API 사용을 위한 별도의 인프라를 구출할 필요가 없다.
                  - HTTP 프로토콜의 표준을 최대한 활용하여 여러 추가적인 장점을 함께 가져갈 수 있게 해준다.
                  - HTTP 표준 프로토콜에 따르는 모든 플랫폼에서 사용이 가능하다.
                  - Hypermedia API의 기본을 충실히 지키면서 범용성을 보장한다.
                  - REST API 메시지가 의도하는 바를 명확하게 나타내므로 의도하는 바를 쉽게 파악할 수 있다.
                  - 여러가지 서비스 디자인에서 생길 수 있는 문제를 최소화한다.
                  - 서버와 클라이언트의 역할을 명확하게 분리한다.

               2. 단점
                  - 표준이 존재하지 않는다.
                  - 사용할 수 있는 메소드가 4가지 밖에 없다.
                  - HTTP Method 형태가 제한적이다.
                  - 브라우저를 통해 테스트할 일이 많은 서비스라면 쉽게 고칠 수 있는 URL보다 Header 값이 왠지 더 어렵게 느껴진다.
                  - 구형 브라우저가 아직 제대로 지원해주지 못하는 부분이 존재한다.
                    -> PUT, DELETE를 사용하지 못한다.
                       pushState를 지원하지 않는다.
               
             - REST가 필요한 이유
               1. 애플리케이션 분리 및 통합
               2. 다양한 클라이언트의 등장
               3. 최근의 서버 프로그램은 다양한 브라우저와 안드로이폰, 아이폰과 같은 모바일 디바이스에서도 통신을 할 수 있어야 한 
                  다.
               4. 이러한 멀티 플랫폼에 대한 지원을 위해 서비스 자원에 대한 아키텍처를 세우고 이용하는 방법을 모색한 결과, REST에 관 
                  심을 가지게 되었다.

             - REST의 특징
               1. Uniform (유니폼 인터페이스) : Uniform Interface는 URI로 지정한 리소스에 대한 조작을 통일되고 한정적인 인터페이 
                  스로 수행하는 아키텍처 스타일이다.
               2. Stateless (무상태성) : 상태가 있다 없다는 의미는 사용자나 클라이언트의 컨택스트를 서버쪽에 유지 하지 않는다는 의 
                  미한다.
                  세션이나 쿠키등을 별도로 관리하지 않고 API서버는 요청만을 들어오는 메시지로만 처리하기 때문에 구현이 단순하다.
               3. Cacheable (캐시 처리 가능) : REST의 가장 큰 특징 중 하나는 HTTP라는 기존 웹표준을 그대로 사용한다.
                                              HTTP가 가진 캐싱 기능이 적용 가능하고 HTTP 프로토콜 표준에서 사용하는 Last- 
                                              Modified태그나 E-Tag를 이용하면 캐싱 구현이 가능하다.
               4. Self-descriptiveness (자체 표현 구조) : REST의 또 다른 큰 특징 중 하나는 REST API 메시지만 보고도 이를 쉽게 이 
                                                         해 할 수 있는 자체 표현 구조로 되어 있다는 것이다.
               5.  Client - Server Architecture (클라이언트 - 서버 구조) : REST 서버는 API를 제공하고, 제공된 API를 이용해서 비 
                                                                         즈니스 로직 처리 및 저장을 책임진다.
                                                                         클라이언트의 경우 사용자 인증이나 컨택스트(세션,로그인 
                                                                         정보)등을 직접 관리하고 책임진다.
                                                                      서로간의 의존성이 줄어들게 된다.
               6. 계층형 구조 : 클라이언트 입장에서는 REST ApI 서버만 호출한다.
                               REST 서버는 다중 계층으로 구성될 수 있다.
                               ex) 보안, 로드 밸런싱, 암호화, 사용자 인증등등 추가하여 구조상의 유연성을 줄 수 있다.

               consumes : 1. 수신 하고자하는 데이터 포맷을 정의한다. (요청 미디어 타입 선언)
                          2. 수신 가능한 미디어 타입을 지정해 매핑을 제한하고 Content-Type 요청 헤더가 지정한 미디어 타입과 일치 
                             할 경우만 요청이 매칭된다.
                             (클라이언트 -> 서버)
                          3. 미디어 타입 표현식에서 Context-Type을 제외한 모든 요청과 매칭되도록 !text/plain처럼 부정문 사용 가 
                             능하다.
                          4. 타입수준(@Consumes), 메서드 수준(@RequestMapping(consumes=))에서 지원한다.
                          5. 타입수준에서 사용시 메서드수준의 consumes의 타입이 타입수준의 consumes의 타입을 확장하는 것이 아니라 
                             오버라이드한다.
                produces : 1. 출력하고자하는 데이터 포맷을 정의한다. (응답 미디어 타입 선언)
                           2. Accept 요청헤더와 일치할 경우에만 매칭이 된다.
                              (서버 -> 클라이언트)
                           3. consumes와 같이 부정문 사용 가능하다.
                           4. 타입수준과 메서드 수준에서 지원한다.
                           5. 타입수준에서 사용시 메서드수준의 produces의 타입이 타입수준의 produces의 타입을 확장하는 것이 아니 
                              라 오버라이드한다.
                 MIME 타입 : 클라이언트에게 전송된 문서의 타입을 알려주기 위한 메커니즘이다. (매커니즘 : 사물의 작용 원리나 구조. 
                             순화어는 `체제')
                             브라우저가 리소스를 내려받았을 때 해야 할 동작을 결정하기 위해 MIME 타입을 사용한다.
                             (웹에서는 파일 확장자가 의미가 없다. -> 문서와 함께 웹에서 가장 적절한 타입인 MIME 타입을 전송)
                 MediaType : 추상화 클래스로 MimeType을 상속(extends)하고 Serializable(implements)을 구현한다.
                             HTTP 사양에 정의된대로 인터넷 미디어 유형을 나타낸다.
                 MimeType : MIME 유형을 나타내며 이후 HTTP를 비롯한 다른 인터넷 프로토콜에서 사용된다.
                 MediaType의 필드 : https://docs.spring.io/spring-framework/docs/current/javadoc- 
                                    api/org/springframework/http/MediaType.html 

                 HTTP 요청 헤더 : https://www.zerocho.com/category/HTTP/post/5b3ba2d0b3dabd001b53b9db
         
             - REST의 구성
               1. 자원(Resource) - URI
               2. 행위(Verb) - HTTP Method (GET, PUT, POST, DELETE등등)
               3. 표현(Representations)

             - REST 예제 : https://blog.outsider.ne.kr/902

      REST API : - REST 기반으로 서비스 API를 구현한 것이다.
                   (API : 데이터와 기능의 집합을 제공하여 컴퓨터 프로그램간 상호작용을 촉진하며, 서로 정보를 교환가능 하도록 하는 
                    것이다.)
                 - 최근 OpenAPI(누구나 사용할 수 있도록 공개된 API: 구글 맵, 공공 데이터 등),
                   마이크로 서비스(하나의 큰 애플리케이션을 여러 개의 작은 애플리케이션으로 쪼개어 변경과 조합이 가능하도록 만든 아 
                   키텍처) 등을 제공하는 업체 대부분은 REST API를 제공한다.
                 - REST API spring에 내장되어 있다.

                 - REST API의 특징
                   1. REST 기반으로 시스템을 분산해 확장성과 재사용성을 높여 유지보수 및 운용을 편리하게 할 수 있다.
                   2. REST는 HTTP 표준을 기반으로 구현하므로, HTTP를 지원하는 프로그램 언어로 클라이언트, 서버를 구현할 수 있다.

                 - REST API 디자인 가이드
                   1. URI는 Resource(자원)를 표현해야 한다.
                      ex) GET /course/insert/inform -- X
                          GET /course/inform -- O
                          -> HTTP Method (GET, PUT, POST, DELETE등등)의 행위가 URI 표현으로 들어가서는 안된다.
                   2. Resource(자원)에 대한 행위는 HTTP Method (GET, PUT, POST, DELETE등등)로 표현한다.
                      ex) DELETE /members/1
                          -> HTTP Method(GET, PUT, POST, DELETE등등)로 행위로 CRUD를 할 수 있다.
                          Create - 생성 - INSERT
                          Read(또는 Retrieve) - 읽기(또는 인출) - SELECT
                          Update - 갱신 - UPDATE
                          Delete(또는 Destroy) - 삭제(또는 파괴) - DELETE
         
                 - URL 설계시 주의사항 (https://blog.appkr.kr/files/again2011_workshop_keynote_2.pdf)
                   1. 소문자를 되도록이면 사용한다.
                      - 예를 들어 test.com의 자원(Resource) Test와 test가 있지만 대소문자에 따라 구분하기 때문에 다른 자원 
                        (Resource)으로 인식하게 된다.
                      - RFC 3986(URI 문법 형식)은 URI 스키마와 호스트를 제외하고는 대소문자를 구별하도록 규정하고 있다.
                      ex) http://test.com/Test
                          http://test.com/test
                          -> 서로 다른 Resource : Test, test
                   2. 하이픈(-)은 URI 가독성을 높이는데 사용한다.
                      - 경로(Path)에 띄어쓰기가 들어가는 경우 '%20'이 문자가 들어가 가독성이 매우 떨어진다.
                      - 하이픈(-)을 사용하여 띄어쓰기를 대체하고 가독성을 높일 수 있다.
                   3. 확장자를 사용하지 않는다.
                      - REST API에서는 확장자를 사용하지 않으면서 자원(Resource)을 다루는 데 더 유연해 진다.
                      - 확장자 대신에 Accept Header를 사용하여 문제를 해결한다.
                      ex) http://test.com/test.jpg -- X
                          http://test.com/test -- O
                          GET /test HTTP/1.1
                          Host: test.com
                          Accept: image/jpg
                   4. 슬래시 구분자(/ )는 계층 관계를 나타내는데 사용한다.
                      ex) http://restapi.example.com/houses/apartments
                   5. URI 마지막 문자로 슬래시(/ )를 포함하지 않는다.
                     - URI에 포함되는 모든 글자는 리소스의 유일한 식별자로 사용되어야 하며 URI가 다르다는 것은 리소스가 다르다는 
                       것이고, 역으로 리소스가 다르면 URI도 달라져야 한다.
                     - REST API는 분명한 URI를 만들어 통신을 해야 하기 때문에 혼동을 주지 않도록 URI 경로의 마지막에는 슬래시(/) 
                       를 사용하지 않는다.
                       ex) http://restapi.example.com/houses/apartments/ (X)
                   6. 밑줄( _ )은 URI에 사용하지 않는다.
                      - 밑줄은 보기 어렵거나 밑줄 때문에 문자가 가려지기도 하므로 가독성을 위해 밑줄은 사용하지 않는다.
                   7. 리소스 간에는 연관 관계가 있는 경우
                      - /리소스명/리소스 ID/관계가 있는 다른 리소스명
                      ex) GET : /users/{userid}/devices (일반적으로 소유 ‘has’의 관계를 표현할 때)

                 - REST API 설계 예시
                   1. resource들의 목록을 표시(CRUD) - GET(HTTP verbs) - /resource(Route)
                   2. resource 하나의 내용을 표시(CRUD) - GET(HTTP verbs) - /resource/:id(Route)
                   3. resource를 생성(CRUD) - POST(HTTP verbs) - /resource(Route)
                   4. resource를 수정(CRUD) - PUT(HTTP verbs) - /resource/:id(Route)
                   5. resource를 삭제(CRUD) - DELETE(HTTP verbs) - /resource/:id(Route)
                      - POST : http://localhost/api/user/홍길동
                               홍길동의 user정보를 생성합니다.
                        PUT : http://localhost/api/user/홍길동
                              홍길동의 user정보를 수정합니다.
                        GET : http://localhost/api/user/홍길동
                              홍길동의 user정보를 가져옵니다.
                        DELETE : http://localhost/api/user/홍길동
                                 홍길동의 user정보를 제거합니다.
                                 -> REST API 서버에서는 동일한 URL의 경우에도 메서드에 따른 각각의 비즈니스 로직을 동작하게 된다.

                - 응답상태코드
                  1xx : 전송 프로토콜 수준의 정보 교환
                  2xx : 클라어인트 요청이 성공적으로 수행됨
                  3xx : 클라이언트는 요청을 완료하기 위해 추가적인 행동을 취해야 함
                  4xx : 클라이언트의 잘못된 요청
                  5xx : 서버쪽 오류로 인한 상태코드

                  *HTTP 상태코드 : https://ko.wikipedia.org/wiki/HTTP_%EC%83%81%ED%83%9C_%EC%BD%94%EB%93%9C

                - 요청
                  1. GET
                     - GET: GET Request는 자원의 내용을 가져오는 요청이다.
                            GET은 무조건 idempotent 해야 한다. (idempotent(멱등법칙, 멱등성) : A라는 요청의 결과는 항상 A임을 
                            보장함을 말한다.)
                            똑같은 값을 GET으로 100번 요청하면 100번 모두 똑같은 데이터가 출력됨을 보장해야 한다.
                            요청 중간에 side effect가 있을 수 있지만 클라이언트가 이를 인식할 수 없게 만들어야 하고 이를 통해 서 
                            버의 오류가 클라이언트에 전달되지 않게 할 수 있다.
                            ex) GET /korea/seoul
                                -> 서울이라는 자원을 받아오기
                     - POST : POST Request는 entity를 받아 그 entity를 생성하거나, 수정하는 역할을 담당하기 때문에 POST같은 경우 
                              에는 인증 등의 권한 설정이 필요한 경우가 많다.
                              POST는 non-idempotent한 요청이다.
                              아래의 예와 같이 클라이언트의 요청은 새로운 도시를 추가하는 요청이지만, 그 resource의 위치를 정확히 
                              명시하지 않는다.(/seoul, /newyork등)
                              그래서 클라이언트는 요청의 결과에 따라 기존 도시가 수정될 지, 아니면 새 도시가 추가될지, 그것도 아니 
                              면 korea의 속성이 변경될 지를 알 수 없다.
                              이런 경우를 non-idempotent한 경우라고 한다.
                              ex) POST /korea
                                  -> 한국에 새로운 도시를 추가 혹은 수정하기(Request Body에 자원을 서술)
                      - PUT : PUT Request는 POST Request와 거의 동일한 역할을 하지만 다른 점은 idempotent하다는 것이다.
                              그래서 URI를 통해 추가, 수정될 자원을 명시하게 된다.
                              PUT의 속성이 기존 속성보다 부족할 경우(Request Body에 인구수 등의 내용이 빠질 경우) null 혹은 빈 
                              값으로 내용이 채워지게 된다.
                              eX) PUT /korea/newyork
                                  -> 한국에 새로운 도시(뉴욕)를 추가 혹은 기존 뉴욕이란 도시를 수정하기
                      - DELETE : DELETE Request는 SQL문법의 DELETE와 일치하는 형식으로 동작한다.
                                 URI에 서술된 값을 삭제하는 역할을 담당하고, DELETE 역시 idempotent를 보장한다.
                                 SQL과 다른 점은 DELETE Request는 비동기식으로 구성될 수도 있어, 요청 즉시 삭제가 이루어지지 않 
                                 을 수도 있다.
                                 ex) DELETE /korea/newyork
                                     -> 한국에서 뉴욕이라는 도시를 삭제하기
                      - PATCH : PATCH Request는 각 entity의 속성을 수정하는 요청을 담당한다.
                                PATCH도 idempotent한 속성을 가져 PUT과 비슷해 보이지만, PATCH는 PUT과는 다르게 Request Body에 
                                명시된 필드값만을 수정하며 다른 값을 null혹은 빈값으로 수정하지 않는다.
                                ex) PATCH /korea/seoul
                                    -> 서울이라는 도시의 인구수만 수정하기(Request Body에 인구수 속성만 값 변경)

      RESTful : - RESTful은 일반적으로 REST라는 아키텍처를 구현하는 웹 서비스를 나타내기 위해 사용되는 용어이다.
                - REST API를 제공하는 웹 서비스를 ‘RESTful’하다고 할 수 있다.
                - RESTful은 REST를 REST답게 쓰기 위한 방법으로, REST 원리를 따르는 시스템은 RESTful이란 용어로 지칭된다.

                - RESTful의 목적
                  1. 이해하기 쉽고 사용하기 쉬운 REST API를 만드는 것
                  2. RESTful한 API를 구현하는 근본적인 목적이 성능 향상에 있는 것이 아니라 일관적인 컨벤션을 통한 API의 이해도 및 
                     호환성을 높이는 것이 주 동기이니,
                     성능이 중요한 상황에서는 굳이 RESTful한 API를 구현할 필요는 없다.
            
                - RESTful 하지 못한 경우
                  1. CRUD 기능을 모두 POST로만 처리하는 API
                  2. route에 resource, id 외의 정보가 들어가는 경우(/students/updateName)

      @RestControlle : @Controller + @ResponseBody
     
      Spring Framework 4.3부터 @GetMapping, @ostMapping, PutMapping, DeleteMapping, PatchMapping 내장

      @PathVariable : 1. URL의 값을 찾아서 매개변수에 넣어주는 역할이다.
                      2. 들어오는 요청에 대해 URI에서 사용되는 패턴을 식별한다.
                      3. URI에서 일부 자리 표시자를 가져 오는 데 사용된다.
                         ex) @PutMapping("/{board_seq}") // board_seq
                             public BoardVO boardModify(@PathVariable("board_seq") int board_seq, @RequestBody BoardVO 
                             boardVO) {
                             -> @PutMapping의 {board_seq}와 @PathVariable의 ("")안의 값이 같거나 값을 받는 매개변수의 값이 같 
                                아야 한다.
                                @PathVariable의 ("") 값이 있으면 매개 변수 이름이 달라도 가능하다.
                                둘 다 적어주는 것이 좋다.
                                ex) twitter.com/{userid}
                                    -> 사용자가 페이지의 의미를 알 수 있다.

      @RequestParam : 1. 리소스를 독점적으로 쿼리/검색하는 데 사용된다.
                      2. 쿼리에 영향을 미치는 데이터가 포함됩니다.
                      3. 요청 파라미터를 획득하기 위해 사용되고 요청 매개 변수를 메서드의 매개 변수에 바인딩한다.
                         ex) twitter.com?search=%23yolo
                              -> 사용자 탐색을 돕거나 직접 특정 뷰/페이지로 이동한다.
                                 @Pathvariable처럼, 매개 변수로 정보를 얻을 수 있다.

      REST Rule
      1. URI 형태
         - 슬래시 구분자('/')는 계층 관계를 나타내는데 사용한다.
         - URL 마지막 문자로 슬래시('/')를 포함하지 않는다.
         - 두 개 이상의 명사가 사용될 때에는 하이픈('-')을 사용한다.
         - URL 경로에는 소문자만 사용한다.
         - 파일 확장자는 URL에 포함시키지 않는다.

      2. URL에 관계된 리소스 모델간 VRML 다이어그램
         {collection-c}       /       {store-s}       /       {documnet-d}
                             c/
                            ->(포함 s)                 s/
                                                       -> 저장(d)

         - 도큐먼트(단수명사, 명사의 조합) : 리소스는 객체 인스턴스나 데이터베이스 레코드와 유사한 단일 개념이다.
                                           REST에서 리소스 컬렉션 내부의 단일 리소스로 볼 수 있다.
                                           상태 표현에는 일반적으로 값이 있는 필드와 다른 관련 리소스에 대한 링크가 모두 포함된 
                                           다.

         - 컬랙션(복수명사) : 컬랙션 리소스는 서버에서 관리하는 디렉터리 리소스이다.
                             클라이언트는 새로운 리소스를 컬랙션에 포함할 수 있다.
                             새로운 리소스를 만들기로 선택한 것은 컬렉션에 달려 있다.
                             컬렉션 리소스는 포함하려는 것을 선택하고 포함된 각 리소스의 URI를 결정한다.
                             ex) http://api.example.com/device-management/managed-devices
                                 http://api.example.com/user-management/users
                                 http://api.example.com/user-management/users/{id}/accounts
                                 -> managed-devices, users를 의미
                                    board/file/302 에서 board를 의미

          - 스토어(복수명사) : 클라이언트에서 관리하는 리소스 저장소이다.
                              리소스를 사용하면 API 클라이언트가 리소스를 넣거나 지우고, 업데이트 하는 것을 결정할 수 있다.
                              스스로 새로운 리소스를 생성하지 못하기 때문에 새로운 URL를 만들지 못한다.
                              대신, 각 저장된 리소스에는 클라이언트가 처음에 저장소에 넣을 때 선택한 URI가 있다.
                              ex) http://api.example.com/cart-management/users/{id}/carts
                                  http://api.example.com/song-management/users/{id}/playlists
                                  -> carts, playlists를 의미
                                     board/file/302 에서 file을 의미

           - 컨트롤러(동사) : URL 경로의 제일 마지막 부분에 동사 형태로 표시되어 해당 URL에 접근했을 때 일어날 행위를 생성한다.
                             매개 변수 및 반환 값이 있는 실행 가능한 함수와 같다.
                             생성과 관련된 요청이 POST이기 때문에 일어날 행위를 생성하는 컨트롤러 리소스에 접근하려면 POST요청을 
                             해야 한다.
                             ex) http://api.example.com/cart-management/users/{id}/cart/checkout
                                 http://api.example.com/song-management/users/{id}/playlist/play
                                 -> checkout, play를 의미

           - 도큐먼트 이름으로는 단수 명사를 사용해야 한다.
           - 컬렉션 이름으로는 복수 명사를 사용해야 한다.
             ex) http://aio.soccer.restapi.arg/leagues/seattle/teams/trebuchet/players/clauiodio
           - 스토어 이름으로는 복수 명사를 사용해야 한다.
           - 컨트롤러 이름으로는 동사나 동사구를 사용해야 한다.
             ex) http://api.example,restapi/lists/4314/dedupe
           - 경로 부분 중 변하는 부분은 유일한 값으로 대체한다.
             ex) http://api.soccer.restapi.org/leagues/{leagueId}/teams/{teamsId}/players/[playerId]

      3. 요청 메서드
         - GET 메서드는 리소스의 상태 표현을 얻는 데 사용해야 한다.
         - PUT 메서드는 리소스를 삽입하거나 저장된 리소스를 갱신하는 데 사용해 야 한다.
         - POST 메서드는 컬렉션에 새로운 리소스를 만드는 데 사용해야 한다.
         - POST 메서드는 컨트롤러를(함수) 실행하는데 사용한다.
         - DELETE 메서드는 그 부모에서 리소스를 삭제하는 데 사용해야 한다.
         - 어떤 API에서 리소스를 완전히 지우지 않고 임시 삭제 기능을 제공하거나 상태만을 바꾸는 기능을 제공하려면,
           특별한 컨트롤러 리소스를 채택하고 클라이언트가 DELETE 메서드 대신 POST 메서드를 사용해야 한다.

      4. 응답 상태 코드
         - 200(OK) : 일반적인 요청 성공을 나타내는 데 사용해야 한다.
                     응답 바디에 에러를 전송하는 데 사용해서는 안 된다
         - 201(Created) : 성공적으로 리소스를 생성했을 때 사용해야 한다
         - 204(No Content) : 응답 바디에 의도적으로 아무것도 포함하지 않을 때 사용한다
                             PUT, POST, DELETE 요청에 대한 응답으로 이용하는데, REST API가 응답 메시지의 바디에 어떠한 상태 메시 
                             지나 표현을 포함해서 보내지 않을 때 사용한다.
         - 301(Moved Permanently) : 리소스를 이동시켰을 때 사용한다
         - 400(Bad Request) : 일반적인 요청 실패에 사용해야 한다
                              서버가 구문을 인식하지 못한 경우이다.
                              리소스는 존재하지만 입력(데이터,파라미터)이 잘못되었을 경우이다.
                              ex) 리소스에 email 정보가 있는데 email이 존재하지 않음
          - 401(Unauthorized) : 클라이언트 인증에 문제가 있을 때 사용해야 한다.
                                인증이 필요함을 뜻하고 로그인이 필요한 페이지에서 로그인을 하지 않았을 경우 사용한다.
          - 403(Forbidden) : 인증 상태에 상관없이 액세스를 금지할 때 사용 해야 한다
                             클라이언트가 허용된 범위 외의 리소스에 접근하려고 할 때 REST API는 403으로 응답해야 한다.
                             서버가 요청을 거부하고 있는 것으로 사용자가 리소스에 대한 필요 권한이 없을 경우이다.
          - 404(Not Found) : 요청 URI에 해당하는 리소스가 없을 때 사용해야 한다
                             URL 경로가 잘못되었음을 의미하고 리소스(요청페이지)가 존재하지 않는 경우이다.
          - 409(Conflict) : 리소스 상태에 위반되는 행위를 했을 때 사용해야 한다
                            클라이언트가 비어 있지 않은 스토어 리소스를 삭제하라고 요청하면, REST API에서 이 응답 오류를 보낸다.
          - 500(Internal Server Error) : API가 잘못 작동할 때 사용해야 한다.
                                         서버에 오류가 발생하여 요청을 수행할 수 없는 경우이다.

      1. Jackson : JSON에 대한 고성능 자바 프로세서이다.
                   JSON뿐만 아니라 XML/YAML/CSV 등 다양한 형식의 데이터를 지원하는 data-processing 툴이다.
                   단순한 POJO를 JSON으로 변환 하는 여러 가지 작업 방법을 제공한다.
                   -> *POJO : Plain Old Java Object, 말 그대로 해석을 하면 단순한 자바 객체라는 말이다.
                              부모 클래스를 확장하지 않는다.
                              인터페이스 클래스를 구현하지 않는다.
                              어노테이션을 포함하지 않는다.
                              어떠한 제약이 없는 자바 객체이다.
                              ex) domain 객체 클래스
                              매핑을 위한 어노테이션도 제공한다.
                              -> annotation 방식으로 메타 데이타를 기술할 수 있으므로 JSON 의 약점 중 하나인 문서화와 데이터 
                                 validation 문제를 해결할 수 있다.
                                 스트림 방식이므로 속도가 빠르며 유연하며 다양한 third party 데이터 타입을 지원한다.

      ObjectMapper : POJO 또는 JSON 사이의 JSON 읽기, 쓰기 기능과 변환 수행 관련 기능을 제공한다.

      Json 특수 문자 이스케이프 처리 : \를 사용하여 Json 출력의 특수 문자를 이스케이프 처리한다.
                                     ex) "{\"name\":\"My bean\"}";
                                         "{\"name\":\"My bean\",\"attr2\":\"val2\",\"attr1\":\"val1\"}";
                                         -> 따옴표(") 앞에 \(역슬래시)를 넣어 이스케이프 처리한다.(\")
                                            역슬래시(\) -> (\\), 슬래시(/) -> (\/)

      parsing : 형변환과는 다른 의미로, 다른 형식으로 저장된 데이터를 원하는 형식의 데이터로 변환하는 것이다.
                 ex) parseInt(3)
                     -> 3이라는 스트링형 데이터를 정수 3으로 가공한다.
                        parsing은 일련의 문자열을 의미있는 token(어휘 분석의 단위)으로 분해하고 그것들로 이루어진 Parse tree를 만 
                        드는 과정이다.
                     -> 이루고 있는 구성 성분으로 문장을 분해하고, 분해한 구성 성분 사이의 위계 관계를 분석하여 문장의 구조를 결정 
                        한다.
                     -> 데이터를 분해 분석하여, 원하는 형태로 조립하고 다시 빼내는 프로그램을 말한다.
                        어떤 문장을 분석하거나 문법적 관계를 해석하는 행위이다.
                        프로그램을 compile하는 과정에서 특정 프로그래밍 언어가 제시하는 문법을 잘 지켜서 작성하였는지 compiler가 
                        검사한다.
                        인터넷에 주어진 정보를 내가 원하는대로 가공하여 서버에서 원하는 때 불러올 수 있도록 한다.

      Parser : Compiler의 일부로서 원시 프로그램 Markup Tag 등을 입력으로 받아들여서 구분을 해석 할 수 있는 단위로 여러 부분으로 
               해석해 주는 역할을 한다.
               -> Compiler나 Interpreter(해석)에서 원시 프로그램을 읽어 들여, 그 문장의 구조를 알아내는 Parsing을 행하여 주는 프 
                  로그램이다.

                  원시 프로그램(Markup Tag)                              구문을 해석할 수 있는 단위
                             JSON                ->     PARSER     ->              XML
                             XML                                                 Document
                             HTML                                                 Array

      Jackson Json Annotation(Serialization : 직렬화)
      1. @JsonAnyGetter
         - com.fasterxml.jackson.annotation.JsonAnyGetter
         - Map 엔티티를 직렬화할 때, 해당 Map의 모든 key, value를 표준 일반 속성으로 직렬화한다.
         - key, value값을 POJO에 포함된 member변수와 함께 직렬화된다.

         ex) 적용전 
             public class ExtendableBean {
                private String name;
                private Map<String, String> properties;
      
                public Map<String, String> getProperties() {
                   return properties;
                }
             }
             -> {
                   "name":"My bean",
                   "properties": {
                      "attr2":"val2",
                      "attr1":"val1"
                   }
                }
         -----------------------------------------------------------
             적용후
             public class ExtendableBean {
               private String name;
               private Map<String, String> properties;
            
               @JsonAnyGetter // Anotation 추가
               public Map<String, String> getProperties() {
                  return properties;
               }
             }
             -> {
                  "name":"My bean",
                  "attr2":"val2",
                  "attr1":"val1"
                }

      2. @JsonGetter
         - com.fasterxml.jackson.annotation.JsonGetter
         - 직렬화 시 Getter 기반으로 key가 생성이 되는데, 해당 Getter의 key값을 제어한다.
         - Getter메소드가 액세스하는데 사용되는 속성의 이름을 정의한다.

         ex) 적용전
             public class ExtendableBean {
               private String id;
               private String name;
          
               public String getId() {
                  return id;
               }
      
               public String getName() {
                  return name;
               }
             }
             -> {
                  "id":"example",
                  "name":"tester",
                }
            -------------------------------------------------------
             적용후
             public class ExtendableBean {
               private String id;
               private String name;
               
               public String getId() {
                  return id;
               }
               
               @JsonGetter("theName") // Annotation 추가
               public String getName() {
                  return name;
               }
             }
             -> {
                   "id":"example",
                   "theName":"tester",
                }
                -> 기존(name)에서 JsonGetter로 설정한 이름(theName)으로 key값이 변경된다.

      3. @JsonPropertyOrder
         - com.fasterxml.jackson.annotation.JsonPropertyOrder
         - member의 직렬화 순서를 변경한다.
         - 우선순위로 해당 어노테이션의 member부터 정렬되고 나머지는 순서대로 정렬된다.
         - alphabetic : 어노테이션에 포함되지 않은 속성의 순서를 정의한다.
                        1. true : 사전순으로 정렬한다.
                        2. false : 순서가 정의되지 않는다.(default값)
         
         ex) 적용전
             public class ExtendableBean {
               private String id;
               private String name;
             }
             -> {
                  "id":"example",
                   "name":"tester",
                }
         ---------------------------------------------------------------
             적용후
             @JsonPropertyOrder({"name", "id"}) // Annotation 추가
             public class ExtendableBean {
               private String id;
               private String name;
             }
             -> {
                  "name":"tester",
                   "id":"example"
                }

      4. @JsonRawValue
         - com.fasterxml.annotation.JsonRawValue
         - Json 문자열 그대로 직렬화하여 Json 데이터로 변경한다.
         - Json에서 이미 직렬화된 값을 삽입할 때 사용된다.
      
         ex) 적용전
             public static class ExtendableBean {
                private String name;
                private String jsonString;
             }
             -> {
                  "name":"tester",
                  "jsonString":"{\n  \"attr\":false\n}"
                }
         ---------------------------------------------------------
             적용후
             public static class ExtendableBean {
               private String name;
      
               @JsonRawValue // Annoatiton 추가
               private String jsonString;
             }
             -> {
                  "name":"tester",
                  "jsonString":{
                  "attr":false
                   }
                }

      5. @JsonValue
         - com.fasterxml.jackson.annotation.JsonValue
         - 객체를 해당값으로 직렬화한다.
         - Enum의 Getter에 @JsonValue 적용시 Enum Getter의 값이 직렬화된다.
         - Enum 값 집합이 일정하고 매핑을 정의할 수 있기 때문에 가능하지만 POJO 유형의 역직렬화에는 사용되지 않는다.
      
         ex) 적용전
             public enum ExEnum {
               TYPE1("Type AAA");
      
               private String description;
      
               ExEnum(String description) {
                  this.description = description;
               }
      
               public String getDescription() {
                   return description;
               }
             }
             -> TYPE1
         -------------------------------------------------------------
             적용후
             public enum ExEnum {
               TYPE1("Type AAA");
      
               private String description;
      
               ExEnum(String description) {
                  this.description = description;
               }
      
               @JsonValue // Annotation 추가
               public String getDescription() {
                  return description;
               }
             }
             -> Type AAA

      6. @JsonRootName
         - com.fasterxml.jackson.annotation.JsonRootName
         - Root의 이름을 지정한다.
         - 객체 상단에 어노테이션을 작성하면 해당 객체 직렬화 시 어노테이션의 value값으로 래핑된다.
         - 래핑이 사용 가능한 경우 Root 수준의 래핑에 사용할 이름을 나타내는 데 사용된다.

         ex) 적용전
             public class ExtendableBean {
               private String id;
               private String name;
             }
             -> {
                  "id":"example",
                  "name":"tester",
                }
         ------------------------------------------
             적용후
             @JsonRootName("user") // Annotation 추가
             public class ExtendableBean {
               private String id;
               private String name;
             }
             -> {
                  "user":{
                           "name":"tester",
                           "id":"example"
                         }
                }

      7. @JsonSerialize
         - com.fasterxml.jackson.databind.annotation.JsonSerialize
         - member를 사용자가 직접 직렬화한다.
      
         ex) 적용전
             public class ExtendableBean {
             private String name;
             // 2019-02-13
             private Date date;
             }
             -> {
                  "name":"tester",
                  "date":1548169320000
                }
         --------------------------------------------------
         ex) 적용후
             public class ExtendableBean {
               private String name;
               // 2019-02-13
               @JsonSerialize(using = CustomDateSerializer.class) // Annotation 적용
               private Date date;
             }
      
             // Custom JsonSerializer 구현
             public static class CustomDateSerializer extends JsonSerializer<Date> {
               private static SimpleDateFormat formatter = new SimpleDateFormat("yyyy-MM-dd");
      
               @Override
               public void serialize(Date date, JsonGenerator gen, SerializerProvider serializers) throws IOException {
                  gen.writeString(formatter.format(date));
               }
             }
             -> {
                  "name":"tester",
                  "date":"2019-02-23"
                }

      Jackson Json Annotation(Deserialization : 역직렬화)
      1. @JsonCreator
         - com.fasterxml.jackson.annotation.JsonCreator
         - 연관된 클래스의 새 인스턴스를 인스턴스화하는 데 사용할 생성자 및 Factory method로 정의하는 데 사용할 수 있다.
         - @JsonProperty 없는 단일 argument 생성자/Factory method
           :  "Delegate(대리, 대표) Creator"라고 불리는데,이 경우 Jackson은 먼저 JSON을 argument type으로 바인딩한 다음 creator            
              를 호출한다.
              종종 JsonValue(직렬화에 사용됨)와 함께 사용된다.
         - 모든 argument가 @JsonProperty 또는 @JacksonInject로 처리된 생성자/Factory method
           : 모든 @JsonProperty 어노테이션이 매개 변수 이름을 감지할 수 있는 확장 모듈 중 하나를 사용하지 않는 실제 이름을 지정해            
             야 매개 변수 이름을 감지 할 수 있다.
         - JSON key와 멤버 필드명이 다를 경우 매칭한다.

      Factory method : 부모(상위)클래스에 알려지지 않은 구체 클래스를 생성하는 패턴이다.
                       자식(하위)클래스가 어떤 객체를 생성할지를 결정하도록 하는 패턴이기도 하다.
      
      creator : Creator는 자신의 서브 클래스를 통해 실제 필요한 Factory method를 정의하여 적절한 ConcreteProduct의 인스턴스를 반            
                환할 수 있게 한다.

         ex) 적용전
             {
               "id":1,
                "theName":"My bean"
             }
             ----------------------------
         ex) 적용후
             public class ExtendableBean {
               private String id;
               private String name;
             
               @JsonCreator // Annotation 추가
               public ExtendableBean(@JsonProperty("id") int id,
                                     @JsonProperty("theName") String name) {
                  this.id = id;
                  this.name = name;
               }
             }
      
             @Test
             public void jsonCreatorTest() throws IOException {
               String jsonString = "{\"id\":1,\"theName\":\"My bean\"}";
            
               ExtendableBean extendableBean = new ObjectMapper()
                   .readValue(jsonString, ExtendableBean.class);
                
               assertThat(extendableBean.getName()).isEqualTo("My bean");
             }

      ORM(Object Relational Mapping : 객체의 관계를 연결)
      1. 객체와 DB의 테이블이 매핑을 이루는 것을 말한다.
      2. 특정 데이터베이스에 종속된 개념이 아니고, 객체지향의 객체와 데이터베이스의 개체를 매핑시킨다는 추상적인 개념이다.
      3. ORM을 자바에서 구현하기 위해서 사용되는 것이 JPA이다. 
      4. ORM을 이용하면 SQL Query가 아닌 직관적인 코드(메서드)로서 데이터를 조작할 수 있다.

      JPA(Java Persistent API)
      1. JPA란 자바 ORM 기술에 대한 API 표준 명세를 의미한다.
      2. JPA는 ORM을 사용하기 위한 인터페이스를 모아둔 것이다.
      3. 자바를 이용해서 데이터를 관리(유지)하는 기법이다.
      
      Spring Data JPA : JPA 기술을 스프링 개발에서 이용할 수 있도록 돕는 라이브러리이다.

      Query메서드명
      1. By : criteria(표준들,기준들,척도들)의 시작을 가리키는 구별자로 동작한다.
      2. Person이 Zipcode를 가지고 있는 Address를 가지고 있는 경우
         ex) List<Person> findByAddressZipCode(ZipCode zipCode);
             -> 이와 같이 표현하고 x.address.zipCode 이라는 속성에 접근하게 된다.
                만약 Person에 AddressZip라는 속성이 있으면 x.addressZip.code로 잘못 접근한다.
      3. Person이 Zipcode를 가지고 있는 Address를 가지고 있고, AddressZip이라는 속성도 가지고 있을 경우
         ex) List<Person> findByAddress_ZipCode(ZipCode zipCode);
             -> person의 code를 가져오지 않고 Addreess의 Zipcode를 가져오고 싶다면 ('_') 사용한다. ('_'뒤에도카멜케이스 사용)
      4. first, top : 쿼리 결과 Limit
         ex) Page<User> queryFirst10ByLastname(String lastname, Pageable pageable);
             List<User> findFirst10ByLastname(String lastname, Sort sort);
             Slice<User> findTop3ByLastname(String lastname, Pageable pageable);
      5. And
         ex) findByLastnameAndFirstname
             -> ...where x.lastname = ? and x.firstname = ?
      6. Or
         ex) findByLastnameOrFirstname
             -> ...where x.lastname = ? or x.firstname = ?
      7. Is, Equals
         ex) findByFirstname, findByFirstnameIs, findByFirstnameEquals
             -> ...where x.firstname = ?
      8. Between
         ex) findByStartDateBetween
             -> ...where x.startDate between ? and ?
      9. LessThan
         ex) findByAgeLessThan
             -> ...where x.age < ?
      10. LessThanEqual
          ex) findByAgeLessThanEqual
              -> ...where x.age <= ?
      11. GreaterThan
          ex) findByAgeGreaterThan
              -> ...where x.age > ?
      12. GreaterThanEqual
          ex) findByAgeGreaterThanEqual
              -> ...where x.age >= ?
      13. After
          ex) findByStartDateAfter
              -> ...where x.startDate > ?
      14. Before
          ex) findByStartDateBefore
              -> ...where x.startDate < ?
      15. IsNull
          ex) findByAgeIsNull
              -> ...where x.age is null
      16. IsNotNull, NotNull
          ex) findByAge(Is)NotNull
              -> ...where x.age not null
      17. Like
          ex) findByFirstnameLike
              -> ...where x.firstname like ?
      18. NotLike
          ex) findByFirstnameNotLike
              -> ...where x.firstname not like ?
      19. StartingWith
          ex) findByFirstnameStartingWith
              -> ...where x.firstname like ? (parameter bound with appended % : %가 뒤에 붙은 매개 변수)
      20. EndingWith
          ex) findByFirstnameEndingWith
              -> ...where x.firstname like ? (parameter bound with prepended % : %가 앞에 붙은 매개 변수)
      21. Containing
          ex) findByFirstnameContaining
              -> ...where x.firstname like ? (parameter bound wrapped in % : %에 감싸진 매개 변수)
      22. OrderBy
          ex) findByAgeOrderByLastnameDesc
              -> ...where x.age =? order by x.lastname desc
      23. Not
          ex) findByLastnameNot
              -> ...where x.lastname <> ? : lastname은 ?가 아니다("<>").
      24. In : Collection의 하위클래스를 받거나 배열, 가변인자들을 받을 수 있다.
          ex) findByAgeIn(Collection<Age> ages)
              -> ...where x.age in ?
      25. NotIn : Collection의 하위클래스를 받거나 배열, 가변인자들을 받을 수 있다.
          ex) findByAgeNotIn(Collection<Age> age)
              -> ...where x.age not in ?
      26. True
          ex) findByActiveTrue()
              -> ...where x.active = true
      27. False
          ex) findByActiveFalse()
              -> ...where x.active = false
      28. IgnoreCase : 대소문자 무시
          ex) findByFirstnameIgnoreCase
              -> ...where UPPER(x.firstname) = UPPER(?)

      Repository 쿼리 키워드
      (Logical keyword : Keyword expressions)
      1.  AND                 : And
      2.  OR                  : Or
      3.  ATFER               : After, IsAfter
      4.  BEFORE              : Before, IsBefore
      5.  CONTAINING          : Containing, IsContaining, Contains
      6.  BETWEEN             : Between, IsBetween
      7.  STARTING_WITH       : StartingWith, IsStartingWith, StartsWith
      8.  ENDING_WITH         : EndingWith, IsEndingWith, EndsWith
      9.  EXISTS              : Exists
      10. FALSE               : False, IsFalse
      11. GREATER_THAN        : GreaterThan, IsGreaterThan
      12. GREATER_THAN_EQUALS : GreaterThanEqual, IsGreaterThanEqual
      13. IN                  : In, IsIn
      14. IS                  : Is, Equals, (or no keyoword)
      15. IS_NOT_NULL         : NotNull, IsNotNull
      16. IS_NULL             : Null, IsNull
      17. LESS_THAN           : LessThan, IsLessThan
      18. LESS_THAN_EQUAL     : LessThanEqual, IsLessThanEqual
      19. LIKE                : Like, IsLike
      20. NEAR                : Near, IsNear
      21. NOT                 : Not, IsNot
      22. NOT_IN              : NotIn, IsNotIn
      23. NOT_LIKE            : NotLike, IsNotLike
      24. REGEX               : Regex, MatchesRegex, Matches
      25. TRUE                : True, IsTrue
      26. WITHIN              : WithIn, IsWithIn
      
      @Query : 비교적 간단한 쿼리들에 사용한다.
               @Query메소드들 통해서 그들을 도메인 클래스에 어노테이션 하지 않고 직접적으로 바인딩할수가 있다.
               domain 클래스에서 영속 특징을 가진 정보를 없애게 해주며, 쿼리를 Repository 인터페이스 근처로 위치하게 해준다.
               ex) public interface UserRepository extends JpaRepository<User, Long> {
                     @Query("select u from User u where u.emailAddress = ?")
                     User findByEmailAddress(String emailAddress);
                   }
                   --------------------------------------------------------------------
                   public interface UserRepository extends JpaRepository<User, Long> {
                     @Query("select u from User u where u.firstname like %?1")
                     List<User> findByFirstnameEndsWith(String firstname);
                   }

      Spring Data JPA 레퍼런스 문서 번역 : http://arahansa.github.io/docs_spring/jpa.html
      Querydsl 레퍼런스 문서 번역 : http://www.querydsl.com/static/querydsl/4.0.1/reference/ko-KR/html_single/

      부트스트랩(Bootstrap) : 웹사이트를 쉽게 만들 수 있게 도와주는 HTML, CSS, JS 프레임워크이다.
                             하나의 CSS로 휴대폰, 태블릿, 데스크탑까지 다양한 기기에서 작동한다.
                             다양한 기능을 제공하여 사용자가 쉽게 웹사이트를 제작, 유지, 보수할 수 있도록 도와준다.

      리펙토링
      1. 소프트웨어를 보다 쉽게 이해할 수 있도록 만드는 작업이다.
      2. 리팩토링은 들어가는 리소스를 최소화하기 위해서 외부동작을 바꾸지 않으면서 내부 구조를 개선하는 방법으로 진행이 된다.
      3. ex) - 중복된 코드를 하나의 메서드로 빼낸다.
             - 메서드 이름이 지나치게 길 때 한 번에 기능을 파악할 수 있도록 한다.
             - 클래스가 지나치게 클 때 중복된 변수가 없는지 확인한다.
             - 클래스가 역할을 하고 있지 않을 때 제거한다.
             - 필요하지 않는 기능을 위한 코드는 제거한다.
             - 임시 필드(특정 환경에서만 set과 같이 사용되는 경우)가 있을 때 제거한다.
             - 메시지 체인(어떤 객체를 얻기위해 다른 객체에 물어보고 다른 객체가 또 다른 객체에게 물어보는 것)이 있을 때 제거한      
               다.
             - 미들 맨(클래스의 인터페이스에서 대부분 다른 클래스로 위임을 하고 있는 클래스)이 있을 때 제거한다.
             - 클래스들이 결합도가 높을 때 리팩토링이 필요하다.
             - 다른 인터페이스를 가진 대체 클래스가 있을 때 중복을 제거한다.
             - 불완전한 라이브러리 클래스는 제거한다. (필요한 기능을 가지고 있지 않거나 추가하는 것을 거부하는 라이브러리 클래      
               스)
             - 데이터 클래스(필드와 그 필드의 set/get 메서드만 있는 클래스)가 있을 때 제거한다.
             - 클래스 상속 구조가 잘못 되었을 때 제거한다.
             - 주석이 많은 코드는 불필요한 주석을 제거한다.
             - 하나의 메서드에 두 가지 기능이 있을 때 2개로 나눠준다.

      메타 어노테이션 : 메타 어노테이션을 이용해 커스텀 어노테이션을 작성할 수 있다.
                       커스텀 어노테이션 : 1. 어노테이션을 정의한다.
                                          2. 어노테이션을 클래스에서 사용한다.(타겟에 적용)
                                          3. 어노테이션을 이용하여 실행한다.
                       종류
                       1. @Retention : 자바 컴파일러가 어노테이션을 다루는 방법을 기술하며, 특정 시점까지 영향을 미치는지를 결정한 
                                       다.
                                       - RetentionPolicy.SOURCE : 컴파일 전까지만 유효(컴파일 이후에는 사라짐)
                                       - RetentionPolicy.CLASS : 컴파일러가 클래스를 참조할 때까지 유효
                                       - RetentionPolicy.RUNTIME : 컴파일 이후에도 JVM에 의해 계속 참조가 가능(리플렉션 사용)
                                         *리플렉션 : 구체적인 클래스 타입을 알지 못해도, 그 클래스의 메소드, 타입, 변수들을 접근      
                                                     할 수 있도록 해주는 자바 API이다.
                       2. @Target : 어노테이션을 적용할 위치를 선택한다.
                                    - ElementType.PACKAGE : 패키지 선언
                                    - ElementType.TYPE : 타입 선언
                                    - ElementType.ANNOTATION_TYPE : 어노테이션 타입 선언
                                    - ElementType.CONSTRUCTOR : 생성자 선언
                                    - ElementType.FIELD : 멤버 변수 선언
                                    - ElementType.LOCAL_VARIABLE : 지역 변수 선언
                                    - ElementType.METHOD : 메서드 선언
                                    - ElementType.PARAMETER : 전달인자 선언
                                    - ElementType.TYPE_PARAMETER : 전달인자 타입 선언
                                    - ElementType.TYPE_USE : 타입 선언
                       3. @Documneted : 해당 어노테이션을 Javadoc에 포함시킨다.
                                        javadoc2으로 api 문서를 만들 때 어노테이션에 대한 설명도 포함하도록 지정해준다.
                                        *javadoc : 자바에서 지정한 형태의 주석들을 인식하여 html로 된 API 문서 형태로 만들어주는       
                                                   도구이다.
                       4. @Inherited : 어노테이션의 상속을 가능하게 한다.
                       5. @Repeatable : Java8부터 지원하며, 연속적으로 어노테이션을 선언할 수 있게 해준다.

      YAML(YAML Ain't Markup Language) : 여러 프로그래밍 언어에서 사용 가능한 가볍고 이해하기 쉬운 형태를 표방하는 데이터 직렬화 
                                         양식이다.

      @ModelAttribute
      1. 도메인 오브젝트나 DTO의 property에 요청 파라미터를 바인딩해서 한번에 받을 수 있다. (@RequestParam은 1:1 매칭)
         ex)  public ModelAndView userSave(@ModelAttribute("userVo") UserVO userVo, Model model)
              -> @ModelAttribute("userVO")를 @ModelAttribute로 가능하다.
      2. submit된 폼의 내용을 저장해서 전달받거나, 다시 view로 넘겨서 출력하기 위해 사용된다.
      3. @ModelAttribute는 생략이 가능하다.
      4. 컨트롤러가 retrun하는 Model에 파라미터로 전달한 오브젝트를 자동으로 추가해준다.
         -> 다른 이름을 지정하여 사용할 수 있다.
      5. @ModelAttribute가 설정된 메서드는 @RequestMapping 어노테이션이 적용된 메서드보다 먼저 호출된다.
      6. @ModelAttribute 메서드 실행 결과로 리턴된 객체는 자동으로 Model에 저장된다.
      7. view에서 사용할 데이터를 설정할 수 있다.

      slf4j(simple Logging Facade for Java) : 다양한 로깅 프레임 워크에 대한 단순한 Facade 또는 추상화 역할을 한다.
                                              사용자가 원하는 로깅 프레임 워크를 연결할 수 있다.
                                              Facade Pattern을 적용한 로깅 프레임워크이다.

      Facade Pattern : 통합된 인터페이스를 제공할 수 있는 패턴이다.
                       -> Facade : 보다 복잡한 기본 또는 구조 코드를 마스킹하는데 인터페이스로 사용되는 객체이다.
      - 특징
        1. 개발시점에 로깅 프레임워크를 선택할 수 있다.
        2. log4j나 logback 로깅 프레임워크를 지원한다.
        3. JVM에 의해 유효성 체크가 되고, 바인딩된 로깅 프레임워크가 없으면 아무런 동작도 하지 않는다.

      - 사용이유 : spring MVC에서 service(interface)와 serviceImpl로 하는 이유와 동일하다.
                  slf4j의 인터페이스 코드를 사용하고 실제 로깅을 처리하는 구현체는 로깅 프레임워크(log4j, logback)에서 구현된다.

      Logging(로깅) : 프로그램 개발 중이나 완료 후 발생할 수 있는 오류에 대해 디버깅하거나 운영중인 프로그램 상태를 모니터링 하기 
                      위해 필요한 정보(로그)를 기록하는 것을 말한다.

      Log4j : 디버깅을 위한 로그문의 출력을 다양하게 할 수 있도록 도와주는 오픈소스이다.
              자바기반 로깅 유틸리티이다.
              - 속도에 최적화되어 있다.
              - 멀티스레드 환경에서 사용해도 안전하다.
              - XML 형식으로 수정 적용 가능하다.
              - 로그가 출력될 대상과 출력 방법을 Appender 인터페이스로 할 수 있다.
              - 기본적으로 최상위 logger인 Root logger을 설정해 주어야 한다.

              1. 구조
                 - Logger(Category) : 로깅 메세지를 Appender에 전달한다.
                                      개발자가 직접 로그 출력 여부를 런타임에 조정한다.
                 - Appender : 로그의 출력 위치를 결정한다. (파일, 콘솔, DB 등)
                              -> log4j의 API문서의 Appender로 끝나는 클래스들의 이름으로 출력 위치를 알 수 있다.
                 - Layout : 어떤 형식으로 출력할 것인지 출력 layout을 결정한다.
      
              2. 레벨 : 여러 곳에서 로그 사용 시에 레벨을 설정하고, 개발완료 후 따로 지우거나 주석처리하지 않고 로그레벨을 설정하여       
                        원하는 로그만 출력 가능하다.
                 - FATAL : 아주 심각한 에러가 발생한 상태로 시스템적으로 심각한 문제가 발생하여 어플리케이션 작동이 불가능한 경우이      
                           다.
                           일반적으로 어플리케이션에서는 사용할 일이 없다.
                 - ERROR : 요청을 처리하는 중 문제가 발생한 상태를 나타낸다.
                 - WARN : 처리 가능한 문제이지만, 향후 에러의 원인이 될 수 있는 경고성 메시지를 나타낸다.
                 - INFO : 로그인, 상태변경과 같은 정보성 메시지를 나타낸다.
                 - DEBUG : 개발시 디버그 용도로 사용한 메시지를 나타낸다.
                 - TRACE : log4j1.2.12에서 추가된 레벨로, DEBUG 레벨이 너무 광범위한 것을 해결하기 위해서 조금 더 상세한 상태를       
                           나타낸다.
                           -> TRACE > DEBUG > INFO > WARN > ERROR > FATAL 순서로 자세히 표현된다.
                           -> FATAL > ERROR > WARN > DEBUG 순서로 우선순위가 높다.
                              : 현재 요청한 로깅의 우선순위가 카테고리(1.구조의 Logger)의 우선순위와 같거나 높으면 로깅 요청이 가 
                                능하다.

              3. Log4j Pattern option
                 - %p : DEBUG, INFO, WARN, ERROR, FATAL 등의 priority(우선순위) 출력
                 - %m : 로그내용 출력
                 - %d : 로깅 이벤트가 발생한 시간 출력
                        ex)포맷은 %d{HH:mm:ss} 같은 형태의 SimpleDateFormat
                 - %f : 로그 이벤트가 발생된 쓰레드의 이름 출력
                 - %F : 로깅이 발생한 프로그램 파일명 출력
                 - %l : 로깅이 발생한 caller의 정보 출력
                 - %L : 로깅이 발생한 caller의 라인수 출력
                 - %M : 로깅이 발생한 method 이름 출력
                 - % : % 표시 출력
                 - %n : 플랫폼 종속적인 개행문자 출력
                 - %c : 카테고리 출력
                        ex)카테고리가 a.b.c 처럼 되어있다면 %c{2}는 b.c 출력
                 - %C : 클래스명 출력
                        ex)클래스구조가 org.apache.xyz.SomeClass 처럼 되어있다면 %C{2}는 xyz.SomeClass 출력
                 - %r : 어플리케이션 시작 이후 부터 로깅이 발생한 시점의 시간(milliseconds) 출력
                 - %x : 로깅이 발생한 thread와 관련된 NDC(nested diagnostic context) 출력
                 - %X : 로깅이 발생한 thread와 관련된 MDC(mapped diagnostic context) 출력

              4. Log4j 주요 클래스
                 - ConsoleAppender : 콘솔에 로그 메시지 출력 / org.apache.log4j1.ConsoleAppender
                 - FileAppender : 파일에 로그 메시지 기록 / org.apache.log4j.FileAppender
                 - RollingFileAppender : 파일 크기가 일정 수준 이상이 되면 기존 파일을 백업파일로 바꾸고 처음부터 기록 /       
                                         org.apache.log4j.rolling.RollingFileAppender
                 - DailyRollingFileAppender : 일정 기간 단위로 로그 파일을 생성하고 기록 / 
                                              org.apache.log4j.DailyRollingFileAppender
                 - JDBCAppender : DBdp 로그를 출력 / org.apache.log4j.jdbc.JDBC Appender
                 - SMTPAppender : 로그 메시지를 이메일로 전송
                 - NTEventAppender : 윈도구 시스템 이벤트 로고로 메시지 전송

              5. logger 구성요소
                 -> logger : Appender의 주요 설정을 포함한 다양한 설정 항목을 가지고 있는 객체(Logger)에 이름을 부여하여 필요한 
                             상황에 맞게 적절한 Logger를 호출하여 사용할 수 있다.
                 - name : 사용하게 될 logger class 혹은 package명
                 - level : log의 레벨 중에 하나를 선택한다.
                 - appender-ref : 로그의 출력 포멧(방식)을 설정한다.
                   ex) <appender-ref ref="console" />
                       -> "console"은 Appender의 name이다.
                 - additivity : 'false'일 경우 root로그와 두 번 중복되어 찍히지 않도록 한다.
                                -> false일 때 additivity="false"를 찍은 logger의 내용을 제외한 root의 log가 출력된다.

              6. Logger요소
                 - jdbc.sqlonly : SQL문만을 로그로 남기며, PreparedStatement일 경우 관련된 argument 값으로 대체된 SQL문이 보여 
                                  진다.
                 - jdbc.sqltiming : SQL문과 해당 SQL을 실행시키는데 수행된 시간 정보(milliseconds)를 포함한다.
                 - jdbc.audit : ResultSet을 제외한 모든 JDBC 호출 정보를 로그로 남긴다. 많은 양의 로그가 생성되므로 특별히 JDBC       
                                문제를 추적해야 할 필요가 있는 경우를 제외하고는 사용을 권장하지 않는다.
                 - jdbc.resultset : ResultSet을 포함한 모든 JDBC 호출 정보를 로그로 남기므로 매우 방대한 양의 로그가 생성된다.

              7. Appender 요소
                 -> 로그의 기록을 담당하는 Appender에게 출력위치(콘솔, 파일 등)나 출력 내용(날짜/시간, 레벨, 스레드명 등)에 대한 
                    패턴을 설정 할 수 있다.
                 - ConsoleAppender : org.apache.log4j.ConsoleAppender 콘솔에 로그 메시지를 출력한다.
                 - FilterAppender : org.apache.log4j.FileAppender 로그 메시지를 지정된 파일에 기록한다.
                 - RollingFileAppender : org.apache.log4j.RollingFileAppender 파일 크기가 일정 수준 이상이 되면 기존 파일을 백      
                                         업파일로 두고 처음부터 다시 기록한다.
                 - DailyRollingFileAppender : org.apache.log4j.Daily.Rolling.File.Appender 일정 기간 단위로 로그 파일을 생성 
                                              하고 기록한다.

              ex) prototype-become-developer 게시판 예제
                  1) <!-- Application Loggers -->
                     <logger name="kr.co.prototype" additivity="false">
                        <level value="info" />
                        <appender-ref ref="console" />
                     </logger>
                     -> kr.co.prototype에 대한 서버 로그를 출력
                        <appender-ref ref="console" />가 있어야 콘솔창에 로그가 출력된다.
                  
                   2) <logger name="org.mybatis.spring.SqlSessionUtils" additivity="false">
                         <level value="info" />
                      </logger>
                      -> root에서 debug로 출력시킨 데이터 중에 불필요한 데이터가 라이브러리에 debug로 설정되어 있어 debug때 출력          
                         되지 않도록 info로 레벨을 낮추었다.

                   3) <!-- Root Logger -->
                      <root>
                         <priority value="debug" />
                         <appender-ref ref="console" />
                      </root>

              8. 서버 로그 확인법
                 1) private static final Logger logger = LoggerFactory.getLogger(BoardController.class);  // Logger, 
                    LoggerFactory는 org.slf4j
                    로 컨트롤러에 로그 생성
                 2) 로그를 출력할 컨트롤러 메서드에 logger.info("asbds"); 추가
                    -> log4j.xml에 설정이 되어있고 설정된 레벨이 일치할 경우 'asbds'가 콘솔창에 출력된다.

              9. 로그 설정법
                 1) 스프링 프로젝트를 만들면 pom.xml에 로그 라이브러리가 자동으로 내장되어 있기 때문에 따로 라이브러리를 등록하지 
                    않는다.
                 2) log4j.xml에서 기본 Appenders(name="console")을 두고 새로운 Appenders(name="console-infolog")를 추가한다.
                    ex) <appender name="console-infolog" class="org.apache.log4j.ConsoleAppender">
                           <layout class="org.apache.log4j.PatternLayout">
                              <param name="ConversionPattern" value="%d{yy-MM-dd HH:mm} / %5p / [%c] / %F / %L Line /       
                              %m%n" />
                           </layout>
                        </appender>
                 3) Application Loggers에는 로그 레벨은 debug로, console Appender를 참조한다.
                    ex) <logger name="kr.co.prototype" additivity="false">
                           <level value="debug" />
                           <appender-ref ref="console" />
                        </logger>
                 4) Query Loggers
                    ex) <logger name="first" additivity="false">
                           <level value="INFO" />
                           <appender-ref ref="console-infolog"/>
                        </logger>
                        
                        <logger name="jdbc.resultsettable" additivity="false">
                           <level value="INFO" />
                           <appender-ref ref="console" />
                        </logger>
                  5) Root Logger에는 root의 로그 레벨을 off로 설정한다.
                     ex) <root>
                           <priority value="off" />
                           <appender-ref ref="console" />
                        </root>
      
                 * 참고 : https://addio3305.tistory.com/43

              10. 파일로고 생성하기
                  <appender name="rolling" class="org.apache.log4j.RollingFileAppender">
                     <param name="file" value="C:/Users/owner/Documents/prototype-become-developer/data/logfile.log" />
                     -> value값 주소(프로젝트안의 data 폴더)로 logfile.log 파일을 생성한다.
                     <param name="Append" value="true" />
                     -> Append : 출력
                     <param name="DatePattern" value="'.'yyyy-MM-dd-hh-mm" />
                     <param name="MaxFileSize" value="10MB" />
                     -> 파일 최대 크기 10MB
                     <param name="MaxBackupIndex" value="7"/>
                     -> 7일지나면 삭제
                     <layout class="org.apache.log4j.PatternLayout">
                        <param name="ConversionPattern" value="%d{yy-MM-dd HH:mm} / %5p / [%c] / %F / %L Line / %m%n"/>
                     </layout>
                  </appender>

      Logback : log4j를 만든 개발자가 log4j를 토대로 새롭게 만든 로깅 라이브러리, 로깅 프레임워크이다.
                - 사용이유
                1.  더 빠른 성능
                    -> logback은 오랫동안 검증된 log4j 기반으로 재작성되어 성능이 10배 정도 개선되고 메모리 점유도 적다.
                2.  광범위한 배터리 테스트
                    -> log4j 시절부터 오랜 기간 동안 광범위한 테스트가 진행되었고 logback은 더 많은 테스트의 반복과정을 수행했기               
                       때문에 퀄리티가 높다.
                3.  logback-classic은 기본적으로 slf4j를 사용한다.
                    -> logback은 3가지 컴포넌트(componet : 독립적인 단위모듈)로 구성
                       - logback-core : 핵심 코어 컴포넌트
                       - logback-classic : slf4j에서 사용가능하도록 만든 플러그인 컴포넌트
                       - logback-access : HTTP 요청에 대한 강력한 디버깅 기능을 제공하는 컴포넌트
                4.  광범위한 문서화
                    -> 레퍼런스 매뉴얼과 지속적이면서 상세한 메뉴얼 제공한다.
                5.  XML 또는 Groovy의 구성 파일
                    -> xml syntax(구문)과 Groovy syntax도 지원한다.
                       -> *Groovy : 자바에 파이썬, 루비, 스몰토크 등의 특징을 더한 동적 객체 지향 프로그래밍 언어이다.
                6.  configure 파일의 자동 재로드
                    -> 실행중인 프로그램의 로그 설정을 변경하고 싶을 때, 다른 라이브러리의 경우 실행중인 프로그램의 재시작이 필요하              
                       지만 logback은 재시작없이 설정을 적용시킬 수 있다.
                       -> logback은 지정된 시간마다 설정파일을 스캔하는 별도의 스레드가 있기 때문이다.
                7.  input/output 실패에 대한 복구
                    -> 원격 서버 또는 연결에 일시적 장애가 발생하여 input/output 실패할 경우 기존 라이브러리에서는 서버 복구 시점              
                       까지의 프로그램 중단 및 재시작이 필요하지만
                       logback은 서버 중지 없이 장애 발생시점부터 자동복구를 지원한다.
                8.  오래된 로그 아카이브의 자동 제거
                    -> 아카이브(archive) : 저장해서 보관된 파일을 시간 또는 갯수의 설정에 따라 자동을 삭제 가능하다.
                9.  아카이브된 로그 파일의 자동 압축
                    -> 자동압축을 지원한다.
                10. prudent mode 기능
                    -> 하나의 서버에서 다수의 JVM이 기동 중일 때, 하나의 파일에 로그를 수집할 때 사용할 수 있다.
                11. Lillith 기능
                    -> 현재 발생하는 로그 이벤트에 대한 상태 정보를 볼 수 있는 뷰어
                12. configure 파일의 조건부 처리 기능
                13. filter 기능
                    -> 로깅을 남길지, 말지를 핸들링할 수 있다.
                14. sifting Appender기능(Appender 선별 기능)
                    -> 로그 파일을 특정 주제별로 분류할 수 있다.
                       ex) HTTP session별, SQL 명령어별 등등
                15. stack traces with packaging data 기능
                    -> Exception 발생시 참조했던 외부 라이브러리 버전 출력 가능하다.
                16. logback-access, i.e HTTP-access logging wih brains, is an integral part of logback
                    -> HTTP 디버깅을 제공한다.

      - 사용방법
        1. pom.xml에서 기본으로 설정되어있는 로그 라이브러리에 log4j-over-slf4j(log4j를 slf4j로 마이그레이션(이전, 변경)), 
           logback-classic, logback-core를 추가한다.
           ex) <dependency>
                  <groupId>org.slf4j</groupId>
                  <artifactId>log4j-over-slf4j</artifactId>
                  <version>1.7.21</version>
               </dependency>
          
               <dependency>
                  <groupId>ch.qos.logback</groupId>
                  <artifactId>logback-classic</artifactId>
                  <version>1.1.7</version>
               </dependency>
               
               <dependency>
                  <groupId>ch.qos.logback</groupId>
                  <artifactId>logback-core</artifactId>
                  <version>1.1.7</version>
               </dependency>
        2. pom.xml에서 기존의 log4j를 자동으로 slf4j가 log4j에게 로깅 처리를 호출하는 라이브러리인 slf4j-log4j12를 제거한다.
           -> (Third party)써드파티 라이브러리에도 slf4j-log4j12가 있을 수 있으니 확인해야 한다.
        3. log4j.xml 위치에 logback.xml 파일을 추가한다.
           -> log4j와 logback의 xml 형식이 다르다.
              ex) <<log4j.xml>>
                  <?xml version="1.0" encoding="UTF-8"?>
                  <!DOCTYPE log4j:configuration PUBLIC "-//APACHE//DTD LOG4J 1.2//EN" "log4j.dtd">
                  <log4j:configuration xmlns:log4j="http://jakarta.apache.org/log4j/">
                                                      ↕
                  <<logback.xml>>
                  <?xml version="1.0" encoding="UTF-8"?>
                  <configuration>
        4. logback.xml을 작성한다.

        * 참고 : https://pshcode.tistory.com/124

      트랜잭션(Transactio)
      : 데이터베이스의 상태를 바꾸는 기능을 수행하기 위한 작업의 단위이다.
        - 트랜잭션이 정상적으로 동작하려면 성공 또는 실패가 한번에 일어나야 한다. (All or Nothing)
        - Commit : 트랜잭션의 결과를 DB에 반영한다.
        - Rollback : 트랜잭션 결과를 DB에 반영하지 않는다.

        트랜잭션의 성질
        - 원자성(Atomicity) : 한 트랜잭션 내에서 실행한 작업들은 하나로 간주한다. (모두 성공 or 모두 실패)
        - 일관성(Consistency) : 일관성있는 데이터베이스 상태를 유지한다.
        - 격리성(Isolation) : 동시에 실행되는 트랜잭션들은 서로 영향을 미치지 않도록 격리해야 한다.
        - 지속성(Durability) : 트랜잭션을 성공적으로 마치면 결과는 항상 저장되어야 한다.
     
        트랜잭션의 전파옵션(propagation)
        : 설정하지 않으면 default값은 REQUIRED이다.
        * nontransactionally : 트랜잭션없이, 비트랜잭션, 원자성이 없음.
        ex) @Transactional(propagation = REQUIRED)
     
        - REQUIRED : 부모 트랜잭션 내에서 실행하며, 부모 트랜잭션이 없을 경우 새로운 트랜잭션 생성한다.
                     미리 시작된 트랜잭션이 있으면 참여하고 없으면 새로 시작한다.
     
        - REQUIRES_NEW : 부모 트랜잭션을 무시하고 무조건 새로운 트랜잭션 생성한다.
                         이미 진행 중인 트랜잭션이 있으면 트랜잭션을 잠시 보류시키고 새로운 트랜잭션을 생성한다.
     
        - SUPPORT : 부모 트랜잭션 내에서 실행하며 부모 트랜잭션이 없을 경우 nontransactionally로 실행한다.
                    이미 시작된 트랜잭션이 있으면 참여하고 그렇지 않으면 트랜잭션 없이 진행하게 만든다. 
     
        - MANDATORY : 부모 트랜잭션 내에서 실행되며 부모 트랜잭션이 없을 경우 예외가 발생한다.
                      REQUIRED와 비슷하게 이미 시작된 트랜잭션이 있으면 참여하지만 트랜잭션이 시작된 것이 없으면 새로 시작하는 대     
                      신 예외를 발생시킨다.
     
        - NOT_SUPPORT : nontransactionally로 실행하며 부모 트랜잭션 내에서 실행될 경우 일시 정지된다.
                        트랜잭션을 사용하지 않게 하고 이미 진행 중인 트랜잭션이 있으면 보류시킨다.

        - NEVER : nontransactionally로 실행되며 부모 트랜잭션이 존재한다면 예외가 발생한다.
                  트랜잭션을 사용하지 않도록 강제한다.
                  이미 진행 중인 트랜잭션도 존재하면 안되고, 있다면 예외를 발생시킨다.
     
        - NESTED : 해당 메서드가 부모 트랜잭션에서 진행될 경우 별개로 커밋되거나 롤백될 수 있다.
                   둘러싼 트랜잭션이 없을 경우 REQUIRED와 동일하게 작동한다.
                   이미 진행중인 트랜잭션이 있으면 중첩 트랜잭션을 시작한다.
                   (중첩 트랜잭션 : 트랜잭션 안에 다시 트랜잭션을 만드는 것)
                   독립적인 트랜잭션을 만드는 REQUIRES_NEW와는 다르다.

        선언적 트랜잭션 속성(@Transactional)
        - propagation : 트랜잭션 전파 규칙 설정, 기본값은 propagation.REQUIRED
        - isolation : 트랜잭션 격리 레벨 설정
        - readOnly : 읽기 전용 여부 설정(트랜잭션이 하부 데이터저장소에 대해 읽기 작업만 수행하고 수정 등의 작업은 하지 않는다.)
        - rollbackFor : 트랜잭션을 롤백할 예외 타입 설정 ex)rollbackFor={Exception.class}
        - noRollbackFor : 트랜잭션을 롤백하지 않을 예외타입 설정 ex)noRollbackFor={Exception.class}
        - timeout : 트랜잭션의 타임아웃을 초단위로 설정

      (java) optional : NullPointerException을 처리하는 null 체크
                        null 이외의 값이 포함되는 컨테이너 객체 값이 존재하는 경우, isPresent()반환하고 get()값을 반환한다.
                        ex) return Optional.ofNullable(mapper.findOne(seq)).orElseThrow(ResourceNotFoundException::new);
                            -> .ofNullable : null를 체크한다.
                               orElseThrow : 예외를 던진다.

      Model addAttribute(String name, Object value) : value객체를 name이름으로 추가하고, view 코드에서는 name으로 지정한 이름을 
                                                      통해서 value를 사용한다.
      Model addAttribute(Object value) : value의 패키지 이름을 제외한 단순 클래스 이름을 모델이름으로 사용하고, 첫 글짜는 소문자 
                                         로 처리한다.
                                         value가 배열이거나 콜렉션인 경우 첫 번째 원소의 클래스 이름뒤에 "List"를 붙여 모델 이름 
                                         으로 사용하고, 클래스 이름의 첫자는 소문자로 처리한다.
      Model addAllAttributes(Collection<?> values) : addAttribute(Object value)메서드를 이용해서 콜랙션에 포함된 객체들을 차례 
                                                     대로 추가한다.
      Model addAllAttributes(Map<String, ?>attributes) : Map에 포함된 <키,값>에 대해 키를 모델이름으로 사용해서 값을 모델로 추 
                                                         가한다.