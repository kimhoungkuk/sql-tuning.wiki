## DATA ACCESS 효율 향상
> 테이블 인덱스 확인 쿼리

```
SELECT A.TABLE_NAME,A.INDEX_NAME, COLUMN_NAME, COLUMN_POSITION
FROM USER_INDEXES A, USER_IND_COLUMNS B
WHERE A.INDEX_NAME = B.INDEX_NAME
AND A.TABLE_NAME IN ('EMPS','DEPTS');
```

> T1 테스트 테이블 생성 쿼리

```
DROP TABLE T1 PURGE;

--T1 테이블 생성
CREATE TABLE T1 ( CUSTID   NUMBER,
  		  CUSTNAME VARCHAR2(50) ) ;

-- 데이터 생성 
BEGIN
      FOR I IN 1 .. 100000
      LOOP
          IF (MOD(I,5)=0)
         	 THEN INSERT INTO T1 VALUES (I, 'A') ;
          END IF;
          IF (MOD(I,5)=1)
          	 THEN INSERT INTO T1 VALUES (I, 'B') ;
          END IF;
          IF (MOD(I,5)=2)
            THEN INSERT INTO T1 VALUES (I, 'C') ;
          END IF;
          IF (MOD(I,5)=3)
            THEN INSERT INTO T1 VALUES (I, 'D') ;
          END IF;
          IF (MOD(I,5)=4)
            THEN INSERT INTO T1 VALUES (I, 'E') ;
          END IF;
      END LOOP;
      COMMIT ;
END;
/

-- 인덱스 생성 및 통계정보 수집
CREATE INDEX IDX01_T1_CUSTID ON T1(CUSTNAME , CUSTID);

BEGIN
    dbms_stats.gather_table_stats(OWNNAME=>'SCOTT',
                                  TABNAME=>'T1',
                                  ESTIMATE_PERCENT=>99,
                                  METHOD_OPT=>'FOR ALL INDEXED COLUMNS',
                                  GRANULARITY=>'ALL',
                                  CASCADE=>TRUE,
                                  NO_INVALIDATE=>FALSE) ;
END;
/
```

> 트레이스 파일 내용 확인

```
select * from v$diag_info;
```

> 바른 인덱스 예제

```
CREATE INDEX INDEX_ORD_DEPT_NO ON ORDERS(ORDER_NO, ORD_DEPT_NO);

SELECT MAX(ORDER_NO) ORDER_NO FROM ORDERS WHERE ORD_DEPT_NO = 12;
```

```
CREATE INDEX ORDERS_CUST_IDX2 ON ORDERS (CUST_ID,ORD_DATE);

SELECT /* USE_HASH(A,B) INDEX (A.ORDERS_CUST_IDX2) */ *
FROM ORDERS A, PRODUCTS B
WHERE A.PROD_ID = B.PROD_ID
AND B.CATEGORY_CD = '과자'
AND A.DEV_DATE LIKE '2009%'
AND A.CUST_ID = '1000101'
AND A.ORD_DEPT_NO = 15
AND A.ORD_DATE >= TO_DATE('20090420','YYYYMMDD')
AND A.ORD_DATE <= TO_DATE('20090425','YYYYMMDD')
ORDER BY A.ORD_DATE, A.CUST_ID;
```

```
CREATE INDEX ORDERS_CUST_IDX ON ORDERS(CUST_ID);
- 이유 : 쿼리 실행시 옵티마이저에서  A.CUST_ID LIKE '100004%' 도 인지하기에  A.CUST_ID LIKE '100004%' 의 데이터 양이
적으므로 인덱스를 잡아줌

SELECT A.* , B.*
FROM ORDERS A, CUSTOMER B
WHERE A.CUST_ID = B.CUST_ID
AND A.ORD_EMP_NO = '101'
AND B.CUST_ID LIKE '100004%'
```
> 테이블 조인 선행 테이블 조건 테스트

