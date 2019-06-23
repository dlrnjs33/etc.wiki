### Jquery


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