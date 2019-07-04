### jQuery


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


      # 셀렉터
        1. jQuery의 셀렉터(selector)는 문서 내의 노드를 쉽게 식별하고 참조하기 위해 사용하는 기술로 CSS 셀렉터와 동일하다.
        2. jQuery가 자체적으로 제공하는 필터도 있다.


      # HTML 요소 접근과 jQuery 객체화
        - jQuery에서는 $() 함수의 매개변수 값으로 셀렉터를 전달하면 셀렉터를 해석해 DOM에서 노드를 찾아 jQuery 객체로 변환해서 반 
          환한다.
          -> 이 때 사용하는 셀렉터의 종류는 기본 셀렉터, 계층 셀렉터, 속성 셀렉터, 필터 셀렉터가 있다.
        
        1. 기본 셀렉터
           1) * : 모든 요소를 선택
           2) #id : id 값을 가진 요소를 선택
           3) .class : class 속성 값을 가진 요소를 선택
           4) element : 요소를 선택
           5) selector1, selector2, selector3 : 복수의 셀렉터 중 일치하는 것을 선택
           ex) $('*')
               $('h3')
               $('.content')
               $('#message')
               $('div, .header, #menu')

        2. 계층 셀렉터
           1) ancestor descendant : ancestor 요소의 모든 자손 요소 descendant를 선택한다.
           2) parent > child : parent 요소 자식 요소를 선택한다.
           3) prev + next : prev 요소 다음의 형제 요소 next를 선택한다.
           4) prev ~ siblings : prev 요소 다음의 형제 요소들 siblings를 선택한다.
           ex) $('div#lectures li') : id가 lectures의 div의 자손 li 태그들을 찾는다. (스페이스바 : 자손)
               $('div > p') : div 밑의 자식 p를 찾는다. ( > : 자식)
               -> 자식은 부모 관계처럼 바로 밑의 직접적인 자식만 의미하고, 자손은 자식의 자식들도 포함시킨다.
               $('#first + li') : id가 first인 여러 li 태그 중 다음 형제를 찾는다.
               -> 다음 형제인 id가 second인 li태그를 찾는다.
               $('#second ~ li') : id가 second인 다음 형제들을 찾는다.

        3. 속성 셀렉터
           1) [attr] : attr 속성을 가지는 요소를 선택
           2) [attr = value] : attr 속성 값이 value인 요소를 선택
           3) [attr != value] : attr 속성 값이 value가 아닌 요소를 선택
           4) [attr ^= value] : attr 속성 값이 value로 시작하는 요소를 선택
           5) [attr $= value] : attr 속성 값이 value로 끝나는 요소를 선택
           6) [attr *= value] : attr 속성 값에 value를 포함하는 요소를 선택
           7) [selector1][selector2][selector3] : 셀렉터에 일치하는 속성을 가지고 있는 요소를 선택
           ex) $('div#lectures li[href='#lec03']') : id가 lectures인 div태그의 자손들 li 가운데 href 속성이 #lec03인 요소를 찾 
                                                     는다.
               $('div#reference li[href^='http://']') : id가 reference인 div태그의 자손들 li 가운데 href 속성이 http://로 시 
                                                        작하는 요소를 찾는다.
               $('[src][alt]') : src와 alt 속성이 들어가 있는 요소를 찾는다.

        4. 필터 셀렉터
           1) :animated : show, hide, slideUp, slideDown 등의 명령으로 현재 애니메이션 중인 요소를 선택
           2) :first : 첫 번째 요소를 선택
           3) :last : 마지막 요소를 선택
           4) :not(selector) : selector에 의해 선택된 요소들 이외의 것을 선택
           5) :even : 짝수번째의 요소를 선택
           6) :odd : 홀수번째 요소를 선택
           7) :eq(index) : index와 같은 index의 요소를 선택
           8) :gt(index) : index보다 큰 index의 요소를 선택
           9) :lt(index) : index보다 작은 index의 요소를 선택
           10) :header : h1, h2, ... 요소를 선택
           11) :contains(text) : text 문자열을 내용으로 가지고 있는 요소를 선택
           12) :empty : 요소에 텍스트가 없을 경우 요소를 선택
           13) :parent : :empty와 반대로 요소에 텍스트가 있을 경우 선택
           14) :has(selector) : selector에 일치하는 자손 요소를 가지고 있는 요소를 선택
           15) :hidden : 보이지 않는 요소를 선택
           16) :visible : 보이는 요소를 선택
           17) :nth-child(index) : index번째 자식 요소를 선택
               -> index는 1부터 시작함에 주의한다.
           18) :nth-child(even | odd) : 짝수 or 홀수번째 자식요소를 선택
           19) :nth-child(Nn) : N의 배수번째 자식 요소를 선택
               ex) :nth-child(2n), :nth-child(2n+1)
           20) :first-child : 첫 번째 자식 요소를 선택
           21) :last-child : 마지막 자식 요소를 선택
           22) :only-child : 자식 노드가 하나인 요소를 선택
           23) :hidden : 숨겨진 입력 요소를 선택
           24) :enabled : 사용 가능 상태에 있는 요소를 선택
           25) :disabled : 사용 불가능 상태에 있는 요소를 선택
           26) :checked : 체크 상태에 있는 요소를 선택
           27) :selected : 선택 상태에 있는 요소를 선택


      # 이벤트 종류
        - 문서 로딩
          1. ready : 해당 DOM 로딩이 완료되었을 때

        - 마우스
          2. click : 마우스로 클릭할 떄(자바스크립트 이벤트)
          3. dbclick : 마우스로 더블클릭할 때(자바스크립트 이벤트)
          4. focusin : 요소가 포커스를 얻을 때
          5. focusout : 요소가 포커스를 잃을 때(자바스크립트 이벤트)
          6. hover : mouseenter와 mouseleave를 하나로 묶음
          7. mouseenter : 요소 안으로 마우스가 들어왔을 때(자식 노드에서는 이벤트 감지 안함)
          8. mouseleave : 요소로부터 마우스가 벗어날 때(자식 노드에서는 이벤트 감지 안함)
          9. mousedown : 마우스 버튼을 눌렀을 때(자바스크립트 이벤트)
          10. mouseup : 마우스 버튼을 놓았을 때(자바스크립트 이벤트)
          11. mousemove : 마우스의 포인터를 이동하였을 때(자바스크립트 이벤트)
          12. mouseout : 요소로부터 마우스가 벗어날 때(자바스크립트 이벤트)
          13. mouseover : 요소 안으로 마우스 포인터가 들어왔을 때(자바스크립트 이벤트)

        - 키보드
          14. keypress : 키를 눌렀을 때(자바스크립트 이벤트)
          15. keydown : 키를 누르고 있을 때(자바스크립트 이벤트)
          16. keyup : 키를 떼었을 때(자바스크립트 이벤트)
          17. focusin : 요소가 포커스를 얻을 때
          18. focusout : 요소가 포커스를 잃을 때(자바스크립트 이벤트)

        - 폼
          19. focus : 요소가 포커스를 얻을 때(자바스크립트 이벤트)
          20. blur : 요소가 포커스를 잃을 때(자바스크립트 이벤트)
          21. change : 요소의 값이 변경되었을 때(자바스크립트 이벤트)
          22. select : 사용자가 텍스트를 선택했을 때(자바스크립트 이벤트)
          23. submit : 폼의 내용을 전송할 때(자바스크립트 이벤트)

        - 웹 브라우저
          24. resize : 요소의 사이즈가 변경되었을 때(자바스크립트 이벤트)
          25. scroll : 스크롤할 때 (자바스크립트 이벤트)


      # 이벤트 등록 및 제거
        1. jQuery는 이벤트 처리에 있어 크로스 브라우징 제공한다.
           -> 어떤 브라우저에 대한 지원을 해야할지 개발자가 고려하지 않아도 된다는 장점이 있다.
        2. 이벤트를 요소에 등록하기 위해선 먼저 셀렉터를 이용해 이벤트를 처리하고자 하는 요소를 찾아 jQuery 객체를 생성한 후, on(), 
           one(), off() 메소드 등을 이용하여 특정 이벤트에 대한 이벤트 핸들러를 등록하거나 제거한다.


      # 이벤트 등록 - on() 메소드
        1. on() 메소드는 현재 선택된 요소에 대해 하나 이상의 이벤트와 이벤트 핸들러 함수를 연결하는 메소드이다.
        2. .on(events [, selector][, data], handler(event))
           .on(events-map [, selector][, data])
           -> 1) events : 스페이스로 구분된 하나 이상의 이벤트 문자열이다.
              2) selector : 셀렉터 문자열은 이벤트가 트리거되는 현재 선택된 요소의 자손 요소를 필터링한다.
                            -> 만일 null 값을 갖거나 생략되면 현재 선택된 요소에 이벤트가 도달했을 때 트리거된다.
              3) data : 이벤트가 트리거되면 handler 함수에서 event.data 프로퍼티로 참조할 수 있다.
              4) handler(event) : 이벤트가 트리거되면 실행되는 이벤트 핸들러 함수이다.
              5) events-map : 스페이스로 구분된 하나 이상의 이벤트 문자열과 이벤트 핸들러 함수를 키 : 값으로 구성한 맵이다.
        
        ex) $('p').on('click', function() {
                alert($(this).text());
            });

            $('body').on('click', 'p', function(){
                alert($(this).text());
            });

            function myHandler(event) {
                alert(event.data.foo);
            };
            $('p').on('click', {foo : 'bar'}, myHandler);

            $('form').on('submit', false);
            -> false로 인해 submit이 무효처리된다.

            $('form').on('submit', function(event){
                event.preventDefault();
            });

            $('form').on('submit', function(event){
                event.stopPropagation();
            });


      # 이벤트 등록 - one() 메소드
        1. 현재 선택된 요소에 대해 하나 이상의 이벤트와 이벤트 핸들러 함수를 연결하는 메소드이지만, on() 메소드와 달리 한 번만 실행 
           된다.
        2. .one(events [, selector][, data], handler(event))
           .one(events-map [, selector][, data])
           -> 1) events : 스페이스로 구분된 하나 이상의 이벤트 문자열이다.
              2) selector : 셀렉터 문자열은 이벤트가 트리거되는 현재 선택된 요소의 자손 요소를 필터링한다.
                            -> 만일 null 값을 갖거나 생략되면 현재 선택된 요소에 이벤트가 도달했을 때 트리거된다.
              3) data : 이벤트가 트리거되면 handler 함수에서 event.data 프로퍼티로 참조할 수 있다.
              4) handler(event) : 이벤트가 트리거되면 실행되는 이벤트 핸들러 함수이다.
              5) events-map : 스페이스로 구분된 하나 이상의 이벤트 문자열과 이벤트 핸들러 함수를 키 : 값으로 구성한 맵이다.

        
      # 이벤트 제거 - off() 메소드
        1. off() 메소드는 현재 선택된 요소에 대해 하나 이상의 이벤트와 이벤트 핸들러 함수의 연결을 제거하는 메소드이다.
        2. .one(events [, selector][, handler(event)])
           .one(events-map [, selector])
           -> 1) events : 스페이스로 구분된 하나 이상의 이벤트 문자열이다.
              2) selector : 셀렉터 문자열은 현재 선택된 요소의 자손 요소를 필터링한다.
              3) handler(event) : 이벤트와 연결을 제거하고자 하는 하나 이상의 이벤트에 연결되어 있는 이벤트 핸들러 함수이다.
              4) events-map : 이벤트와 연결을 제거하고자 하는 스페이스로 구분된 하나 이상의 이벤트 문자열과 이벤트 핸들러 함수를 
                              키 : 값으로 구성한 맵이다.


      # 이벤트 취소와 이벤트 전파 차단
        1. jQuery에서 이벤트 처리를 위해 이벤트 핸들러로 등록된 콜백할수가 호출될 때 인자로 jQuery 이벤트 객체가 전달된다.
           -> 이 이벤트 객체를 이용하면 쉽게 이벤트의 흐름을 제어할 수 있다.
        2. 요소의 기본 액션을 취소하기 위해선 이벤트 등록 함수(on(), one())의 콜백함수에 전달되는 jQuery 이벤트 객체의 
           preventDefault() 메소드를 호출한다.
        3. 특정 요소에서 발생한 이벤트의 버블링을 차단하기 위해선 이벤트 등록 함수(on(), one())의 콜백함수에 전달되는 jQuery 이벤 
           트 객체의 stopPropagation() 메소드를 호출한다.

        ex) $('form').on('submit', function(event){
                ...
                event.preventDefault();
            });

            $('body').on('click', 'a', function(event){
                ...
                event.preventDefault();
            });

            $('p').click(function(event){
                event.stopPropagation();
                ...
            });


      # 기본 효과
        1. HTML 요소를 보이거나 감추는 기능이다.
        2. hide() 메소드는 요소에 대해 display:none을 적용하고, show()는 display:block 또는 display:inline을 적용한다.
           -> hide(), show(), toggle() 메소드를 사용하면 요소의 display 속성값을 jQuery 데이터 캐시에 저장해 두기 때문에 복원 시 
              display 설정을 이전 값으로 돌려준다.
        3. hide() 메소드는 요소가 사라지는 애니메이션 효과를 주기 위해 사용한다.

           ex) - hide() 메소드 : 요소가 사라지는 애니메이션 효과를 주기 위해 사용한다.
                 .hide()
                 .hide(duration [, callback])
                 .hide(duration [, easing][, callback])
                 -> 1) duration : 애니메이션이 실행되는 시간 (1/1000초 단위)을 설정하는 문자열 또는 숫자 값이다.
                                  -> 'slow'(200), 'normal'(400), 'fast'(600) 문자열을 사용할 수 있다.
                    2) callback : 애니메이션이 끝났을 때 호출되는 함수이다.
                    3) easing : 트랜지션에 사용하는 easing 함수이름의 문자열이다.
                                -> easing 함수는 플러그인이기 때문에 관련 라이브러리 파일이 필요하다.

               - show() 메소드 : 요소가 나타나는 애니메이션 효과를 주기 위해 사용한다.
                 .show()
                 .show(duration [, callback])
                 .show(duration [, easing][, callback])
                 -> 1) duration : 애니메이션이 실행되는 시간 (1/1000초 단위)을 설정하는 문자열 또는 숫자 값이다.
                                  -> 'slow'(200), 'normal'(400), 'fast'(600) 문자열을 사용할 수 있다.
                    2) callback : 애니메이션이 끝났을 때 호출되는 함수이다.
                    3) easing : 트랜지션에 사용하는 easing 함수이름의 문자열이다.
                                -> easing 함수는 플러그인이기 때문에 관련 라이브러리 파일이 필요하다.

               - toggle() 메소드 : show()와 hide()를 번갈아 실행시켜 애니메잉션 효과를 주기 위해 사용한다.
                 .toggle(duration [, callback])
                 .toggle(duration [, easing][, callback])
                 .toggle(showOrHide)
                 -> 1) duration : 애니메이션이 실행되는 시간 (1/1000초 단위)을 설정하는 문자열 또는 숫자 값이다.
                                  -> 'slow'(200), 'normal'(400), 'fast'(600) 문자열을 사용할 수 있다.
                    2) callback : 애니메이션이 끝났을 때 호출되는 함수이다.
                    3) easing : 트랜지션에 사용하는 easing 함수이름의 문자열이다.
                                -> easing 함수는 플러그인이기 때문에 관련 라이브러리 파일이 필요하다.
                    4) showOrHide : 요소를 나타낼 것인지(true), 숨길 것인지(false) 알려주는 불리언 값이다.

        
      # 페이딩
        - HTML 요소의 불투명도(opacity)를 조절하는 기능으로 fadeIn(), fadeOut(), fadeToggle(), fadeTo() 메소드를 사용해 요소를 
          점점 밝게 또는 점점 프리게 보이도록 조절한다.
        
        ex) 1) fadeIn() 메소드 : 요소가 display:none일 경우 display:block 또는 display:inline으로 복원하고, opacity를 0에서 1 
               로 변경하여 서서히 나타나는 애니메이션 효과를 주기 위해 사용한다.
               .fadeIn(duration [, callback])
               .fadeIn([duration] [, easing] [, callback])
               -> 1) duration : 애니메이션이 실행되는 시간 (1/1000초 단위)을 설정하는 문자열 또는 숫자 값이다.
                                -> 'slow'(200), 'normal'(400), 'fast'(600) 문자열을 사용할 수 있다.
                  2) callback : 애니메이션이 끝났을 때 호출되는 함수이다.
                  3) easing : 트랜지션에 사용하는 easing 함수이름의 문자열이다.
                              -> easing 함수는 플러그인이기 때문에 관련 라이브러리 파일이 필요하다.

            2) fadeOut() 메소드 : opacity를 1에서 0으로 변경하고, 모두 사라지면 display:none으로 변경해 서서히 사라지는 애니메이 
               션 효과를 주기 위해 사용한다.
               .fadeOut(duration [, callback])
               .fadeOut([duration] [, easing] [, callback])
               -> 1) duration : 애니메이션이 실행되는 시간 (1/1000초 단위)을 설정하는 문자열 또는 숫자 값이다.
                                -> 'slow'(200), 'normal'(400), 'fast'(600) 문자열을 사용할 수 있다.
                  2) callback : 애니메이션이 끝났을 때 호출되는 함수이다.
                  3) easing : 트랜지션에 사용하는 easing 함수이름의 문자열이다.
                              -> easing 함수는 플러그인이기 때문에 관련 라이브러리 파일이 필요하다.

            3) fadeToggle() 메소드 : fadeIn()과 fadeOut()를 번갈아 실행시켜 애니메이션 효과를 주기 위해 사용한다.
               .fadeToggle([duration] [, easing] [, callback])
               -> 1) duration : 애니메이션이 실행되는 시간 (1/1000초 단위)을 설정하는 문자열 또는 숫자 값이다.
                                -> 'slow'(200), 'normal'(400), 'fast'(600) 문자열을 사용할 수 있다.
                  2) callback : 애니메이션이 끝났을 때 호출되는 함수이다.
                  3) easing : 트랜지션에 사용하는 easing 함수이름의 문자열이다.
                              -> easing 함수는 플러그인이기 때문에 관련 라이브러리 파일이 필요하다.

            4) fadeTo() 메소드 : 0 ~ 1 사이의 값을 가진 불투명도(opacity)를 지정하여 서서히 사라지거나 나타나는 애니메잉션 효과를 
               주기 위해 사용한다.
               .fadeTo(duration, opacity [, callback])
               .fadeTo(duration, opacity [, easing] [, callback])
               -> 1) duration : 애니메이션이 실행되는 시간 (1/1000초 단위)을 설정하는 문자열 또는 숫자 값이다.
                                -> 'slow'(200), 'normal'(400), 'fast'(600) 문자열을 사용할 수 있다.
                  2) opacity : 0 ~ 1 사이의 불투명도를 나타내는 숫자 값이다.
                  3) callback : 애니메이션이 끝났을 때 호출되는 함수이다.
                  4) easing : 트랜지션에 사용하는 easing 함수이름의 문자열이다.
                              -> easing 함수는 플러그인이기 때문에 관련 라이브러리 파일이 필요하다.


      # 슬라이딩
        1. HTML 요소의 높이를 조절하여 접었다 폈다(collapsible) 할 수 있는 기능이다.
        2. slideDown(), slideUp(), slideToggle() 메소드를 이용해 아코디언(accordian) 혹은 네비게이션 등에 많이 사용한다.
        3. 이미지를 사용할 경우엔 반드시 블록 요소에 감싸서 블록 요소에 슬라이딩 효과를 주어야 애니메이션 진행 과정에서 픽셀 깨짐 현 
           상들이 발생하지 않는다.

        ex) 1) slideDown() 메소드 : 요소의 높이를 0에서 원래 값으로 변경하면서 펼치는 애니메이션 효과를 주기 위해 사용한다.
               .slideDown([duration] [, callback])
               .slideDown([duration] [, easing] [, callback])
               -> 1) duration : 애니메이션이 실행되는 시간 (1/1000초 단위)을 설정하는 문자열 또는 숫자 값이다.
                                -> 'slow'(200), 'normal'(400), 'fast'(600) 문자열을 사용할 수 있다.
                  2) callback : 애니메이션이 끝났을 때 호출되는 함수이다.
                  3) easing : 트랜지션에 사용하는 easing 함수이름의 문자열이다.
                              -> easing 함수는 플러그인이기 때문에 관련 라이브러리 파일이 필요하다.

            2) slideUp 메소드 : 요소의 높이를 현재 높이에서 0으로 변경하면서 접히는 애니메이션 효과를 주기 위해 사용한다.
                                -> slideUp() 메소드가 수행을 완료하면 요소는 display:none 상태가 된다.
               .slideUp([duration] [, callback])
               .slideUp([duration] [, easing] [, callback])
               -> 1) duration : 애니메이션이 실행되는 시간 (1/1000초 단위)을 설정하는 문자열 또는 숫자 값이다.
                                -> 'slow'(200), 'normal'(400), 'fast'(600) 문자열을 사용할 수 있다.
                  2) callback : 애니메이션이 끝났을 때 호출되는 함수이다.
                  3) easing : 트랜지션에 사용하는 easing 함수이름의 문자열이다.
                              -> easing 함수는 플러그인이기 때문에 관련 라이브러리 파일이 필요하다.
                
            3) slideToggle() 메소드 : slideUp()과 slideDown()을 번갈아 실행시켜 애니메이션 효과를 주기 위해 사용한다.
               .slideToggle([duration] [, callback])
               .slideToggle([duration] [, easing] [, callback])
               -> 1) duration : 애니메이션이 실행되는 시간 (1/1000초 단위)을 설정하는 문자열 또는 숫자 값이다.
                                -> 'slow'(200), 'normal'(400), 'fast'(600) 문자열을 사용할 수 있다.
                  2) callback : 애니메이션이 끝났을 때 호출되는 함수이다.
                  3) easing : 트랜지션에 사용하는 easing 함수이름의 문자열이다.
                              -> easing 함수는 플러그인이기 때문에 관련 라이브러리 파일이 필요하다.


