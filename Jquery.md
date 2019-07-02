### Jquery


      # jQuery
        1. DOM의 쉬운 조작에서부터, 쉽고 일관된 이벤트 처리, 각종 효과 기능 제공을 통한 쉬운 시각화 지원, 쉬운 Ajax 지원, 쉬운 내 
           장형 객체의 확장까지 자바스크립트의 전반을 지원하는 프레임 워크이다.
        2. jQuery UI라고 불리는 UI 기능을 포함해 jQuery 기반의 플러그인 라이브러리가 많다.


      # jQuery Mobile
        1. 스마트 디바이스 프레임워크는 현재 가장 많은 스마트 디바이스 지원 범위를 가지는 프레임워크이다.
        2. jQuery Mobile은 iOS 휴먼 인터페이스 가이드라인의 흐름을 적용한 스마트 디바이스용 프레임워크이다.
           -> 폭넓은 스마트 디바이스 지원과 더불어 시멘틱 웹의 HTML을 전제로 설계되어있기 때문에 높은 접근성을 제공한다.
        3. 마크 업 기반의 개발 스타일을 채택하고 있어 복잡한 자바스크립트 코드없이 HTML 태그의 속성 조작만으로도 간단한 웹 앱 제작 
           이 가능하다.
        4. HTML 5와 CSS 3 기반의 사용자 인터페이스. 페이지 이동 애니메이션, Ajax 통신 지원 등 스마트 디바이스에 최적화된 기능을 제 
           공한다.
           -> jQuery 기능을 활용하면 좀 더 고급스러운 기능을 가진 웹 앱을 구현할 수 있다.

        
      # jQuery 핵심 개념
        1. 자바스크립트에서 DOM 객체를 질의(query)해 조작한다는 의미이다.
           -> 문서 탐색 및 조작을 위한 보다 쉬운 노드 접근 기술을 제공한다.
        2. HTML DOM과 자바스크립트 사이의 상호작용을 간단하게 해주는 것이 jQuery의 가장 큰 특징이다.
        3. jQuery는 HTML DOM 객체에 접근하기 위해 셀렉터(selector) 매커니즘을 사용한다.
        4. CSS 셀렉터로 문서의 특정 노드를 찾을 수 있다.


      # jQuery()와 $()
        1. jQuery()는 HTML DOM의 특정 노드에 접근하거나, DOM 요소를 생성하거나, DOM 구조의 로딩을 완료한 후 실행할 콜백함수를 지정 
           하기 위해 사용하는 함수이다.
        2. ()안에 매개변수로 셀렉터를 기술하면 셀렉터를 해석해 HTML DOM 구조 상의 노드를 찾아 jQuery 객체로 변환해 반환한다.
        3. HTML 태그 문자열이 매개변수로 전달되면 HTML DOM 요소를 생성하고, 매개변수로 함수가 전달되면 콜백함수로 등록하여 DOM 로 
           딩 완료시 호출한다.
        4. jQuery 객체가 반환되면 해당 객체와 이벤트를 바인딩하거나, 효과를 연결하는 작업이 가능하다.
        5. jQuery의 별칭으로 $를 사용할 수 있어 S()를 더 많이 사용한다.
        6. jQuery 객체의 메소드는 jQuery 객체 자신을 반환 값으로 전달하기 때문에 메소드 체인 구성이 가능하다.


      # jQuery(document).ready(function() {...})
        1. jQuery 이벤트인 문서 로딩 이벤트에 대한 이벤트 핸들러를 구현할 때 사용한다.
        2. 매개변수로 전달된 document 객체를 jQuery 객체로 변환하고, jQuery 객체의 프로토타입 멤버인 ready() 메소드의 매개변수인 
           함수가 문서 로딩 이벤트의 이벤트 핸들러 함수로 등록된다.
        3. 주로 익명함수를 매개변수로 사용하고 $(document).ready(function() {...}) 형태로도 사용된다.
        4. HTML 문서는 가장 먼저 DOM 구조가 로딩되고, 이어서 이미지와 같은 요소 컨텐츠들이 로딩된다.
           이후 window 객체가 로딩되고, 웹 브라웅저에서 window 객체의 load 이벤트가 발생되는데, ready() 메소드에 전달되는 이벤트 
           핸들러 함수의 호출 시점은 DOM 구조가 로딩이 완료되었을 때이다.
           -> 화면의 초기 상태를 제어하는 코드나 요소의 이벤트 핸들러를 등록하는 코드가 주로 기술된다.
        5. jQuery(document).ready(function() {...})와 jQuery(function() {...})는 기본적으로 문서 로딩 이벤트 핸들러를 여러 개 
           등록할 수 있도록 지원한다.
           -> 이 함수들은 HTML의 load 이벤트와는 다른 시점의 이벤트를 지원하기 때문에, DOM 구조 로딩 후 리소스들의 로딩이 완료되기 
              전과 후를 분리해 처리할 수 있다.


--------------------------------------------------------------------------------------------------------------------------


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


      # <script type="text/javascript"> 쓰는 이유
        : https://hashcode.co.kr/questions/1207/%EC%9E%90%EB%B0%94%EC%8A%A4%ED%81%AC%EB%A6%BD%ED%8A%B8%EC%97%90- 
          typetextjavascript%EB%8A%94-%EC%99%9C-%EC%9E%91%EC%84%B1%ED%95%98%EB%8A%94%EA%B1%B4%EA%B0%80%EC%9A%94


      #  $ (document) .ready () : 문서가 "준비"될 때까지 페이지를 안전하게 조작 할 수 없다.
                          JavaScript 코드를 실행할 준비가 된 후에 만 실행된다.
                          전체 페이지 (이미지 또는 iframe)가 준비되면 내부에 포함 된 코드 가 실행된다.
                          약어 : $(function() {});


       # spinner : 이벤트 진행시 동그라미 돌아가는 모양