```
SELECT *
FROM EMPS E, DEPTS D
WHERE E.DEPT_NO = D.DEPT_NO
AND E.DEPT_NO = 13
-- D.DEPTS 의 DEPT_NO가 PK 로 잡혀있기 때문에 DEPTS 테이블이 드라이빙 테이블로 잡힘

SELECT /*+ ORDERED USE_NL(E D) */ *
FROM EMPS E, DEPTS D
WHERE E.DEPT_NO = D.DEPT_NO
AND E.DEPT_NO = 13


SELECT /*+ LEADING(E) USE_NL(E D) */ *
FROM EMPS E, DEPTS D
WHERE E.DEPT_NO = D.DEPT_NO
AND E.DEPT_NO = 13
```
> 강사님 이메일 주소 : conifer419@naver.com

> SORT MERGE JOIN ( 데이터의 양을 보고 옵티마이저가 판단해서 JOIN 방식 실행 )

```
-- 힌트로 SORT MERGE JOIN 유로 ( 힌트 없으면 HASH JOIN 실행 )
SQL> SELECT /*+ USE_MERGE(D E) */ D.DNAME, E.EMPNO, E.ENAME, E.HIREDATE, E.SAL FROM DEPT D, EMP E WHERE D.DEPTNO = E.DEPTNO AND D.DEPTNO >= 20 AND E.SAL >= 1500;

DNAME                             EMPNO ENAME                HIREDATE        SAL
---------------------------- ---------- -------------------- -------- ----------
RESEARCH                           7566 JONES                81/04/02       2975
RESEARCH                           7788 SCOTT                82/12/09       3000
RESEARCH                           7902 FORD                 81/12/03       3000
SALES                              7844 TURNER               81/09/08       1500
SALES                              7499 ALLEN                81/02/20       1600
SALES                              7698 BLAKE                81/05/01       2850

6 rows selected.


Execution Plan
----------------------------------------------------------
Plan hash value: 577819304

----------------------------------------------------------------------------------------
| Id  | Operation                    | Name    | Rows  | Bytes | Cost (%CPU)| Time     |
----------------------------------------------------------------------------------------
|   0 | SELECT STATEMENT             |         |    10 |   380 |     5  (20)| 00:00:01 |
|   1 |  MERGE JOIN                  |         |    10 |   380 |     5  (20)| 00:00:01 |
|   2 |   TABLE ACCESS BY INDEX ROWID| DEPT    |     4 |    52 |     2   (0)| 00:00:01 |
|*  3 |    INDEX RANGE SCAN          | PK_DEPT |     4 |       |     1   (0)| 00:00:01 |
|*  4 |   SORT JOIN                  |         |    11 |   275 |     3  (34)| 00:00:01 |
|*  5 |    TABLE ACCESS FULL         | EMP     |    11 |   275 |     2   (0)| 00:00:01 |
----------------------------------------------------------------------------------------

Predicate Information (identified by operation id):
---------------------------------------------------

   3 - access("D"."DEPTNO">=20)
   4 - access("D"."DEPTNO"="E"."DEPTNO")
       filter("D"."DEPTNO"="E"."DEPTNO")
   5 - filter("E"."DEPTNO">=20 AND "E"."SAL">=1500)


Statistics
----------------------------------------------------------
          0  recursive calls
          0  db block gets
          6  consistent gets
          0  physical reads
          0  redo size
       1009  bytes sent via SQL*Net to client
        524  bytes received via SQL*Net from client
          2  SQL*Net roundtrips to/from client
          1  sorts (memory)
          0  sorts (disk)
          6  rows processed
```

> 각 조인 방식 성능 테스트 

