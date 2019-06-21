### Mybatis

      # mybatis selectkey
        : <selectKey resultType="int" keyProperty="file_seq" order="AFTER">
           SELECT
              MAX(file_seq)
           FROM
              TB_board_file;
         </selectKey>
         -> 타입이 int인 file_seq 컬럼을 insert문을 실행한 후에 반환한다.


      # selectKey : 값을 넘겨줬던 모델에 선택한 값을 담는다.
      1. keyProperty
         : selectKey 문의 결과가 설정되어야 하는 대상 속성으로 생성된 여러 열이 예상되는 경우 속성 이름의 쉼표로 구분된 목록이 될    
           수 있다.
      2. keyColumn
         : 속성과 일치하는 반환된 결과 집합의 열 이름으로 여러 개의 생성된 열이 예상되는 경우 쉼표로 구분된 열 이름 목록이 될 수 있   
           다.
      3. resultType
         : MyBatis를 사용하면 문자열을 포함하여 간단한 유형을 키로 사용할 수 있고 여러 개의 생성된 열을 예상하는 경우 예상되는 속성    
           또는 Map이 포함된 Object를 사용할 수 있다.
      4. order
         : BEFORE 또는 AFTER로 설정할 수 있다.
           BEFORE로 설정하면 먼저 키를 선택하고 keyProperty를 설정한 다음 insert 문을 실행한다.
           AFTER로 설정하면 INSERT 문을 실행한 다음 selectKey 문을 실행한다.
      5. statementType
         : MyBatis는 Statement, PreparedStatement 및 CallableStatement에 각각 매핑되는 STATEMENT, PREPARED 및 CALLABLE 문 유   
           형을 지원한다.


      # 매핑 시 $,# 차이
        ${} : 1. 파라미터가 String 형태로 들어와 자동으로 파라미터 형태가 된다.
                 ex) #{user_id} 값이 abc일 때 -> USER_ID = 'abc'
              2. 쿼리 주입을 예방할 수 있어 보안측면에서 유리하다.
     
        #{} : 1. 파라미터가 바로 출력된다.
              2. 해당 컬럼의 자료형에 맞추어 파라미터의 자료형이 변경된다.
              3. 쿼리 주입을 예방할 수 없어 보안측면에서 불리하다. (사용자의 입력을 전달받을 때에는 사용하지 않는 것이 좋다.)
              4. 테이블이나 컬럼명을 파라미터로 전달하고 싶을 때 사용한다. (#{}은 자동으로 "(큰따옴표)가 붙는다.)


      # resultMap (http://www.mybatis.org/mybatis-3/ko/sqlmap-xml.html)
        1. 데이터베이스 결과 데이터를 객체에 매핑하는 방법을 정의한 것이다.
        2. DB 필드값과 DTO객체의 프라퍼티(변수)명이 다를 때 사용한다.
        3. DB의 자료를 가져올때 DB Table의 컬럼명과 자바빈 클래스의 변수명을 맞춰 주면 자동으로 데이터를 입력시켜주지만
           DB Table과 변수명이 다를 경우 이름이 달라서 값을 가져오지 못한다. (Vo, Dto에 set하지 못함)
           -> resultMap으로 컬럼명과 변수명을 직접 지정해 줄 수 있다
        4. ex) <resultMap id="boardDto" type="kr.co.prototype.domain.BoardDto">
                 <result column="update_date" property="updateDate" />
                 <result column="board_file_seq" property="boardFileSeq" />
               </resultMap>
               -> resultMap의 id : resultMap의 이름이다.
                  resultMap의 type : resultMap의 타입 (기존 sql문 <select>의 resultType 속성과 같은 값이 들어간다.)
                  result의 column : DB Table의 컬럼명이다.
                  result의 property : Vo, Dto의 변수명이다.
               -------------------------------------------------------------------------------------------------
               <select id="board" resultMap="boardDto">
               -> 기존의 resultType="kr.co.prototype.domain.BoardDto -> resultMap="resultMap id" 로 변경해서 사용한다.


      # resultMap의 assocation과 collection (TB_board의 boardFileSeq에 TB_file이  1개의 file만 연결되어 있으면 1:1, 여러 개 연 
        결되어 있으면 1:N)
        ResultSet이란? 명령에 대한 반환값, 데이터 처리 결과 집합으로, 예로 SELECT * FROM TB_board에서 반환되는 데이터가         
                       ResultSet이다.
        1. Model 객체안에 멤버변수로 또 다른 Model 객체가 있고 해당 객체에 값을 넣을 때 mybatis resultMap의 기능중 assocation과         
           collection를 이용한다.
        2. 속성
           - property : Vo, Dto의 변수명이다. (데이터 처리 결과 ResultSet 객체에 대응)
           - column : DB Table의 컬럼명이다.
           - columnIndex : 옵션값으로서 columnIndexsms DB Table 내의 컬럼의 인덱스이다.
           - jdbcType : DB Table의 컬럼 타입을 명시적으로 정의하는데 사용한다.
                        Date 타입 같은 경우에 명시적으로 선언할 때 필요하고 JAVA는 하나의 Data 타입을 가지지만, SQL 데이터베이스        
                        는 여러 타입의 Data를 가진다.
                        이것을 jdbcType을 통해 명시적으로 지시할 수 있다.
                        String 타입은 VARCHAR, CHAR 또는 CLOB에 의해 생성되고 이런 경우 jdbcType을 정의한다.
                        -> 지원되는 타입 목록에서 설명하는 JDBC 타입으로 JDBC타입은 insert, update 또는 delete 하는 null 입력이         
                           가능한 컬럼에서만 필요하다.
           - javaType : javaType 속성은 객체에 세팅되는 변수 타입을 명시적으로 정의하기 위해 사용된다. ex) original_file_name을         
                        가져올 때 javaType은 "String"
                        Map과 XML mapping과 같은 매핑은 프레임워크를 위한 타입을 제공할 수 없다.
                        만약 javaType이 셋팅되지 않고 프레임워크가 그 타입을 구분할 수 없다면 타입은 객체로 가정되어 처리된다.
                        -> 패키지 경로를 포함한 클래스 전체명이거나 타입 별칭으로 사용한다면 마이바티스는 타입을 찾아낼 수 있다.
                           반면에 HashMap 으로 매핑한다면 기대하는 처리를 명확히 하기 위해 javaType을 명시해야 한다.
           - nullValue : DB table로부터 결과가 NULL이 나온 변수는 nullValue를 통해 NULL 대신 다른 값으로 세팅한다.
           - select : select 속성은 객체 사이의 관계를 서술하고 자동적으로 복합 property 타입을 로드하는데 사용된다.
                      명령문의 property 값은 다른 매핑된 명령문의 이름이 되야 한다. (ex select="selectStudent / <select         
                      id="selectStudent resultType="Student">)
                      column 값은 파라미터처럼 정의되어 실행되는 명령문에 전달된다.
                      -> 다른 매핑된 구문의 ID는 이 프로퍼티 매핑이 필요로 하는 복잡한 타입을 로드한다.
                         column 속성의 칼럼으로 부터 가져온 값은 대상 select 구문에 파라미터로 전달된다.
           - auto-mappgin : 자동 매핑을 활성화할 것인지 정하고, 비활성화일 때는 수동으로 매핑된 속성만 설정된다.
           - resultMap에서 <id column>은 DB Table의 PK를 가진 컬럼, <result column>은 나머지 기본 컬럼이다.
             -> resultMap에서의 <id column>은 필수값이고, association와 collection에서의 <id column>값은 필수가 아니다.


      # Association (has one) : has one 타입의 관계를 다룰 때 사용한다. (1:1 참조관계 처리)
                                속성 : property, javaType, resultMap, column(참조키 설정)
                                하위 태그 : <id>, <result>, <constructor>, <association>, <collection>
                                ex) 어떤 시험지(Sheet)를 푸는학생(Stuent)은 한명일 때 해당 시험지를 조회하면서 그 학생을 조회하 
                                    려고 association 관계로 같이 조회할 수 있다.
                                   class Sheet {
                                      ...
                                      Student student;
                                   }
                                   ---------------------------------
                                   class Student {
                                      int studentId;
                                      ...
                                   }
                                   ---------------------------------
                                   <resultMap id="sheetResult" type="com.xxx.Sheet">
                                      <association property="student" column="stuendId" javaType="Student"      
                                       select="selectStudent"/>
                                   </resultMap>
                                   ---------------------------------
                                   <select id="selectSheet" resultMap="sheetResult">
                                      SELECT ..., student_id studentId, ... FROM sheet WHERE sheet_id = #{sheetId}
                                   </select>
                                   ---------------------------------
                                   <select id="selectStudent" resultType="Student">
                                      SELECT student_id studentId, ... FROM student WHERE student_id = #{studentId}
                                   </select>


      # Collection (has many) : has many 타입의 관계를 다룰 때 사용한다. (1:N 참조관계 처리)
                                속성 : property(Java Object의 property, property의 타입은 Collection이어야 한다.)
                                      ofType : 하나의 row 값과 매칭되는 Java 객체 타입이다.
                                ex) 하나의 Sheet에 여러 문항(Pool)들이 들어있을 때 해당 문항 리스트를 얻어올 때 다음과 같이 작성 
                                    할 수 있다.
                                   class Sheet {
                                      ...
                                      Student student;
                                      List<Pool> pools;
                                   }
                                   ---------------------------------
                                   class Pool {
                                      ...
                                      int sheetId;
                                      ...
                                   }
                                   ---------------------------------
                                   <resultMap id="sheetResult" type="Sheet">
                                      <collection property="pools" javaType="java.lang.ArrayList" column="sheetId"      
                                       ofType="Pool" select="selectPools"/>
                                   </resultMap>
                                   ---------------------------------
                                   <select id="selectSheet" resultMap="sheetResult">
                                      SELECT sheet_id sheetId, .... , FROM sheet WHERE sheet_id = #{sheetId}
                                   </select>
                                   ---------------------------------
                                   <select id="selectPools" resultType="Pool">
                                      SELECT * FROM pool WHERE sheet_id = #{sheetId}
                                   </select>


      # Sql fragment : 공통되는(반복되는) 쿼리 처리
        <sql></sql> : sql문을 작성
        <include refid="id명"></include> : sql문을 포함시킨다.
     
        사용 방법 : 1. <sql></sql>안에 반복되는 쿼리를 작성한다.
                   2. 사용할 부분에서 <include refid="id명"></include>를 사용하여 넣는다.
     
                   ex1 : 반복되는 쿼리를 처리하는 방법
                         <sql id="a">
                            SELECT * FROM TABLE1
                         </sql>
                         -> 1. 공통적으로 반복되는 sql문을 작성한다.

                         <select id="getList" resultType="hashmap">
                           <include refid="a" />
                             WHERE name = #{value}
                         </select>
                         -> include문으로 작성된 sql문의 id를 이용하여 사용한다.

                   ex2 : 다른 테이블(board,file)이 같은 seq를 쓸 때 구별하는 방법
                         <sql id="BoardColumns">
                            ${alias}seq            AS ${prefix}seq,
                            ${alias}subject        AS ${prefix}subject,
                            ${alias}contents       AS ${prefix}contents,
                            ${alias}uid            AS ${prefix}uid,
                            ${alias}regdate        AS ${prefix}regdate,
                            ${alias}update_date    AS ${prefix}update_date,
                            ${alias}board_file_seq AS ${prefix}board_file_seq
                         </sql>
                         -> Board 테이블의 컬럼을 작성한다.
                            ${alias} : Join문때문에 자동으로 붙는 접두어
                            ${prefix} : 변경할 접두어
                         ----------------------------------------------------------------------------------------
                         <sql id="FileColumns">
                            ${alias}seq                AS ${prefix}seq,
                            ${alias}original_file_name AS ${prefix}original_file_name,
                            ${alias}stored_file_name   AS ${prefix}stored_file_name,
                            ${alias}file_size          AS ${prefix}file_size
                         </sql>
                         -> file 테이블의 컬럼을 작성한다.
                         ----------------------------------------------------------------------------------------
                         <select id="findBoardBySearch" resultMap="boardDto">
                            SELECT
                               <include refid="BoardColumns">
                               <property name="alias" value="TB." />
                               <property name="prefix" value="" />
                               </include>,
                               <include refid="FileColumns">
                               <property name="alias" value="TBF." />
                               <property name="prefix" value="TBF_" />
                               </include>,
                               ROW_NUMBER() OVER (ORDER BY TB.seq) AS numbering
                            FROM
                            ...(생략)...
                         </select>
                         -> 첫 번째 <include>문 : join으로 붙는 TB.(alias)를 ""(prefix)지운다.
                            두 번째 <include>문 : join으로 붙는 TBF.(alias)를 TBF_(prefix)로 변경한다.
                         ----------------------------------------------------------------------------------------
                         <resultMap id="boardDto" type="kr.co.prototype.domain.BoardDto" autoMapping="true">
                            <id column="seq" property="seq" />
                            <result column="update_date" property="updateDate" />
                            <result column="board_file_seq" property="boardFileSeq" />
                            <association property="fileVo" javaType="kr.co.prototype.domain.vo.FileVo">
                               <id column="TBF_seq" property="seq" />
                               <result column="TBF_original_file_name" property="originalFileName" />
                               <result column="kbSize" property="fileSize" />
                            </association>
                         </resultMap>
                         -> board column은 TB.을 삭제했기때문에 동일하게 작성한다.
                            File column은 TBF_로 변경했기 때문에 TBF_original_file_name과 같이 작성한다.
                         ----------------------------------------------------------------------------------------


      # columnPrefix : 공통된 컬럼의 접두어를 지정한다.
                       ex) <association property="fileVo" javaType="kr.co.prototype.domain.vo.FileVo" columnPrefix="TBF_">
                       -> seq, original_file_name, stored_file_name.... => TBF_seq, TBF_original_file_name,         
                          TBF_stored_file_name.....


      # #{}, ${}의 차이
       - #{} : 1. 파라미터가 String 형태로 들어와 자동으로 파라미터 형태가 된다.
                  ex) #{user_id}의 user_id 값이 abc라면 쿼리문에는 USER_ID='abc'로 표시
               2. 쿼리 주입을 예방할 수 있어 보안 측면에서 유리하다.
               3. #{}을 이용한 쿼리는 쿼리가 preparedStatement를 사용해 생성된다.
                  ex) UPDATE ? SET TABLE_NAME = ? WHERE ID = ?;
                  -> ?에 bind된 값이 들어가게 된다.
                  statement : DB에 작업을 지시하는 쿼리 등의 명령을 말한다.
                              Statement의 executeUpdate()메소드를 사용하여 insert 명령문을 실행할 때는 작은 따옴 쉼표를 짝을 맞      
                              추어 넣어주어야 한다.
                              ex) stmt.executeUpdate("insert into test values('"+id+"', '"+pwd+"')");
                  preparedStatement : 한번 수행한 쿼리를 캐싱하는 객체로 statement를 상속받는 인터페이스로 SQL구문을 실행시키는       
                                      기능을 갖는 객체이다.
                                      실행할 SQL문을 지정하는데, 값을 동적으로 지정해야할 때 ? 기호로 대체할 수 있다.
                                      ex) PreparedStatement pstmt = conn.prepareStatement("insert into test (id, pwd)       
                                          values(?, ?)");

       - ${} : 1. 파라미터가 바로 출력된다.
               2. 해당 컬럼의 자료형에 맞춰 파라미터 자료형이 변경된다.
               3. 쿼리 주입을 예방할 수 없어 보안 측면에서 불리하기때문에 사용자 입력을 전달할 때에는 사용하지 않는 것이 좋다.
               4. 테이블이나 컬럼명을 파리미터로 전달할 때 사용한다.
                  -> <select id="abc">
                       SELECT ${COLUMN}
                       FROM   USER
                     <select>
               5. ${}을 이용한 쿼리는 쿼리가 상수로 생성된다.
                  ex) UPDATE name SET TABLE_NAME = a WHERE ID = b;
                      -> 문장 전체가 preparedStatement가 된다.


      # Mybatis Mapper 인터페이스 : 매핑파일(ex/ board_mapper.xml)에 기재된 SQL을 호출하기 위한 인터페이스이다.
                                   매핑파일에 있는 SQL을 인터페이스로 호출한다.
                                   Mybatis 3.0부터 생겼다.
        
                                   사용방법
                                   - 반드시 인터페이스로 선언해주어야 한다.
                                   - 매핑파일(ex/board_mapper.xml)의 namespace는 패키지 포함 해당 인터페이스 이름으로 작성한다.
                                     ex) <mapper namespace="kr.co.prototype.dao.BoardDao">
                                   - SQL(쿼리)id와 인터페이스 메서드명과 동일하게 한다.


      # MapperFactoryBean : Mybatis 매퍼 인터페이스의 주입을 가능하게 하는 BeanFactory SqlSessionFactory 또는 사전 구성된 
                            SqlSessionTemplate을 사용하여 설정할 수 있다.
                            이 팩토리는 구체적인 클래스가 아닌 인터페이스만 주입 할 수 있다.


      # @Mapper 어노테이션 : 해당 interface를 마이바티스 매퍼로 등록하겠다는 뜻이다.
        - 적용방법 : 1. applicationContext 수정
                       - 기존 sqlSessionFactory 수정
                         ex) <bean id="sqlSessionFactory" class="org.mybatis.spring.SqlSessionFactoryBean">
                               <property name="dataSource" ref="dataSource" />
                               <property name="mapperLocations">
                                  <array>
                                    <value>classpath:mapper/main_mapper.xml</value>
                                    <value>classpath:mapper/board_mapper.xml</value>
                                    <value>classpath:mapper/file_mapper.xml</value>
                                    <value>classpath:mapper/member_mapper.xml</value>
                                  </array>
                               </property>
                            </bean>
                            -> 기존의 <property name="configLocation" value="classpath:mybatis-config.xml" /> 삭제하고
                               <property name="mapperLocations">
                                  <array>
                                  <value>classpath:mapper/main_mapper.xml</value>
                                  <value>classpath:mapper/board_mapper.xml</value>
                                  <value>classpath:mapper/file_mapper.xml</value>
                                  <value>classpath:mapper/member_mapper.xml</value>
                                  </array>
                               </property>
                               를 추가한다.
       
                       - MapperFactoryBean을 추가한다.
                         <bean id="baseMapper" class="org.mybatis.spring.mapper.MapperFactoryBean" abstract="true" lazy-       
                          init="true">
                            <property name="sqlSessionFactory" ref="sqlSessionFactory" />
                         </bean>
                         -> *lazy-init : true, false, default 세 가지의 옵션을 가진다.
                                         default 는 spring 의 기본 동작에 맞게 bean 을 생성한다.
                                         기본 동작은 false이고, true 로 설정할 경우 나중에 Bean을 생성(초기화)하게 된다.
       
                         <bean id="oneMapper" parent="baseMapper">
                            <property name="mapperInterface" value="my.package.MyMapperInterface" />
                         </bean>
       
                         <bean id="anotherMapper" parent="baseMapper"> 
                            <property name="mapperInterface" value="my.package.MyAnotherMapperInterface" />
                         </bean>
                         -> baseMapper는 고정이다.
                            baseMapper를 부모로 가지는 bean에는 id에 @Mapper 어노테이션을 쓸 Dao명을 적는다.
                            property의 value값에는 @Mapper 어노테이션을 쓸 Dao명의 주소값을 적는다.
                            ex) <bean id="baseMapper" class="org.mybatis.spring.mapper.MapperFactoryBean" abstract="true"        
                                 lazy-init="true">
                                  <property name="sqlSessionFactory" ref="sqlSessionFactory" />
                                </bean> 
       
                                <bean id="boardDao" parent="baseMapper">
                                  <property name="mapperInterface" value="kr.co.prototype.dao.BoardDao" />
                                </bean>
       
                    2. mapper.xml 파일 수정
                       - 기존의 mapper namespace를 수정한다.
                         ex) 기존 : <mapper namespace="mapper.board_mapper">
                             수정 : <mapper namespace="kr.co.prototype.dao.BoardDao">
                             -> mapper namespace에 @Mapper 어노테이션을 쓸 Dao의 주소값을 적는다.
       
                    3. Dao 수정
                       - class를 interface로 변경한다.
                         ex) 기존 : public class BoardDao {}
                             수정 : public interface BoardDao{}
       
                       - 상단의 @Repository를 삭제하고 @Mapper를 붙여준다.
                         ex) 기존 : @@Repository
                                    public class BoardDao{}
                             수정 : @Mapper
                                    public interface BoardDao{}
       
                       - 기존의 SqlSessionTemplate mybatis를 삭제한다.
       
                       - Dao의 메서드명을 mapper의 쿼리 id로 변경한다.
                       - 매개변수를 수정한다.
                         ex) 기존 : public BoardDto get(int seq, Integer boardFileSeq) {
                                      Map<String, Object> map = new HashMap<String, Object>();
                                      map.put("seq", seq);
                                      map.put("boardFileSeq", boardFileSeq);
                                      return mybatis.selectOne("mapper.board_mapper.findBoardBySeq", map);
                                    }
                             수정 : public BoardDto findBoardBySeq(@Param("seq") int seq, @Param("boardFileSeq") Integer        
                                    boardFileSeq);
                             -> 수정에서 파라미터(매개변수)가 하나인 경우 : public 반환값 쿼리명(@Param("변수명") 타입        
                                parameter);
                                ex) public void query(@Param("name")String parameter);
                                    -> public void updateFileNullBySeq(@Param("seq") int seq);
                                
                                수정에서 파라미터(매개변수)가 여러개인 경우 : public 반환값 쿼리명(@Param("변수명1") 타입        
                                parameter1, @Param("변수명2") 타입 parameter2);
                                ex) public void query(@Param("name1"} String parameter1, @Param("name2") String        
                                    parameter2);
                                    -> public BoardDto findBoardBySeq(@Param("seq") int seq, @Param("boardFileSeq") 
                                       Integer boardFileSeq);

                                수정에서 파라미터(매개변수)가 객체인 경우 : public 반환값 쿼리명(객체 객체명)
                                ex) public void query(Object object)
                                    -> public void saveBoard(BoardVo boardVo);


      # 동적 SQL(Dynamic SQL)
      1. if : where의 일부로 포함될 수 있다.
         ex) <select id="findActiveBlogWithTitleLike" resultType="Blog">
               SELECT
                  *
               FROM
                  BLOG 
               WHERE
                  state = ‘ACTIVE’ 
               <if test="title != null">
                  AND title like #{title}
               </if>
            </select>
            -> title이 null이 아닐 경우에만 title과 비슷한 데이터(title like #{title})를 찾는다.
      
            <select id="findActiveBlogLike" resultType="Blog">
               SELECT
                  *
               FROM
                  BLOG
               WHERE
                  state = ‘ACTIVE’ 
               <if test="title != null">
                  AND title like #{title}
               </if>
               <if test="author != null and author.name != null">
                  AND author_name like #{author.name}
               </if>
            </select>
            -> author가 null이 아니고(and) author.name이 null이 아닐 때 author와 비슷한 데이터(author_name like #      
               {author.name})를 찾는다.
                 
      2. choose, when, otherwise : 조건을 모두 두고 적용할 한가지만 선택한다.
                                   switch 구문과 유사하다.
         ex) <select id="findActiveBlogLike" resultType="Blog">
               SELECT
                  *
               FROM
                  BLOG
               WHERE
                  state = ‘ACTIVE’
               <choose>
                  <when test="title != null">
                     AND title like #{title}
                  </when>
                  <when test="author != null and author.name != null">
                     AND author_name like #{author.name}
                  </when>
                  <otherwise>
                     AND featured = 1
                  </otherwise>
               </choose>
            </select>
            -> when test : title이 title이면 title과 비슷한 데이터(title like #{title})를 찾는다.
               when test : author null이 아니고(and) author.name이 null이 아닐 때 author와 비슷한 데이터(author_name like #      
                           {author.name})를 찾는다.
               <otherwise> : when test 조건에 다 충족하지 않으면 featured = 1이다.
      
      3. where : 태그에 의해 값이 리턴될 때만 where절을 넣는다.
                 AND나 OR로 시작을 하면 AND나 OR를 제거한다.
         ex) <select id="findActiveBlogLike" resultType="Blog">
               SELECT
                  *
               FROM
                  BLOG 
               WHERE 
               <if test="state != null">
                  state = #{state}
               </if> 
               <if test="title != null">
                  AND title like #{title}
               </if>
               <if test="author != null and author.name != null">
                  AND author_name like #{author.name}
               </if>
            </select>
            -> 어떤 조건도 만족하지 않으면 SELECT * FROM BLOG WHERE 이라는 SQL문이 만들어진다.(오류)
               두번째 조건에만 해당된다면 SELECT * FROM BLOG WHERE AND title like ‘someTitle’ 이라는 SQL문이 만들어진다.(오류)
            --------------------------------------------------------------------------------------------------------------
            <select id="findActiveBlogLike" resultType="Blog">
               SELECT
                  *
               FROM
                  BLOG 
               <where> 
                  <if test="state != null">
                        state = #{state}
                  </if> 
                  <if test="title != null">
                     AND title like #{title}
                  </if>
                  <if test="author != null and author.name != null">
                     AND author_name like #{author.name}
                  </if>
               </where>
            </select>
            -> where만 적히거나, where절 다음에 and나 or가 오는 문제는 <where></where>로 해결할 수 있다.
      
      4. trim : where 엘리먼트가 생각한대로 작동하지 않는다면 trim엘리먼트를 사용자 정의할 수 있다.
         ex) <trim prefix="WHERE" prefixOverrides="AND | OR">
               ...
             </trim>
             -> where엘리먼트에 대한 trim 기능과 동일하다.
                override 속성은 오버라이드하는 텍스트의 목록을 제한한다.
                결과는 override 속성에 명시된 것들을 지우고 with 속성에 명시된 것을 추가한다.
      
      5. set : update 구문의 유사한 경우이다.
               set 엘리먼트는 update 하고자 하는 칼럼을 동적으로 포함시키기 위해 사용될 수 있다.
         ex) <update id="updateAuthorIfNecessary">
                 update Author
                   <set>
                     <if test="username != null">username=#{username},</if>
                     <if test="password != null">password=#{password},</if>
                     <if test="email != null">email=#{email},</if>
                     <if test="bio != null">bio=#{bio}</if>
                   </set>
                 where
                   id=#{id}
               </update>
               ->  set 엘리먼트는 동적으로 SET 키워드를 붙히고 필요없는 콤마를 제거한다.
         
               <trim prefix="SET" suffixOverrides=",">
               ...
               </trim>
               -> trim엘리먼트를 이용해 SET엘리먼트의 필요없는 콤마를 제거한다.
      
      6. foreach : 동적 SQL문에서 collection에 공통적으로 필요한 값을 반복처리를 한다.
         ex) <select id="selectPostIn" resultType="domain.blog.Post">
               SELECT
                  *
               FROM
                  POST P
               WHERE
                  ID
               in
                  <foreach item="item" index="index" collection="list"
                     open="(" separator="," close=")">
                     #{item}
                  </foreach>
             </select>
             -> foreach엘리먼트 내부에서 사용할 수 있는 item, index두가지 변수를 선언한다.
                foreach엘리먼트는 열고 닫는 문자열로 명시할 수 있다.
                foreach엘리먼트는 반복간에 구분자(',')도 추가할 수 있다.
      
                컬렉션 파라미터로 Map이나 배열객체와 더불어 List, Set등과 같은 반복가능한 객체를 전달할 수 있다.
                반복가능하거나 배열을 사용할때 index값은 현재 몇번째 반복인지를 나타내고 value항목은 반복과정에서 가져오는 요소를       
                나타낸다.
                Map을 사용할때 index는 key객체가 되고 항목은 value객체가 된다.
      
      7. bind : 변수를 만든 뒤 컨텍스트에 바인딩한다.
         ex) <select id="selectBlogsLike" resultType="Blog">
               <bind name="pattern" value="'%' + _parameter.getTitle() + '%'" />
               SELECT
                  *
               FROM
                  BLOG
               WHERE
                  title LIKE #{pattern}
             </select>
             -> parttern이라는 변수를 만들고 title LIKE #{pattern}에서 #{pattern}에 값을 바인딩한다(넣는다).
      
      8. Multi-db vendor support : 데이터베이스도 동적으로 데이터베이스가 서로 다른 구문을 사용할 수 있다.
         ex) <insert id="insert">
               <selectKey keyProperty="id" resultType="int" order="BEFORE">
                  <if test="_databaseId == 'oracle'">
                  select seq_users.nextval from dual
                  </if>
                  <if test="_databaseId == 'db2'">
                  select nextval for seq_users from sysibm.sysdummy1"
                  </if>
               </selectKey>
               insert into users values (#{id}, #{name})
            </insert>
            -> _databaseId가 'oracle'이면 select seq_users.nextval from dual
               _databaseId가 'db2'이면 select nextval for seq_users from sysibm.sysdummy1"
      
               insert into users values (#{id}, #{name})의 users 값을 미리 구한다.
      
      9. Pluggable Scripting Languages For Dynamic SQL : Mybatis 3.2부터는 플러그인 형태로 스크립트 언어를 사용할 수 있다.
                                                         언어별 드라이버를 추가하고 동적SQL쿼리를 작성할 때 그 언어를 사용할 수       
                                                         있다.
                                                         xml과 raw 두개의 내장된 언어가 있다.
       
                                                         xml : 언어는 설정하지 않을때 기본으로 사용하는 값이다.
                                                               xml을 사용하면 이전에 다룬 모든 동적태그를 실행할 수 있다.
                                                         raw : 언어는 사실 기능이 조금 부족하다.
                                                               raw설정을 사용하면 Mybatis는 파라미터를 치환해서 데이터베이스 드      
                                                               라이버에 구문을 전달한다.
                                                               raw 언어는 xml 언어보다 조금더 빠르다.
                                                   
         ex) <select id="selectBlog" lang="raw">
               SELECT * FROM BLOG
             </select>
             -> lang 속성을 추가해서 구문에서 사용할 언어를 명시할 수 있다.
      
             public interface Mapper {
               @Lang(RawLanguageDriver.class)
               @Select("SELECT * FROM BLOG")
               List<Blog> selectBlog();
             }
             -> Mapper interface를 사용하는 경우 @Lang 어노테이션을 사용한다.
      
             public interface LanguageDriver {
               ParameterHandler createParameterHandler(MappedStatement mappedStatement, Object parameterObject, BoundSql       
               boundSql);
               SqlSource createSqlSource(Configuration configuration, XNode script, Class<?> parameterType);
               SqlSource createSqlSource(Configuration configuration, String script, Class<?> parameterType);
             }
             -> 인터페이스를 구현하여 자신만의 드라이버를 구현할 수 있다.
      
          
      
      * Mybatis 레퍼런스(한글) : http://www.mybatis.org/mybatis-3/ko/index.html