--------------------------------------------------------------------------------------------------------------------------


### jQuery Mobile


      # 단일 페이지와 다중 페이지에서 페이지 전환
        1. jQuery Mobile은 웹을 근간을 ㅗ하는 기술이기 때문에 화면 간의 전환에 HTML의 링크 <a> 태그를 이용한다.
        2. jQuery Mobile은 단일 HTML 페이지 내에서 data-role = "page" 속성을 가진 여러 태그들을 페이지 컨테이너로 사용한다.
           -> 가장 먼저 기술한 페이지 컨테이너를 보여준다.
        3. 나머지 페이지 컨테이너는 표시되지 않으며, 특정 페이지 컨테이너로의 전환은 <a> 태그의 href 속성의 id 셀렉터를 통해 이루어 
           진다.


      # 페이지 전환 애니메이션
        1. fade : 페이드인/페이드아웃 효과를 적용한다.
        2. pop : 화면 가운데서 페이지가 확대되며 나타난다.
        3. flip : 화면 가운데 Y축을 기준으로 360도 회전하면서 나타난다.
        4. turn : 화면 좌측의 Y축을 기준으로 360도 회전하면서 나타난다.
        5. flow : 이전 화면서은 밑으로 빠져 흘러가 사라지고, 새로운 화면서 흘러가다 밑에서 올라온다.
        6. slidefade : 좌우 슬라이딩과 페이드 효과가 함께 적용된다.
        7. slide : 좌우 슬라이딩 효과가 적용된다.
        8. slideup : 페이지가 위로 슬라이딩된다.
        9. slidedown : 페이지가 아래로 슬라이딩된다.

        -> 1) 페이지 전환 애니메이션을 설정하려면 <a> 태그에 data-transition 속성 값으로 효과 이름을 기술한다.
           2) 아무런 설정을 하지 않았다면 fade가 적용된다.
           3) <a> 요소에 대해 data-direction 속성 값을 "reverse"로 설정하면 적용된 애니메이션 방향과 반대 방향의 효과를 준다.
           4) 왼쪽으로 슬라이딩하는 slide의 경우 data-direction 속성에 "reverse"를 설정하면 페이지가 오른쪽으로 슬라이딩한다.


      # 페이지 돌아가기
        1. 첫 번째 방식 : 페이지 컨테이너에 data-add-back-btn="true" 속성을 기술하면 자동으로 헤더 좌측에 back 버튼이 생성된다.
           -> data-back-btn-text와 data-back-btn-theme 속성을 설정해 텍스트와 적용 테마를 변경할 수 있다.
        2. 두 번째 방식 : <a>태그의 data-rel 속성에 "back" 값을 지정한다.
           -> href 속성을 직접 지정하는 것보다 data-rel="back" 속성을 기술해 사용할 것을 권장한다.


      # 기본 버튼과 옵션
        1. jQuery Mobile에서 버튼은 <a> 태그나 <button>, <input> 태그를 사용해 만든다.
        2. <a> 태그를 버튼으로 만들기 위해서는 data-role="button" 속성을 추가하면 된다.

        3. 옵션
           1) data-mini : 기본값은 false이고, true일 경우 버튼의 세로 높이와 글자의 크기를 작게 한다.
           2) data-inline : 기본값은 false이고, true일 경우 버튼의 폭을 텍스트에 맞춰 줄인다.
           3) data-corner : 기본값은 true이고, false일 경우 버튼의 모서리를 직각으로 만든다.
           4) data-shadow : 기본값은 true이고, false일 경우 버튼의 그림자 스타일을 적용하지 않는다.


      # 아이콘 적용하기
        1. jQuery Mobile에서는 버튼에 아이콘을 추가하기 위해서 data-icon 속성에 값을 추가하면 된다.
        2. 아이콘은 기본적으로 왼쪽에 위치하며, 위치를 변경하기 위해서는 data-iconpos 속성 값으로 left, right, top, bottom 값을 
           사용하여 변경한다.
           -> data-iconpos 속성에 "notext" 값을 설정하면 아이콘만 있고 텍스트가 없는 버튼이 표시된다.


      # 그룹버튼 만들기
        1. 여러 버튼을 <div> 태그로 묶고 data-role="controlgroup" 속성을 기술하면 세로로 그룹화된 버튼이 생성된다.
        2. <div> 태그에 data-type="horizontal" 속성을 추가하고 각 버튼에 data-line="true"를 지정하면 가로 방향의 그룹버튼을 만들 
           수 있다.


      # 헤더 바와 풋터 바
        1. data-role="header" 속성을 가진 태그를 헤더 바(header bar)라고 한다.
        2. 헤더 바 안에는 <a>태그를 최대 두 개까지 가질 수 있는데 먼저 기술된 <a> 태그는 좌측 버튼으로, 나중에 기술된 <a> 태그는 
           우측 버튼으로 생성된다.
        3. 헤더 바 안에 <a> 태그 한 개가 있을 경우 <a> 태그에 class="ui-btn-right" 속성을 적용해 우측 버튼으로 만들 수도 있다.
        
        4. data-role="footer" 속성을 가진 태그를 풋터 바(footer bar)라고 한다.
        5. 풋터 바는 풋터 바 내에 <a> 태그를 여럿 추가할 수 있지만 폭을 벗어나면 행을 바꿔 추가하게 된다.
        6. 풋터 바는 추가된 내용들을 왼쪽 정렬하기 때문에 가운데 정렬을 고려할 필요가 있다.
        
        7. 헤더 바와 풋터 바는 컨텐트(content) 영역의 내용이 많아 스크롤이 되면 위 아래로 사라지는데 이를 방지하기 위해선 data- 
           position="fixed" 속성을 기술하면 해결된다.
        8. 컨텐트(content) 영역을 탭하는 순간 헤더 바와 풋터 바를 슬라이딩 애니메이션을 통해 위 아래로 사라지게 하려면 data- 
           fullscreen="true" 속성을 주면 된다.


      # 네비게이션 바
        1. 네비게이션 바는 data-role="navbar" 속성을 태그에 추가해 사용한다.
        2. 네비게이션 바는 헤더 바나 풋터 바에 포함될 수 있는 탭 형태의 버튼 그룹이다.
        3. 초기 활성화 버튼을 표시하고자 하면 <a> 태그에 class="ui-btn-active" 속성을 지정하면 된다.
        4. 기본적으로 아이콘의 위치는 top이고, 일괄적으로 아이콘의 위치를 변경하려면 data-role="navbar" 속성을 가진 태그에 data- 
           iconpos 속성을 추가하면 된다.
        5. 한 행에 최대 5개까지 탭 버튼을 추가할 수 있으며 5개를 넘어가면 순서대로 한 행에 두개씩 여러 행으로 탭 버튼을 배치한다.


      # 리스트 뷰
        1. jQuery Mobile에서는 리스트뷰(Listview)라는 리스트를 표시하는 UI를 제공한다.
        2. 리스트는 <ul>, <ol> 태그를 기반으로 만들며, data-role="listview" 속성을 추가하면 스마트 디바이스에 최적화된 리스트를 
           제공한다.

    
      # 리스트 뷰 종류
        1. 연결된 리스트 : 리스트의 항목 <li> 태그 안에 <a> 태그를 입력하면 오른쪽 끝에 화살표가 표시가 되는 연결된 리스트(linked 
                          list)가 생성된다.
        2. 일련번호를 가진 리스트 : <ol> 기반의 리스트를 구성하면 일련번호가 표시되는 리스트를 생성한다.
        3. 중첩 리스트 : 리스트 항목 <li> 안에 중첩된 <ul> 또는 <ol> 기반의 연결 리스트를 구성할 수 있다.
           -> 하위 리스트에는 상위 리스트에서 선택한 항목이 헤더에 표시되고, 기본적으로 테마b가 적용된다.
        4. 스플릿 버튼 리스트 : 1) 리스트의 항목 <li> 태그에 <a> 태그를 2개 작성하면 스플릿 버튼 리스트(split button list)가 생성 
                                  된다.
                               2) 스플릿 버튼 리스트는 첫 번째 <a> 태그의 텍스트는 출력하고, 두 번째 <a>태그는 연결 아이콘만 표시 
                                  된다.
                               3) 리스트에 data-split-icon 속성을 추가해 아이콘을 변결할 수 있다.
                               4) data-split-theme 속성으로 아이콘의 테마(기본은 테마b)를 변경할 수 있다.
        5. 리스트 디바이더 : 1) 리스트의 <li> 태그에 data-role="list-divider" 속성을 추가하면 리스트 디바이더(list divider)를 생 
                               성한다.
                            2) 리스트 디바이더는 주로 카테고리나 제목을 표시하는 경우 많이 사용한다.
                            3) 리스트에 data-dividertheme 속성을 추가해 리스트 디바이더의 테마(기본 테마b)를 변경할 수 있다.
        6. 카운트 버블 : 1) 리스트의 <li> 태그 내의 <span> 영역에 class="ui-li-count" 속성을 추가하면 항목의 오른쪽에 카운트 버블 
                           (count bubble)을 표시한다.
                        2) 주로 새로운 소식의 건수 혹은 신규 등을 표시하는 데 사용한다.
                        3) 리스트에 data-count-theme 속성을 추가해 카운트 버블의 테마를 변경할 수 있다.
        7. 썸네일 리스트 : 1) 리스트의 <li> 태그 안에 <img> 태그를 사용하면 왼쪽에 이미지가 표시되는 썸네일 리스트(thumbnail 
                             list)를 만들 수 있다.
                          2) 썸네일 리스트는 왼쪽 영역에 가로 80px, 세로 80px로 이미지를 표시한다.
        8. 아이콘 리스트 : 1) 리스트의 <li> 태그 안에 <img> 태그 안에 class="ui-li-icon" 속성을 추가하면 아이콘처럼 더 작은 이미 
                             지로 표시되는 아이콘 리스트를 만들 수 있다.
                          2) 아이콘 리스트는 왼쪽 영역에 가로 16px, 세로 16px로 이미지를 표시한다.


      # 컨텐트 형식 적용하기
        1. 리스트 내의 <li> 태그에 <h#>, <p>, <strong>과 같은 태그들을 이용하여 형식을 적용할 수 있다.
        2. <p>와 같은 태그에 class="ui-li-aside" 속성을 추가하여 오른쪽 상단에 표시되게 할 수도 있다.


      # 인셋 스타일
        1. 리스트에 data-inset = "true" 속성을 추가하면 인셋 스타일(inset style)의 리스트를 만들 수 있다.
        2. 이 속성이 적용되면 모서리가 둥글고 여백이 있는 리스트를 표시한다.


      # 검색 필터 적용 리스트
        1. jQuery Mobile은 리스트 내의 항목을 검색할 수 있는 검색 필터 구현 기능을 제공한다.
        2. 리스트에 data-filter="true" 속성을 추가하면 리스트 상단에 검색 상자가 표시된다.
        3. 리스트에 data-filter-placeholder 속성과 문자열 값을 함께 추가하면 플레이스 홀더 값으로 표시된다.


      # 필드 컨테이너
        1. jQuery Mobile은 스마트 디바이스에서 사용자 입력을 최적화한 폼 요소를 제공한다.
        2. 폼 요소를 사용하기 위해선 dadta-role="fieldcontain" 속성을 가진 요소 안에 폼 입력 요소를 추가해야 한다.
        3. 이 속성을 적용하면 화면 폭에 따라 라벨의 위치가 폼 요소의 좌측 혹은 좌측 상단 위에 놓이게 된다.


      # 텍스트 입력 필드
        - jQuery Mobile은 텍스트 입력을 위한 <input> 태그의 다양한 타입을 지원하며, 입력 타입에 맞춰 스마트 디바이스의 소프트 키보 
          드가 제공된다.

    
      # 슬라이더
        1. jQuery Mobile은 HTML5에 추가된 range 타입의 input 태그를 지원한다.
        2. 범위를 나타내기 위해 min, max 속성을 지정하고 초기값을 value 속성에 지정한다.
        3. step 속성이 있어서 슬라이딩 시 증감 설정이 가능하다.


      # 플립 토글 스위치(flip toggle switch)
        1. on/off 스위치처럼 동작하는 사용자 인터페이스이다.
        2. select 요소에 data-role="slider" 속성을 추가하면 사용 가능하다.
        3. 일반적으로 스위치 on에 해당하는 값을 두 번째 옵션으로 지정해서 사용한다.


      # 라디오 버튼
        1. jQuery Mobile에서는 라디오 버튼을 사용하기 위해 radio 타입의 <input> 태그와 <label>을 묶어 사용한다.
        2. 라디오 버튼 그룹을 만들기 위해 data-role="controlgroup" 속성을 가진 <fieldset> 태그 안에 위치시키면 사용하기 쉬운 라디 
           오 버튼이 생성된다.
        3. <fieldset> 태그에 <legend> 태그를 추가해 라디오 버튼 그룹에 대한 라벨을 생성한다.
        4. 기본적으로 세로로 출력되며 <fieldset> 태그에 data-type="horizontal" 속성을 추가하면 가로로 배치된다.


      # 체크박스 버튼
        1. jQuery Mobile에서는 체크 박스 버튼을 사용하기 위해 checkbox 타입의 <input> 태그와 <label>을 묶어 사용한다.
        2. 체크박스 버튼 그룹을 만들기 위해 data-role="controlgroup" 속성을 가진 <fieldset> 태그 안에 위치시키면 사용하기 쉬운 체 
           크 박스 버튼이 생성된다.
        3. <fieldset> 태그에 <legend> 태그를 추가해 체크박스 버튼 그룹에 대한 라벨을 생성한다.


      # 셀렉트 메뉴
        1. 셀렉트 메뉴는 네이티브 옵션 메뉴를 기반으로 동작한다.
        2. data-native-menu="false" 속성을 지정하면 jQuery Mobile이 제공하는 팝업 방식의 셀렉트 메뉴를 사용할 수 있다.
        3. 다중 선택 기능은 data-native-menu 속성의 값이 false일 경우에만 가능하며, mutiple="mutiple" 속성을 설정해 사용한다.


      # 레이아웃 그리드
        1. 스마트 디바이스는 스크린 폭이 그다지 넓지 않기 때문에 다중 컬럼 레이아웃을 사용하는 것을 일반적으로 권장하지 않는다.
        2. 버튼이나 네비게이션 탭과 같이 옆으로 작은 요소들을 배치해야 하는 경우 jQuery Mobile은 ui-grid로 불리는 블록 스타일 클래 
           스를 통해 CSS 기반의 다중 컬럼 분할 기능을 제공한다.
        3. 클래스
           1) ui-grid-a : 두 개의 컬럼을 균등 분할해 레이아웃을 구성한다.
           2) ui-grid-b : 세 개의 컬럼을 균등 분할해 레이아웃을 구성한다.
           3) ui-grid-c : 네 개의 컬럼을 균등 분할해 레이아웃을 구성한다.
           4) ui-grid-d : 다 섯개의 컬럼을 균등 분할해 레이아웃을 구성한다.
           -> 1) 그리드는 폭을 100% 사용하고, 패딩과 마진이 없으며, 보더와 백그라운드가 없는 보이지 않는 컨테이너이다.
              2) 그리드 컨테이너 내에서 자식요소는 순차적으로 ui-block-a/b/c/d/e 클래스를 지정하여 배치한다.
              3) 다중 행을 구성할 때 ui-block-a 클래스가 적용된 요소가 각 행의 맨 앞에 배치된다.

      # 콜렙서블 콘텐트 블록
        1. data-role="collapsible' 속성을 이용하면 탭(tap) 조작으로 내용을 접었다 폈다하는 콜렙서블 콘텐트 블록을 만들 수 있다.
        2. 콜렙서블 컨텐트 블록에서는 h1 ~ h6 요소를 이용해 제목을 설정한다.
        3. 콜렙서블 컨텐트 블록은 블록이 접힌 상태를 기본값으로 가지며, data-collapsible="false" 속성을 지정해 펼친 상태를 표시할 
           수 있다.
        4. 기본적으로 인셋이 적용되어 있기 때문에 인셋을 제거하기 위해선 data-inset="false" 속성을 지정하면 된다.
        5. data-mini="true" 속성으로 컴팩트 버전을 만들 수 있으며, data-collapsible-icon과 data-expanded-icon 속성을 이용해 아 
           이콘을 변경할 수 있다.


      # 콜렙서블 셋(아코디언)
        1. data-role="collapsible-set" 속성을 이용하면 탭(tab) 조작으로 내용을 접었다 폈다하는 콜렙서블 셋을 생성한다.
        2. 콜렙서블 셋은 모든 블록이 접힌 상태를 기본값으로 가지며, data-collapsible="false" 속성을 지정한 블록은 펼친 상태를 표시 
           한다.


      # 테마롤러 디자인하기
        1. jQuery Mobile에서는 테마롤러라는 온라인 도구를 이용해 직관적으로 테마를 디자인할 수 있는 도구를 제공한다.
        2. 이 도구를 통해 테마 디자인 작업을 완료하면 사용자 정의 테마의 CSS 파일을 다운로드할 수 있다.
        3. 테마롤러 온라인 도구 : http://themeroller.jquerymobile.com/


      # mobileinit 이벤트
        1. jQuery Mobile이 구동되면 document 객체에서 mobileinit 이벤트가 트리거 된다.
           -> on() 메소드에서 이 mobileinit 이벤트에 대한 이벤트 핸들러를 등록하면 jQuery Mobile 환경설정에 대한 사용자 초기화가 
              가능하다.
        ex) $(document).on("mobileinit", function(event) {
              // 사용자 정의 환경 설정 초기화를 실행합니다.
            });

        2. 스크립트는 mobileinit 이벤트가 jQuery Mobile 라이브러리 로딩시 발생한다.
           -> jQuery 라이브러리 참조 구문과 jQuery Mobile 라이브러리 참조 구문 사이에 위치시킨다.
           ex) <script src="js/jquery-1.11.1.js"></script>
               <script src="js/custom-scripting.js"></script>
               <script src="js/jquery.mobile-1.4.2.js"></script>

        3. mobileinit 이벤트는 페이지 컨테이너 단위의 초기화가 아닌 전체 웹 앱의 초기화를 의미하며 앱이 최초 구동시 한 번 발생하는 
           이벤트이다.


      # 기본환경 설정
        1. jQuery Mobile의 기본 환경설정은 mobileinit 이벤트 발생시 이벤트 핸들러에서 $.extend 메소드로 $.mobile 객체를 확장해 
           기본설정을 변경 가능하다 
           ex) $(document).on("mobileinit", function() {
                 $.extend( $.mobile, {
                     foo : bar
                 });
               });

               또는

               $(document).on("mobileinit", function() {
                   $.mobile.foo = bar;
               });

        2. 설정 프로퍼티
           - activeBtnClass
             1) 기본값 : “ui-btn-active”
             2) 활성화된 버튼에 사용되는 CSS 클래스이다
           - activePageClass
             1) 기본값 : “ui-page-active”
             2) 현재 페이지에 대한 CSS 클래스이다.
           - ajaxEnabled
             1) 기본값 : true
             2) Ajax 방식의 페이지 전환을 사용할지에 대한 설정이다.
           - allowCrossDomainPages
             1) 기본값 : false
             2) 기존의 페이지 전환 방식을 도메인간에서도 사용할지에 대한 설정이다.
                -> 폰 갭을 사용하면 true로 설정해야 한다.
           - autoInitializePage
             1) 기본값 : true
             2) DOM이 준비되면 $.mobile.initialize() 메소드를 자동으로 호출할지에 대한 설정이다.
           - defaultDialogTransition
             1) 기본값 : 'pop'
             2)  ‘pop’ 다이얼로그 화면전환 기본설정이다.
           - defaultPageTransition
             1) 기본값 : ‘fade’
             2) 페이지 전환 기본설정이다.
           - ns
             1) 기본값 : “”
             2) data- 속성에 사용되는 네임스페이스이다.
                -> “myns-”로 지정하면 data- 속성이 모두 data-myns- 속성으로 바뀌고, 이 프로퍼티를 변경하면 테마 CSS 변경이 필요하 
                   다.
           - pageLoadErrorMessage
             1) 기본값 : “Error Loading Page”
             2) Ajax를 통해 페이지 로딩이 실패할 때 보여줄 텍스트이다.
           - pageLoadErrorMessageTheme
             1) 기본값 : “e”
             2) 에러 메시지박스가 사용하는 테마이다.
           - transitionFallbacks.[transition]
             1) “fade”
             2) 특정 화면 전환의 3D 변환을 지원하지 않는 브라우저에 대한 대체 화면 전환이다.


      # 페이지 초기화 이벤트 (pagebeforecreate, pagecreate, pageinit)
        1. jQuery Mobile은 페이지의 태그들과 관련된 플러그인들을 자동 초기화한다.
        2. 페이지 플러그인에 의해 제어되는 자동 초기화는 실제 자동 초기화 전과 후에 이벤트를 디스패치(event dispatch)한다.
           -> 이 때 사전 초기화와 사후 초기화를 통해 페이지를 조작할 수 있다.
        3. 이 이벤트는 매번 페이지가 나타나고 사라질 때마다 발생하는 페이지 전환 이벤트와 달리 페이지 당 한 번만 발생한다는 점에 주 
           의한다.
        4. jQuery Mobile에서는 페이지를 직접 로딩하든 Ajax를 이용한 페이지 로딩이든 간에 상관없이 작동하는 pageinit 이벤트를 
           ready 이벤트 대신 사용할 것을 권장한다.
        5. pagebeforecreate -> pagecreate -> pageinit
           ex) $( '#aboutPage' ).on( 'pagebeforecreate',function(event) {
                   // 위젯이 자동 초기화(auto-initialization)되기전 이 페이지를 여기서 조작한다.
               });

               $( '#aboutPage' ).on( 'pagecreate',function(event) {
                   // 페이지가 DOM에 생성되었을 때 pagecreate 이벤트가 발생하며 커스텀 위젯을 만드는 작업 등을 여기서 한다.
               });

               $( '#aboutPage' ).on( 'pageinit',function(event) {
                   // 페이지에서 필요한 초기화 작업를 여기서 조작한다.
               });


      # 페이지 변경 이벤트 (pagebeforechange, pagechange, pagechangefailed)
        1. 페이지 간의 네비게이션은 $.mobile.changePage() 메소드 호출을 통해 일어난다.
        2. 이 메소드는 우리가 이동하고자 하는 페이지가 DOM에 로드되고 추가된 후, 현재 페이지와 다음 페이지 사이의 페이지 전환 애니 
           메이션이 시작되도록 하는 것을 담당한다.
        3. 이 과정에서 changePage() 메소드는 두 개의 이벤트를 발생 시키는데, pagebeforechange 이벤트가 먼저 발생하고, 변경 요청의 
           성공 여부에 따라 pagechange 이벤트 혹은 pagechangefailed 이벤트가 발생한다.
        4. pagebeforechange -> pagechange(성공 시)
                            -> pagechangefailed(실패 시)


      # 페이지 전환 이벤트 (pagebeforeshow, pagebeforehide, pageshow, pagehide)
        1. 페이지 전환 이벤트는 현재 페이지를 새 페이지로의 변경을 애니메이션 처리하는데 사용한다.
        2. 페이지 전환 이벤트는 페이지가 나타나거나 사라지기 전후에 발생한다.
        3. pagebeforehide -> pagebeforeshow -> pagehide -> pageshow


      # 페이지 로드 이벤트 (pagebeforeload, pageload, pageloadfailed)
        1. 외부 페이지가 DOM으로 로드될 때 발생하는 이벤트이다.
        2. 가장 먼저 pagebeforeload 이벤트가 발생하고, 다음으로 pageload나 pageloadfailed 이벤트가 발생한다.
        3. pagebeforeload -> pageload -> pageloadfailed


      # tap, taphold
        1. tap 이벤트는 터치 발생 후 트리거되는 이벤트이고 taphold는 터치를 계속 유지하면 트리거되는 이벤트이다.
        2. taphold 이벤트 발생을 위한 유지시간은 $.event.special.tap.tapholdThreshold 프로퍼티에 설정한다.
        3. 기본값은 750(ms)이다.


      # swipe, swipeleft, swiperight 이벤트
        1. 1초 안에 수평 30픽셀 이상, 수직 75픽셀 이하 드래그가 발생하면 swipe 이벤트가 발생한다.
        2. 모든 swipe 이벤트는 조건을 만족할 때 발생하게 되며, 설정 프로퍼티를 통해 변경이 가능하다.
        3. swipeleft 이벤트는 왼쪽으로 움직이는 스와이프 이벤트가 발생했을때 트리거된다.
        4. swiperight 이벤트는 오른쪽으로 움직이는 스와이프 이벤트가 발생했을때 트리거된다.
        5. 설정프로퍼티
           - $.event.special.swipe.scrollSuppressionThredshold
             1) 기본값 : 10px
             2) 수평 이동이 이 이상이면 스크롤이 일어나지 않도록 한다.
           - $.event.special.swipe.durationThredshold
             1) 기본값 : 1000ms
             2) 스와이프 이동 최대 시간이다.
           - $.event.special.swipe.horizontalDistanceThredshold
             1) 기본값 : 30px
             2) 스와이프 수평이동의 최소값이다.
           - $.event.special.swipe.verticalDistanceThredshold 
             1) 기본값 : 75px
             2) 스와이프 수직이동의 최대값이다.


      # orientationchange 이벤트
        1. 디바이스가 수직 혹은 수평으로 방향을 바꾸면 orientationchange 이벤트가 발생한다.
        2. 이벤트가 발생할 때 window 객체의 orientation 프로퍼티 값을 이용하면 세부 제어가 가능하다.


      # $.mobile.changePage()
        1. 페이지 간의 네비게이션은 $.mobile.changePage() 메소드 호출을 통해 일어난다.
        2. 이 메소드는 우리가 이동하고자 하는 페이지가 DOM에 로드되고 추가된 후, 현재 페이지와 다음 페이지 사이의 페이지 전환 애니 
           메이션이 시작되도록 하는 것을 담당한다.
        3. 프로퍼티
           - allowSamePageTransition
             1) 타입 : boolean
             2) 기본값 : false
             3) 동일한 현재 페이지에 대한 요청에 페이지 전환 적용
           - changeHash
             1) 타입 : boolean
             2) 기본값 : true
             3) 로케이션 바의 해시를 갱신할 지 여부
           - data
             1) 타입 : object, string
             2) 기본값 : undefined
             3) Ajax 페이지 요청을 통해 전달할 데이터
           - dataUrl
             1) 타입 : string
             2) 기본값 : undefined
             3) changePage() 완료 시 로케이션을 갱신할 때 사용할 URL
           - pageContainer
             1) 타입 : jQuery collection
             2) 기본값 : $.mobile.pageContainer
             3) 페이지를 포함하는 요소
           - reloadPage
             1) 타입 : boolean
             2) 기본값 : false
             3) 강제로 페이지를 리로드
           - reverse
             1) 타입 : boolean
             2) 기본값 : false
             3) 페이지가 나타날 때의 방향
           - role
             1) 타입 : string
             2) 기본값 : undefined
             3) 페이지를 나타낼 때 사용하는 data-role의 기본값
           - showLoadMsg
             1) 타입 : boolean
             2) 기본값 : true
             3) 외부 페이지 로딩 시 로딩 메시지 표시 여부
           - transition
             1) 타입 : string
             2) 기본값 : $.mobile.defaultPageTransition
             3) 페이지를 나타낼 때의 기본 전환 애니메이션
           - type
             1) 타입 : string
             2) 기본값 : "get"
             3) 페이지 요청 메소드 (get/post)


      # $.mobile.loadPage()
        1. 외부 페이지를 로딩해 DOM에 추가하는 역할을 담당한다.
        2. changePage()가 내부적으로 호출하는 이 메소드는 첫 번째 인자로 전달된 URL에 해당하는 페이지를 백그라운드에서 로딩한다.
           -> 현재 페이지에 영향을 주지는 않는다.
        3. 두 번째 인자로 프로퍼티를 이용해 객체 리터럴을 전달한다.
        4. 프로퍼티
           - data
             1) 타입 : object, string
             2) 기본값 : undefined
             3) Ajax 페이지 요청을 통해 전달된 데이터
           - loadMsgDelay
             1) 타입 : number
             2) 기본값 : 50
             3) 로딩 메시지가 나타나기 전의 지연 시간(ms)
           - pageContainer
             1) 타입 : jQuery collection
             2) 기본값 : $.mobile.pageContainer
             3) 로드된 후 페이지를 포함하는 요소
           - reloadPage
             1) 타입 : boolean
             2) 기본값 : false
             3) 강제로 페이지를 리로드
           - role
             1) 타입 : string
             2) 기본값 : undefined
             3) 페이지를 나타낼 때 사용하는 data-role의 기본값
           - showLoadMsg
             1) 타입 : boolean
             2) 기본값 : false
             3) 외부 페이지 로딩 시 로딩 메시지 표시 여부
           - type
             1) 타입 : string
             2) 기본값 : "get"
             3) 페이지 요청 메소드 (get/post)


      # $.mobile.loading()
        1. $.mobile.loader.prototype.options의 옵션들을 이용하거나 프로퍼티를 이용해 객체 리터럴을 전달하면 페이지 로딩 메시지를 
           표시하거나 보이지 않게 한다.
        2. 프로퍼티
           - theme
             1) 타입 : string
             2) 기본값 : "a"
             3) 메시지에 대한 테마 스와치
           - text
             1) 타입 : string
             2) 기본값 : "loading"
             3) 로딩 메시지 문자열
           - textonly
             1) 타입 : boolean
             2) 기본값 : false
             3) true일 경우 메시지가 나타나면 스피너 이미지가 사라진다.
           - textVisible
             1) 타입 : boolean
             2) 기본값 : false
             3) true일 경우 스피너 아래 메시지가 보인다.
           - html
             1) 타입 : string
             2) 기본값 : ""
             3) 로더의 innerHTML을 교체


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