```
SQL ID: dhsjq9ua52jh8 Plan Hash: 458505338

SELECT /*+ USE_NL( D E ) */ * 
FROM
 EMPS E, DEPTS D WHERE E.DEPT_NO = D.DEPT_NO AND E.DEPT_NO BETWEEN 10 AND 15
 
call     count       cpu    elapsed       disk      query    current        rows
------- ------  -------- ---------- ---------- ---------- ----------  ----------
Parse        1      0.01       0.01          0          0          0           0
Execute      1      0.00       0.00          0          0          0           0
Fetch        4      0.00       0.00          7         40          0          34
------- ------  -------- ---------- ---------- ---------- ----------  ----------
total        6      0.01       0.01          7         40          0          34

Misses in library cache during parse: 1
Optimizer mode: ALL_ROWS
Parsing user id: 52  
Number of plan statistics captured: 1

Rows (1st) Rows (avg) Rows (max)  Row Source Operation
---------- ---------- ----------  ---------------------------------------------------
        34         34         34  NESTED LOOPS  (cr=40 pr=7 pw=0 time=1259 us cost=8 size=585 card=13)
         5          5          5   TABLE ACCESS BY INDEX ROWID DEPTS (cr=7 pr=1 pw=0 time=417 us cost=2 size=57 card=3)
         5          5          5    INDEX RANGE SCAN PK_DEPTS (cr=4 pr=1 pw=0 time=394 us cost=1 size=0 card=3)(object id 21680)
        34         34         34   TABLE ACCESS FULL EMPS (cr=33 pr=6 pw=0 time=965 us cost=2 size=130 card=5)

********************************************************************************

SQL ID: fv6n131tkv9us Plan Hash: 2903603172

SELECT /*+ LEADING(E) */ * 
FROM
 EMPS E, DEPTS D WHERE E.DEPT_NO = D.DEPT_NO AND E.DEPT_NO BETWEEN 10 AND 15
 
call     count       cpu    elapsed       disk      query    current        rows
------- ------  -------- ---------- ---------- ---------- ----------  ----------
Parse        1      0.00       0.00          0          0          0           0
Execute      1      0.00       0.00          0          0          0           0
Fetch        4      0.00       0.00          0         13          0          34
------- ------  -------- ---------- ---------- ---------- ----------  ----------
total        6      0.00       0.00          0         13          0          34

Misses in library cache during parse: 1
Optimizer mode: ALL_ROWS
Parsing user id: 52  
Number of plan statistics captured: 1

Rows (1st) Rows (avg) Rows (max)  Row Source Operation
---------- ---------- ----------  ---------------------------------------------------
        34         34         34  HASH JOIN  (cr=13 pr=0 pw=0 time=335 us cost=6 size=585 card=13)
        34         34         34   TABLE ACCESS FULL EMPS (cr=6 pr=0 pw=0 time=114 us cost=3 size=910 card=35)
         5          5          5   TABLE ACCESS BY INDEX ROWID DEPTS (cr=7 pr=0 pw=0 time=51 us cost=2 size=57 card=3)
         5          5          5    INDEX RANGE SCAN PK_DEPTS (cr=4 pr=0 pw=0 time=57 us cost=1 size=0 card=3)(object id 21680)

```

```
-- SUBQUERY_T1 테이블 생성 

-- 테이블 생성
CREATE TABLE SUBQUERY_T1 AS
SELECT LEVEL AS C4, CHR(65+MOD(LEVEL,26)) AS C5, LEVEL+99999 AS C6
FROM DUAL
CONNECT BY LEVEL <= 250000 ;

-- 250,000개의 데이터를 생성 한 후 동일한 테이블 값을 6번 반복하여 복사함.

BEGIN
      FOR I IN 1..6 LOOP
           INSERT INTO SUBQUERY_T1 SELECT * FROM SUBQUERY_T1;
           COMMIT;
      END LOOP;
END;
/

-- 각 칼럼에 인덱스 생성 및 통계정보를 수집
EXEC dbms_stats.gather_table_stats(OWNNAME=>'SCOTT',TABNAME=>'SUBQUERY_T1',CASCADE=>TRUE,ESTIMATE_PERCENT=>100) ;

CREATE INDEX SUBQUERY_T1_IDX_01 ON SUBQUERY_T1 ( C4, C5 ) ;
CREATE INDEX SUBQUERY_T1_IDX_02 ON SUBQUERY_T1 ( C5 ) ;




-- SUBQUERY_T2 테이블 생성 

CREATE TABLE SUBQUERY_T2 AS
SELECT LEVEL AS C1, CHR(65+MOD(LEVEL,26)) AS C2, LEVEL+99999 AS C3, 
       CHR(65+MOD(LEVEL,26)) AS C4
  FROM DUAL
CONNECT BY LEVEL <= 500000 ;

-- 각 칼럼에 인덱스 생성 및 통계정보 수집
EXEC dbms_stats.gather_table_stats(OWNNAME=>'SCOTT',TABNAME=>'SUBQUERY_T2',CASCADE=>TRUE,ESTIMATE_PERCENT=>100) ;

CREATE INDEX SUBQUERY_T2_IDX_01 ON SUBQUERY_T2 ( C2, C1 ) ;
ALTER TABLE SUBQUERY_T2 ADD CONSTRAINT PK_SUQUERY_2 PRIMARY KEY (C1);


-- SUBQUERY_T3 테이블 생성 

CREATE TABLE SUBQUERY_T3 AS
SELECT LEVEL AS C1, CHR(65+MOD(LEVEL,26)) AS C2, LEVEL+99999 AS C3
  FROM DUAL
CONNECT BY LEVEL <= 500000 ;

-- 각 칼럼에 인덱스 생성 및 통계정보 수집
EXEC dbms_stats.gather_table_stats(OWNNAME=>'SCOTT',TABNAME=>'SUBQUERY_T3',CASCADE=>TRUE,ESTIMATE_PERCENT=>100) ;

CREATE INDEX SUBQUERY_T3_IDX_01 ON SUBQUERY_T3 ( C1, C2 ) ;
ALTER TABLE SUBQUERY_T3 ADD CONSTRAINT PK_SUQUERY_3 PRIMARY KEY (C1);
```

