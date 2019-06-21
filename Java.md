### Java

      # 객체 :  상태와 행위를 가지고 있는것을 뜻한다.


      # 오버로딩 : 같은 이름의 메서드를 여러개 가지면서 매개변수의 유형과 개수를 다르게 하여 사용한다.
      # 오버라이딩 : 상위 클래스가 가지고 있는 메서드를 하위 클래스가 재정의해서 사용한다.


      # 직렬화(Serialize)
       - 자바 직렬화란 자바 시스템 내부에서 사용되는 객체 또는 데이터를 외부의 자바 시스템에서도 사용할 수 있도록 바이트(byte) 형태      
         로 데이터 변환하는 기술과
         바이트로 변환된 데이터를 다시 객체로 변환하는 기술(역직렬화)을 뜻한다.
         -> 객체를 직렬화하여 전송 가능한 형태로 만든다.
            객체들의 데이터를 연속적인 데이터로 변환한다.
            Stream을 통해 데이터를 읽는다.
      
       - 직렬화가 사용될 때 : 객체 단위로 네트워크를 통해서 전송하고 싶을 때나 파일로 저장할 때 주로 사용된다.
      
       - 시스템적으로는 JVM(Java Virtual Machine 이하 JVM)의 메모리에 상주(힙 또는 스택)되어 있는 객체 데이터를 바이트 형태로 변      
         환하는 기술과 직렬화된 바이트 형태의 데이터를 객체로 변환해서 JVM으로 상주시키는 형태를 뜻한다.
         -> JVM 힙 : 사용자가 직접 관리할 수 있는, 해야만 하는 메모리영역이다.
                     사용자에 의해 메모리 공간이 동적으로 할당되고 해제된다.
                     코드에서 'new'명령을 통해 생성된 인스턴스 변수가 저장된다.
            JVM 스택 : 지역변수(로컬변수)와 매개변수(파라미터)가 저장된다.
       
       - 역직렬화 : 직렬화된 파일 등을 역으로 직렬화하여 다시 객체의 형태로 만드는 것을 의미한다.
                   저장된 파일을 읽거나 전송된 Stream 데이터를 읽어 원래 객체의 형태로 복원한다.

       1. 직렬화의 조건
           - 자바 기본(primitive) 타입과 java.io.Serializable 인터페이스를 상속받은 객체는 직렬화 할 수 있는 기본 조건을 가진다.

        2. 직렬화 방법
           : 자바 직렬화 방법은 java.io.ObjectOutputStream 객체를 이용한다.
       
        3. 역직렬화의 조건
           - 직렬화된 객체의 클래스가 classpath에 존재해야 하며 import 되어 있어야 한다.
             -> classpath : 자바 가상머신이 프로그램을 실행할 때, 클래스 파일을 찾기 위한 기준이 되는 파일 경로
           - 자바 직렬화 대상 객체는 동일한 serialVersionUID 를 가지고 있어야 한다.
          
        4. 직렬화 사용 이유
           - CSV, JSON, 프로토콜 버퍼 등은 시스템의 고유 특성과 상관없는 대부분의 시스템에서의 데이터 교환 시 많이 사용되지만,
             자바 직렬화 형태의 데이터 교환은 자바 시스템 간의 데이터 교환을 위해서 사용한다.
          
        5. 직렬화의 장점
           - 자바 직렬화는 자바 시스템에서 개발에 최적화되어 있다.
             -> 복잡한 데이터 구조의 클래스의 객체라도 직렬화 기본 조건만 지키면 큰 작업 없이 바로 직렬화와 역직렬화가 가능하다.
           - 데이터 타입이 자동으로 맞춰지기 때문에 관련 부분을 큰 신경을 쓰지 않아도 된다.
             -> 역직렬화가 되면 기존 객체처럼 바로 사용할 수 있다.

        6. 기타
           - transient를 이용해 멤버변수의 일부를 제외하여 직렬화 대상에서 제외할 수 있다.
             ex) public class User implements Serializable {
                   private String id;
                   private transient String password;
                   private String email;
                   //....
                 }
                 -> password를 직렬화에서 제외
             
           - 다른 객체를 멤버 변수로 가지고 있는 경우에는 객체 멤버 변수가 Serializable 인터페이스를 구현한 클래스가 하나라도 없다       
             면 직렬화할 수 없다.
             ex) public class User implements Serializable {
                   private String id;
                   private transient String password;
                   private String email;
                   
                   ItemInfo itemInfo;
                   Calendar regDate;
                   //.... 
                 }
                 -> ItemInfo 객체가 Serializable 인터페이스를 구현한 클래스가 아니면 User 클래스는 직렬화할 수 없다.
                    Calendar는 java.util 에서 제공하는 기본 클래스로 자체적으로 Serializable을 구현한 클래스이므로 User클래스는        
                    직렬화 가능하다.
       
       6. 참고 http://woowabros.github.io/experience/2017/10/17/java-serialize.html
               https://flowarc.tistory.com/entry/Java-%EA%B0%9D%EC%B2%B4-%EC%A7%81%EB%A0%AC%ED%99%94Serialization-       
               %EC%99%80-%EC%97%AD%EC%A7%81%EB%A0%AC%ED%99%94Deserialization


      # Enum : final static string과 같은 효과를 낼 수 있고, 서로 연관된 상수들의 집합을 의미한다.(열거형)
       클래스처럼 보이게 하는 상수로 서로 관련있는 상수들끼리 모아 상수들을 대표할 수 있는 이름으로 타입을 정의하는 것이다.

       장점
       1. 코드가 단순해지고, 가독성이 좋다.
       2. 인스턴스 생성과 상속을 방지하여 상수값의 타입안정성이 보장된다.
       3. enum class를 사용해 새로운 상수들의 타입을 정의함으로 정의한 타입이외의 타입을 가진 데이터값을 컴파일시 체크한다.
          -  final static string과 같은 방식으로 상수를 정의하고 유효성 검사 로직이 없는 상태에서 원치 않는 값이 들어갔을 경우 런 
             타임 시 문제가 발생하고 엉뚱한 결과값을 얻는다.
             이러한 결과는 자바 컴파일 시 문제점을 발견할 수 없기 때문이다. (예로 상수의 값과 관계없이 타입만 일치하는 값이 들어가 
             는 경우 컴파일 시 문제가 발견되지 않는다.)
             상수가 무수히 많고 복잡한 경우 프로그램의 오작동을 일으킬 수 있다.
             하지만 enum은 컴파일시 우리가 기대하지 않는 상수값의 할당을 사전에 체크할 수 있다.
       4. 키워드 enum을 사용하기 때문에 구현의 의도가 열거임을 분명하게 알 수 있다.

       Enum 선언 : 다른 클래스와 마찬가지로 별도의 java파일, 클래스 내부, 클래스 외부에 선언 가능하다.
                   1. 별도의 java파일에 선언
                      ex) <<DevType.java>>
                          package EnumExample; 
                          public enum DevType {
                             MOBILE, WEB, SERVER
                          }
                          ------------------------
                          <<Developer.java>>
                          package EnumExample;
                          public class Developer {
                             public String name;
                             public int career;
                             public DevType type;
                          }
                    2. 클래스 내부에 선언
                       ex) <<Developer.java>>
                          package EnumExample;
                          package EnumExample;
                          public class Developer {
                             public String name;
                             public int career;
                             public enum DevType {
                                MOBILE, WEB, SERVER
                             }
                          }
                    3. 클래스 외부에 선언
                       ex) <<Develoer.java>>
                          package EnumExample;
                          public class Developer {
                             public String name;
                             public int career;
                             public DevType type;
                          }
                          enum DevType {
                             MOBILE, WEB, SERVER
                          }

                   특징
                   1) 열거형으로 선언된 순서에 따라 0부터 인덱스 값을 가지고 순차적으로 증가된다.
                   2) enum 열거형으로 지정된 상수들은 모두 대문자로 선언한다.
                   3) 마지막에 열거형 변수들을 선언한 후 세미콜론(;)은 찍지 않는다.
                      ex) MOBILE, WEB, SERVER
                   4) 상수와 연관된 문자를 연결시킬 경우 세미콜론(;) 찍는다.
                      ex) MOBILE("안드로이드"), WEB("스프링"), SERVER("리눅스");
                      -> 상수("연관시킬 문자")
       
                   Enum 메서드
                   1. Static Methods
                      - valueOf(String arg) : String 값을 enum에서 가져오고 값이 없으면 예외 발생한다.
                                              내부적으로 자기 자신 Class를 가져온다.
                      - valueOf(Class<T>class, String arg) : 넘겨받은 class에서 String을 찾아 enum에 가져온다.
                      - values() : enum의 요소들을 순서대로 enum타입의 배열로 리턴한다.
                                   ENUM$VALUES의 카피로 자주 호출하지 않는 것이 좋다.
                   2. Static이 아닌 Methods
                      - name() : 호출된 값의 이름을 String으로 리턴한다.
                      - ordinal() : 해당 값이 enum에 정의된 순서를 리턴한다.
                      - compareTo(E o) : enum과 지정된 객체의 순서를 비교하고 지정된 객체보다 작은 경우 음의 정수, 동일하면 0,             
                                         크면 양의 정수를 리턴한다.
                      - equals(Object other) : 지정된 객체가 enum 정수와 같은 경우 true를 리턴한다.
            
                   원하는 EnumType 가져오는 방법
                   1) enum형 객체를 만들어서 가져오기
                      ex) DevType devType = DevType.MOBILE;
                   2) valueOf() 메서드를 이용하여 가져오기
                      ex) DevType devType = DevType.valueOf("WEB");
            
                   참고 : https://limkydev.tistory.com/66
                          http://woowabros.github.io/tools/2017/07/10/java-enum-uses.html


      # foreach문
         - 향상된 for문
         for(변수타입 변수이름 : 배열이름) {
            실행부분
         }
         ex) public class ForTest{
               public static void main(String[] args) {
                  int array[] = {10, 20, 30, 40, 50};
                  for(int number : array) {
                     System.out.println(number);
                  }
               }
            }
         ---------------------------------------------------------
         ex)  for (FileVo fileVo : list) {
                fileDao.save(fileVo);
                boardVo.setBoardFileSeq(fileVo.getSeq());
              }
              - 오직 배열의 값을 가져다 사용할 수 있지만 수정할 수는 없다.


      # List, Set, Map
      - List : 순서가 있는 데이터의 집합이다.
               데이터의 중복을 허용한다.
               1. LinkedList : 양방향 포인터 구조로 데이터의 삽입, 삭제가 빈번할 경우 빠른 성능을 보장한다.
               2. Stack
               3. Vector
               3. ArrayList : add 메서드 실행이 빠르고, 배읠의 크기를 마음대로 조절할 수 있다.
                              단방향 포인터 구조로 순차적인 접근에 좋다.
      
      - Set : 순서를 유지하지 않는 데이터의 집합이다.
              데이터의 중복을 허용하지 않는다.
              1. HashSet : 가장 빠른 접근 속도를 가지고, 순서를 예측할 수 없다.
              2. TreeSet : 정렬된 순서대로 보관하며, 정렬 방법을 지정할 수 있다.
      
      - Map : 키(key)와 값(value)의 쌍으로 이루어진 데이터의 집합이다.
              순서는 유지되지 않는다.
              키는 중복을 허용하지 않는다.
              값은 중복을 허용한다.
              1. HashMap : 중복을 허용하지 않고 순서를 보장하지 않는다.
                           키와 값으로 null이 허용되지 않는다.
              2. TreeMap : 정렬된 순서로 키와 값을 저장하며 빠른 검색이 가능하다.
                           저장시 정렬(오름차순)을 하기 때문에 저장시간이 오래 걸린다.
              3. HashTable
              4. Properties


      # 함수형 프로그래밍
      1. 프로그래밍 언어나 방식을 배우는것이 아니라 함수로 프로그래밍하는 사고를 배우는것을 말한다.
      2. 일반적인 프로그래밍에서 함수가 특정 동작을 수행하는 역할을 담당하는 것과는 반대로 수학적 함수의 계산으로 취급하고 상태와 가      
         변 데이터를 멀리하는 방식이다.
      3. 함수형프로그래밍 조건
         - 1급 객체 : 변수나 데이터 구조안에 담을 수 있다, 파라미터로 사용할 수 있다, 반환값으로 사용할 수 있다.
           -> 함수 프로그래밍에서 클래스 외에 함수 또한 객체이기 때문에 함수를 값으로 할당 할수 있고, 파라미터로 전달 및 결과 값으      
              로 반환이 가능하다.
         - 고차함수 : 함수에 함수를 파라미터로 사용할 수 있다.
          (고계함수)  함수의 반환값으로 함수를 사용할 수 있다.
                      -> 고차 함수는 1급 함수의 부분 집합이다.
         - 불변성 : 함수형 프로그래밍에서는 데이터가 변할 수 없다.
                    데이터 변경이 필요한 경우, 원본 데이터 구조를 변경하지 않고 복사하거나 새로 만들어서 사용한다.
                    -> 재사용을 줄인다.
         - 순수 함수 : 동일한 입력에는 항상 같은 값을 반환해야한다.
                       함수의 실행은 프로그램의 실행에 영향을 미치지 않아야 한다.
                       -> side-effect가 없어야 한다.
         - 익명 함수 : 이름이 없는 함수를 정의할 수 있어야 한다.
      

      # 함수형 인터페이스
      1. 단 하나의 메서드만 선언된 인터페이스이다.
         -> 두 개의 메서드를 가지면 컴파일 시 에러가 발생한다.
      2. @FuntionalInterface라고 명시적으로 선언할 수 있다.


      # 람다식
      1. 메서드로 전달할 수 있는 익명 함수를 단순화한 것이다.
      2. 이름은 없지만 파라미터 리스트, 바디, 반환 형식, 예외 리스트를 가질 수 있다.
         ex) 기존 코드
             Comparator<Apple> byWeight = new Comparator<Apple>() {
               @Override
               public int compare(Apple a1, Apple a2) {
                  return a1.getWeight().compareTo(a2.getWeight());
               }
             }
             ----------------------------------------------------------
             람다식
             Comparator<Apple> byWeight = (Apple a1, Apple a2) -> a1.getWeight().compareTo(a2.getWeight());
             -> 파라미터 리스트 : Apple a1, Apple a2
                화살표(->) : 람다의 파라미터 리스트와 바디를 구분한다.
                람다의 바디 : 두 사과의 무게를 비교한다. return값에 해당하는 표현식이다.
      3. 익명함수를 생성하기 위한 식으로 함수 지향 언어이다.
      4. 자바에서는 클래스의 선언과 동시에 객체를 생성하는데, 단 하나의 객체만을 생성할 수 있는 클래스를 익명 클래스라 하고 람다 표      
         현식은 익명 클래스와 같다.
      
      추가
      1. 함수형 프로그래밍을 나타내는 표현식이다.
      2. 불필요한 코드를 줄이고 가독성을 향상시키는 것이 목표이다.
      3. 메소드를 하나의 식으로 표현한 것이다.
      4. 식별자 없이 실행 가능한 함수 표현식이다.
         * 식별자 : 변수명, 상수명, 클래스명, 패키지명 등을 선언할 때 붙이는 이름
           ex) public class MyClass에서 MyClass
               private int value;에서 value
               public void main(String[] args)에서 args
         
           ex) int min(int x, int y) {
                  return x < y ? x : y;
               }
               -> 람다 : (x, y) -> x < y ? x : y
      5. ( parameters ) -> expression body
         -> expression body가 한줄일 경우 {} 생략가능
            parameter가 하나일 경우 () 생략가능
            '->' 기호는 매개 변수를 이용해서 중괄호 { } 바디를 실행한다는 뜻이다.
            매개 변수의 이름은 개발자가 자유롭게 지정할 수 있으며 인자타입도 명시하지 않아도 된다.
         ( parameters ) -> { expression body }
         () -> { expression body }
         () -> expression body
         => 람다식 유의사항
         1. 매개변수의 타입을 추론할 수 있는 경우에는 타입을 생략할 수 있다.
         2. 매개변수가 하나인 경우에는 괄호(())를 생략할 수 있다.
         3. 함수의 몸체가 하나의 명령문만으로 이루어진 경우에는 중괄호({})를 생략할 수 있다.
            -> 이 때 세미콜론(;)은 붙이지 않는다.
         4. 함수의 몸체가 하나의 return문으로만 이루어진 경우에는 중괄호({})를 생략할 수 없다.
            ex) (매개변수) -> {return 한줄;}
         5. return문 대신 표현식을 사용할 수 있으며, 이때 return값은 표현식의 결과값이 된다.
            -> 세미콜론(;)은 붙이지 않는다.


      # Stream API
      1. 스트림은 '데이터의 흐름’을 말한다.
         -> 계속적으로 이어지는 값들의 연속적인 흐름
      2. 배열 또는 컬렉션 인스턴스에 함수 여러 개를 조합해서 원하는 결과를 필터링하고 가공된 결과를 얻을 수 있다.
         -> 이전에는 배열 또는 컬렉션 인스턴스를 다루는 방법은 for 또는 foreach 문을 돌면서 요소 하나씩을 꺼내서 다루는 방법이였는      
            데 비효율적이다.
      3. 배열과 컬렉션을 함수형으로 처리할 수 있다.

      추가
      1. 컬렉션에대한 기능 작업을 지원하는 클래스이다.
      2. 데이터를 처리하는 임시 구현 코드 대신 질의로 표현 가능한 선언형으로 컬렉션 데이터를 처리한다.
         -> 쿼리를 작성하듯 데이터를 명시적인 방법으로 처리할 수 있다.
      3. 데이터소스를 추상화하고, 컬렉션 데이터를 다루는데 자주 사용되는 메서드들이 정의되어있다.
      
      특징
      1. 데이터 소스를 읽기만하고 변경하지 않는다.
      2. 일회용이다.
      3. 작업을 내부 반복으로 처리한다.

      장점
      1. 병렬처리(multi-threading)가 가능하다.
         -> *병렬 처리 : 하나의 작업을 둘 이상의 작업으로 잘게 나눠서 동시에 진행하는 것을 말한다.
            쓰레드를 이용해 많은 요소들을 빠르게 처리할 수 있다.

      Stream 3단계
      1. 생성하기 : 스트림 인스턴스 생성
      2. 가공가기 : 필터링(filtering), 맵핑(mapping) 등 원하는 결과를 만들어가는 중간 작업
      3. 결과 : 최종적으로 결과를 만들어내는 작업
      
      Stream 메서드
      1. stream.of() : 가변 인자 파라미터를 받아 스트림을 생성한다.
      2. stream.empty() : 요소가 없는 스트림을 생성한다.
      3. stream.generate() : 무한 스트림을 생성하는 정적 메서드(Supplier<T>)이다.
      4. stream.iterate() : 무한 스트림을 만드는 iterate 정적 메서드(UnaryOperator<T>)이다.
      5. stream.filter() : 특정 조건과 일치하는 모든 요소를 담은 새로운 스트림을 반환한다.
      6. stream.map() : 스트림에 있는 값들을 특정 방식으로 변환하여 새로운 스트림을 반환한다.
                        ex) Stream<Character> mapStream = stream.map(s -> s.charAt(0));
                        stream.mapToDouble :  Stream의 요소를 double형으로 변환해 반환한다.
                        stream.mapToInt :  Stream의 요소를 int형으로 변환해 반환한다.
                        stream.mapToLong :  Stream의 요소를 long형으로 변환해 반환한다.
      7. stream.flatMap() : 스트림들을 하나의 스트림으로 합쳐서 하나의 새로운 스트림을 반환한다.
      8. stream.limit(n) : n개 요소까지 포함하는 새로운 스트림을 반환한다.
      9. stream.skip(n) : n개 요소를 버린 후 이어지는 스트림을 반환한다.
      10. stream.concat(a, b) : 두 스트림을 연결하여 새로운 스트림을 반환한다.
      11. stream.distinct() : 중복 값을 제거한 새로운 스트림을 반환한다.
      12. stream.sort() : 정렬된 새로운 스트림을 반환한다.
          -> reversed() : 역순 정렬(내림차순)

      **리덕션(최종연산) 메서드로 최종 연산을 적용한 후에는 스트림을 사용할 수 없다.
      13. stream.count() : 스트림의 요소 개수를 반환한다.
      14. stream.max() : 스트림에서 최대값을 반환한다.
      15. stream.min() : 스트림에서 최소값을 반환한다.
      16. stream.findFirst() : 스트림에서 비어있지 않은 첫번째 값을 반환한다.
      17. stream.findAny() : 스트림에서 순서에 상관없이 일치하는 값 하나를 반환한다.
      18. stream.allMath() : 스트림에서 모든 요소가 조건을 만족하는지 여부를 반환한다. (boolean)
      19. stream.anyMath() : 스트림에서 요소가 1개라도 조건을 만족하는지 여부를 반환한다. (boolean)
                             리덕션(최종연산) 메서드로 최종 연산을 적용한 후에는 스트림을 사용할 수 없다.**
      
      20. stream.collect() : 병렬화를 지원하면서 한 객체의 스트림의 요소들을 모은다.
      21. stream.sum : Stream 요소의 합계를 반환한다.
      22. stream.toArray : stream을 배열로 반환한다.
      23. parallelStream : 순차처리 Stream을 병렬 처리할 수 있는 Stream을 구한다.
      24. sequential  병렬 처리가 가능한 Stream을 순차처리 Stream으로 구한다.
      
      참고 : http://iloveulhj.github.io/posts/java/java-stream-api.html


      # 기타
      ::
      Integer::sum
      -> Integer안의 sum메서드 사용한다.
      String::length
      -> String안의 length메서드 사용한다.


      # Arrays(Class) : 정렬 및 검색과 같은 배열 조작을 위한 다양한 메서드가 포함 되어있다.

      Arrays.asList() : 배열을 List 처럼 사용한다.
                        asList()로 List를 생성하면 원소를 새롭게 추가할 수 없다.
      

      1. List<LanguageEnum> languageList = new ArrayList<LanguageEnum>();
         languageList.add(LanguageEnum.ENGLISH);
         languageList.add(LanguageEnum.KOREAN);
         for (LanguageEnum languageEnum : LanguageEnum.values()) {
           if (!languageList.contains(languageEnum)) {
             languageList.add(languageEnum);
           }
         }
      
      2. Arrays.asList(LanguageEnum.values()).stream().filter(language ->       
         !languageList.contains(language)).forEach(language -> languageList.add(language));
      
      3. Arrays.asList(LanguageEnum.values()).stream().forEach(language -> languageList.add(language));
         List<LanguageEnum> categoryLanguageEnum = languageList.stream().distinct().collect(Collectors.toList());
      
      4. Stream.concat(Stream.of(LanguageEnum.ENGLISH, LanguageEnum.KOREAN), Stream.of(LanguageEnum.values())).distinct();                  
      -> 1번을 2번, 3번, 4번으로 변환한 것이고 2번, 3번은 foreach(사용하지 않는것이 좋다.) 때문에 4번을 사용