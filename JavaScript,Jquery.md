### JavaScript,Jquery


      # BOM(Browser Object Model) : 1. 웹 서비스 개발은 브라우저와 밀접한 관련이 있고 모든 서비스는 웹 브라우저를 바탕으로 실행이 
                                       된다.
                                    2. 브라우저와 관련된 객체들의 집합을 브라우저 객체 모델(BOM)이라고 부른다.
                                    3. 브라우저 객체 모델(BOM)을 이용해서 Browser와 관련된 기능들을 구성합니다.
                                    4. DOM은 이 BOM 중의 하나이다.
      
  
      # DOM(Document Object Model) : 1. 문서 객체 모델로, 문서 객체란 <html>이나 <body> 같은 html문서의 태그들을 JavaScript가 
                                        이용할 수 있는 객체(object)로 만들면 그것을 문서 객체라고 한다.
                                     2. 넓은 의미로 웹 브라우저가 HTML 페이지를 인식하는 방식을 의미하고 좁은 의미로 본다면         
                                        document 객체와 관련된 객체의 집합을 의미한다.


      # $(...) : 1. jQuery를 인스턴스화한 것이다. - "..."는 매개 변수
                 2. jQuery 생성자 함수이다.


      # this : 1. 호출의 DOM 요소에 대한 참조다.
               2. $(this)[0] === this
               3. this == element
               4. $(this)는 jQuery 함수가 필요 하지만 jQuery를 사용하지 않는 요소의 기본 자바 스크립트 메소드에 액세스하려면 사용 
                  할 수 있다.
               5. 일반적인 자바 스크립트 기능을 가지고 있다.


      # $(this) : 1. jQuery 객체로 바꾸고 jQuery의 메소드를 노출한다.
                  2. $(this)를 사용하면 성능을 향상시킬 수 있는데 검색에 사용하는 클래스 나 클래스가 전체 웹 페이지 콘텐츠에서 여 
                     러번 검색할 필요가 없기 때문이다.
                  ex) $('.click1').click(function(){
                      $('.click1').text('저만 클릭 하셨군요 ^-^');
                      });
                       
                      $('.click2').click(function(){
                      $('.click2').text('저만 클릭 하셨군요 ^-^');
                      });
                       
                      $('.click3').click(function(){
                      $('.click3').text('저만 클릭 하셨군요 ^-^');
                      });
                      .
                      .
                      .
                      .
                      -> $('.view').click(function(){
                           $(this).text('저만 클릭 하셨군요 ^ㅡ^');
                         });
                         와 같다.
        
                  $(".myCheckboxes").change(function(){ 
                     if(this.checked) 
                        alert("checked"); 
                  });
        
        
                  $(".myCheckboxes").change(function(){ 
                     if($(this).is(":checked")) 
                        alert("checked"); 
                  });
                  -> jQuery에는 $(this)일반적으로 사용하는 것이 좋지만 차이를 알기 만하면 그냥 사용하는 것이 더 편리하고 신속하다.
        
                  var name = $(this).attr('name');
                  $(this).css('background-color','white')
        
                  this = document.getElementsByName("new_photo")[0]
                  formData = new FormData(this)
        
                  $(this).find('input[type=text]')[0].blur()
        
                  this = $(this).find('input[type=text]')[0]
                  this.blur()
        
                  this = document.getElementById("index-number");
                  this.value
        
                 or 
        
                  this = $('#index-number');
                  $(this).val(); // Equivalent to $('#index-number').val()
                  $(this).css('color','#000000')
                  -> this 참조는 자바 스크립트 객체이고, $(this)는 jQuery로 캡슐화하는데 사용된다.


      # serialize() : URL-encoded 표기법으로 form 의 객체들을 텍스트화 하고 그 결과를 return 한다.
                      결과값 - inputName=inputValue&inputName2=inputValue2
                               html에 name 속성이 있어야 한다.


      # serializeArray() : Json 문자열 형태의 배열을 return 합니다.
                           결과값 : [{name:"name",valeu:"valeu"},{name:"name2",value:"value2"}]
                                    html에 name 속성이 있어야 한다.


      # JSON 데이터로 변환
        var formData = $("#board-modify").serializeArray();
        var data = {};
   
        $.map(formData, function(n, i){
           data[n['name']] = n['value'];
        });
        -> 변환하지 않으면 JSON.stringify 해도 [{"name":"subject","value":"파일파일"},{"name":"uid","value":"dlrnjs1"},     
           {"name":"contents","value":"파일ㅈㄷㄱretert"}] 로 표시
           변환 시 {subject: "파일파일", uid: "dlrnjs1", contents: "파일ㅈㄷㄱret"}로 표시
           변환 후 JSON.stringify() 적용하기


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


      # 배열에 name,value 값 넣기
        var formData = $("#board-modify").serializeArray(); 배열에서
        formData.push : 뒤에서 데이터 넣기
                        ex) formData.push({"name":"board_seq","value":"403"});
        formData.unshift : 앞에서 데이터 넣기
                           ex) formData.unshift({"name":"board_seq","value":"403"});


      # html의 data를 javascript에서 사용하는 법
        1. html 일반 일 떄
           : html - 사용하고 싶은(조건X) 태그(<>)안에 -> data-변수명
                    ex) data-board-seq
             Javascript - 태그명.dataset.변수명
                          ex) article.dataset.boardSeq
                              $("span").data("name");
                              $("span").data("name", "Nextree");
                              var seq = form.data("boardSeq");
                              -> board-seq이지만 boardSeq로도 가능하다.
        2. Thymeleaf 일때
           : html - 사용하고 싶은(조건X) 태그(<>)안에 -> th:attr="data-변수명=${값}">  / attr:속성 넣기
                    ex) <form id="form" th:attr = "data-board-seq = ${boardVO.board_seq}">
             javascript - 태그명.data("변수이름");
                          ex) var seq = form.data("boardSeq");


      # 변수 타입 조회
        : typeof(value);
          ex) var type = typeof(seq);
              console.log(type);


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


      # <script type="text/javascript"> 쓰는 이유
        : https://hashcode.co.kr/questions/1207/%EC%9E%90%EB%B0%94%EC%8A%A4%ED%81%AC%EB%A6%BD%ED%8A%B8%EC%97%90- 
          typetextjavascript%EB%8A%94-%EC%99%9C-%EC%9E%91%EC%84%B1%ED%95%98%EB%8A%94%EA%B1%B4%EA%B0%80%EC%9A%94


      #  $ (document) .ready () : 문서가 "준비"될 때까지 페이지를 안전하게 조작 할 수 없다.
                          JavaScript 코드를 실행할 준비가 된 후에 만 실행된다.
                          전체 페이지 (이미지 또는 iframe)가 준비되면 내부에 포함 된 코드 가 실행된다.
                          약어 : $(function() {});


       # spinner : 이벤트 진행시 동그라미 돌아가는 모양