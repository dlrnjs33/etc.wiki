### PostgreSQL


      # 기본
        http://brownbears.tistory.com/162
        https://moogii.tistory.com/entry/postgresql-alter-table-for-column


      # 시퀀스 정보
        select n.nspname as sequence_schema, 
        c.relname as sequence_name, 
             u.usename as owner 
        from pg_class c 
            join pg_namespace n on n.oid = c.relnamespace 
            join pg_user u on u.usesysid = c.relowner 
        where c.relkind = 'S' 
            and u.usename = current_user; 
        

      # foreign key 확인
        http://brownbears.tistory.com/360

        SELECT
            tc.table_schema, 
            tc.constraint_name, 
            tc.table_name, 
            kcu.column_name, 
            ccu.table_schema AS foreign_table_schema,
            ccu.table_name AS foreign_table_name,
            ccu.column_name AS foreign_column_name 
        FROM 
            information_schema.table_constraints AS tc 
            JOIN information_schema.key_column_usage AS kcu
              ON tc.constraint_name = kcu.constraint_name
              AND tc.table_schema = kcu.table_schema
            JOIN information_schema.constraint_column_usage AS ccu
              ON ccu.constraint_name = tc.constraint_name
              AND ccu.table_schema = tc.table_schema
        WHERE constraint_type = 'FOREIGN KEY' AND tc.table_name='board_file';
        

      # AUTO_INCREMENT
        -- SEQUENCE 생성
        CREATE SEQUENCE foo_id_seq
        INCREMENT 1
        MINVALUE 1
        START 1
         
        -- foo TABLE 생성하고  id의 기본값을
        -- 증가값으로 설정
        CREATE TABLE foo
        (
            id int NOT NULL DEFAULT nextval('foo_id_seq'),
            state varchar(8),
            CONSTRAINT pk_foo_id PRIMARY KEY (id)
        )
        
        or 컬럼이름 SERIAL NOT NULL PRIMARY KEY
  
       
      # 기존 테이블에 컬럼명 추가하기
        : ALTER TABLE 테이블명 ADD 추가할컬럼명 데이터형식;
          ex) ALTER TABLE board ADD update_date DATE;


      # 기존 테이블에 컬럼 삭제하기
        : ALTER TABLE 테이블명 DROP 삭제할컬럼명;
          ex) ALTER TABLE TB_member DROP update_date;


      # 기존 테이블의 컬럼명 변경
        : ALTER TABLE 테이블명 RENAME COLUMN 기존컬럼명 TO 변경할컬럼명;
          ex) ALTER TABLE board RENAME COLUMN boardid TO board_seq;


      # 기존 테이블명 변경
        : ALTER TABLE 테이블명 rename TO 변경할 테이블명;
          ex) ALTER TABLE board rename TO TB_board;


      # 기존 테이블의 한 컬럼에 unique 키 설정
        : ALTER TABLE 테이블명 ADD CONSTRAINT constraint명 UNIQUE (해당컬럼);
          ex) ALTER TABLE TB_member ADD CONSTRAINT unique_uid UNIQUE (uid);


      # 사용가능한 EXTENSION 확인하기
        : select * from pg_available_extensions
          select * from pg_available_extension_versions


      # 기존 테이블에서 외래키 삭제
        : ALTER TABLE child_table DROP CONSTRAINT constraint_fkey;
          ex) ALTER TABLE tb_board_file DROP CONSTRAINT board_file_file_board_id_fkey;


       # 기존 테이블에서 외래키 추가
        : ALTER TABLE child_table ADD CONSTRAINT constraint_name FOREIGN KEY (자식테이블 컬럼) REFERENCES parent_table (부모 
          테이블 컬럼(PK키));
          ex) ALTER TABLE tb_board ADD CONSTRAINT tb_board_tb_file_file_seq_fk FOREIGN KEY (board_file_seq) REFERENCES 
              tb_file (file_seq);


       # 참조하는 쪽이 자식이고 참조 당하는 쪽이 부모 테이블이다.
         자식테이블 쪽에 부모의 PK 값을 저장할 컬럼이 있다.
         자식테이블의 한 컬럼이 부모테이블의 PK을 참조한다.
         참조키에서 참조하는 기본키는 부모키라고 한다.
         부모키가 있는 테이블을 부모 테이블이라고 한다.
         ex) TB_board의 board_file_seq는 참조키,
             TB_file의 seq(file_seq)는 부모키,
             seq(file_seq)라는 부모키가 있는 TB_file은 부모테이블