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
conifer419@naver.com