인라인뷰 쿼리 튜닝 예제

```
STEP1
SELECT /*+ LEADING(B A) USE_NL(B A)*/ A.PROD_ID, A.PROD_NAME, SUM(B.AMOUNT) SUM_AMT
FROM PRODUCTS A, ORDERS B
WHERE A.PROD_ID = B.PROD_ID
AND A.CATEGORY_CD = '음료수'
AND B.DEV_DATE = '20090109'
GROUP BY A.PROD_ID, A.PROD_NAME;

STEP2
SELECT /*+ LEADING(B A) USE_NL(B A)*/ A.PROD_ID, A.PROD_NAME, SUM_AMT
FROM PRODUCTS A, 
(
  SELECT 
	PROD_ID ,
        SUM(AMOUNT) SUM_AMT
  FROM 
    ORDERS 
  WHERE DEV_DATE = '20090109'
  GROUP BY PROD_ID
) B
WHERE A.PROD_ID = B.PROD_ID
AND A.CATEGORY_CD = '음료수';

STEP3
SELECT A.PROD_ID, A.PROD_NAME, SUM_AMT
FROM PRODUCTS A, 
(
  SELECT /*+ NO_MERGE*/ 
	PROD_ID ,
        SUM(AMOUNT) SUM_AMT
  FROM 
    ORDERS 
  WHERE DEV_DATE = '20090109'
  GROUP BY PROD_ID
) B
WHERE A.CATEGORY_CD = '음료수'
AND A.PROD_ID = B.PROD_ID;
```

> 스칼라 서브쿼리 테스트용 테이블 생성 쿼리

```
-- SCALAR_T1 테이블 생성 
CREATE TABLE SCALAR_T1
AS
SELECT LEVEL AS C1, CHR(65+MOD(LEVEL,26)) AS C2, LEVEL+99999 AS C3
  FROM DUAL
CONNECT BY LEVEL <= 500000 ;


-- 각 칼럼에 인덱스 생성 및 통계정보 수집

CREATE INDEX SCALAR_T1_IDX_01 ON SCALAR_T1 ( C1 ) ;

EXEC dbms_stats.gather_table_stats(OWNNAME=>'SCOTT',TABNAME=>'SCALAR_T1',CASCADE=>TRUE,ESTIMATE_PERCENT=>100) ;


-- SCALAR_T2 테이블 생성 
CREATE TABLE SCALAR_T2
AS
SELECT LEVEL AS C1, CHR(65+MOD(LEVEL,26)) AS C2, DECODE(MOD(LEVEL,10),0,NULL,MOD(LEVEL,10)) AS C3
  FROM DUAL
CONNECT BY LEVEL <= 500000 ;

-- 각 칼럼에 인덱스 생성 및 통계정보 수집

CREATE INDEX SCALAR_T2_IDX_01 ON SCALAR_T2 ( C1 ) ;

EXEC dbms_stats.gather_table_stats(OWNNAME=>'SCOTT',TABNAME=>'SCALAR_T2',CASCADE=>TRUE,ESTIMATE_PERCENT=>100) ;




-- SCALAR_T3 테이블 생성 

CREATE TABLE SCALAR_T3
AS
SELECT LEVEL AS C1, CHR(65+MOD(LEVEL,26)) AS C2, DECODE(MOD(LEVEL,100),0,NULL,MOD(LEVEL,100)) AS C3
  FROM DUAL
CONNECT BY LEVEL <= 500000 ;


-- 각 칼럼에 인덱스 생성 및 통계정보 수집

CREATE INDEX SCALAR_T3_IDX_01 ON SCALAR_T3 ( C1 ) ;

EXEC dbms_stats.gather_table_stats(OWNNAME=>'SCOTT',TABNAME=>'SCALAR_T3',CASCADE=>TRUE,ESTIMATE_PERCENT=>100) ;
```

> FUNCTION 성능 테스트 위한 테스트 자료 생성 쿼리

```
-- FUNCTION_TABLE 테이블 생성 

 CREATE TABLE FUNCTION_TABLE AS
  SELECT LEVEL C1, 
         MOD(LEVEL, 2)  C2,
         CHR(65+MOD(LEVEL,26)) C3,
         MOD(LEVEL, 3) +1 C4
    FROM DUAL 
CONNECT BY LEVEL <= 100000;

-- 각 칼럼에 인덱스 생성 및 통계정보 수집

CREATE UNIQUE INDEX IDX_FUNCTION_TABLE_C1 ON FUNCTION_TABLE(C1);
CREATE INDEX IDX_FUNCTION_TABLE ON FUNCTION_TABLE(C2,C3);
CREATE INDEX IDX_FUNCTION_TABLE_C4 ON FUNCTION_TABLE(C4);

EXEC dbms_stats.gather_table_stats(OWNNAME=>'SCOTT',TABNAME=>'FUNCTION_TABLE',CASCADE=>TRUE,ESTIMATE_PERCENT=>100)  ;


-- 칼럼 C1에 대한 코드성 테이블 생성 및 인덱스 생성]
-- C1_CODE_NM 테이블 생성 


CREATE TABLE C1_CODE_NM AS
SELECT LEVEL C1,
       LEVEL||'C2 CODE VALUE' C2,
       CHR(65+MOD(LEVEL,20)) C3,
       MOD(LEVEL,5) C4
FROM DUAL
CONNECT BY LEVEL <= 100000;

-- 인덱스 생성 및 통계정보 수집
CREATE UNIQUE INDEX IDX_C1_CODE_NM ON C1_CODE_NM(C1);

EXEC dbms_stats.gather_table_stats(OWNNAME=>'SCOTT',TABNAME=>'C1_CODE_NM',CASCADE=>TRUE,ESTIMATE_PERCENT=>100)  ;


--[칼럼 C2에 대한 코드성 테이블 생성 및 인덱스 생성]
--C2_CODE_NM 테이블 생성 

CREATE TABLE C2_CODE_NM AS
SELECT MOD(LEVEL, 3) C1,
        CHR(65+MOD(LEVEL,3)) C2
FROM DUAL
CONNECT BY LEVEL <= 3;

-- 인덱스 생성 및 통계정보 수집
CREATE UNIQUE INDEX IDX_C2_CODE_NM ON C2_CODE_NM(C1);

EXEC dbms_stats.gather_table_stats(OWNNAME=>'SCOTT',TABNAME=>'C2_CODE_NM',CASCADE=>TRUE,ESTIMATE_PERCENT=>100)  ;


-- FUNCTION 생성 ]

CREATE OR REPLACE FUNCTION FN_C1_CODENM(P_CODE NUMBER) 
 RETURN VARCHAR2 IS
                    V_P_CODE_NM VARCHAR2(100);
BEGIN
      SELECT C2 INTO V_P_CODE_NM 
        FROM C1_CODE_NM
       WHERE C1 = P_CODE;
      RETURN V_P_CODE_NM;
END;
/


--■ 칼럼 C2 값에 대한 코드명을 가져오는 FUNCTION 생성

CREATE OR REPLACE FUNCTION FN_C2_CODENM(P_CODE NUMBER) 
  RETURN VARCHAR2 IS
                     V_P_CODE_NM VARCHAR2(100);
BEGIN
      SELECT C2 INTO V_P_CODE_NM
        FROM C2_CODE_NM
       WHERE C1 = P_CODE;
      RETURN V_P_CODE_NM;
END;
/
```

