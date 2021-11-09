SELECT * FROM (SELECT 
 D.DEPT_NM AS 분원, D.DEPT_SEQ as 분원코드
,(SELECT KOR_CODE_NAME FROM GT_CODE WHERE COMMON_CODE = D.GT_DEPT_OPR_TYPE) AS 분영운영형태
, UU.USER_NM AS 이름
, UU.USER_ID AS 아이디
, UU.USER_SEQ AS 회원코드
, UU.SCHOOL_NM AS 학교
, (SELECT KOR_CODE_NAME FROM GT_CODE WHERE COMMON_CODE = UU.GT_GRADE) AS 학년
, UU.PHONE_MAIN AS 전화번호
, CASE WHEN NVL(DECODE(PU.USER_SEQ, NULL, UU.SEND_TEL_FL, PU.SEND_TEL_FL), 0) = 1 THEN 'V' ELSE ' ' END AS 문자허용
, UU.ADDR1 || ' ' || UU.ADDR2 AS 주소
, TO_CHAR(UU.REG_TS, 'YYYYMMDD') AS 등록일
, TO_CHAR(UU.LAST_LOGIN_TS, 'YYYYMMDD') AS 최종로그인
		  FROM TB_US_USER UU
		  	 , TB_US_USER PU
		     , TB_DEPT_USER DU
		     , TB_DEPT D
		 WHERE UU.USE_YN = 1
		   AND UU.USER_SEQ = DU.USER_SEQ
		   AND UU.PARENT_USER_SEQ = PU.USER_SEQ (+)
	       AND PU.USE_YN (+) = 1 
	       AND PU.GT_USER_TYPE (+) = 'US6002'
		   AND DU.USE_YN = 1
		   AND DU.DEPT_SEQ = D.DEPT_SEQ
		   AND D.USE_YN = 1
		   /* 분원 선택 */
--		   AND D.DEPT_SEQ = #{deptSeq}
		   AND NOT EXISTS -- 해당 분원 재원생 제외
		       (SELECT *
		          FROM TB_CLS_USER CU1
		             , TB_CLS_MST CM1
		         WHERE CU1.CLS_SEQ = CM1.CLS_SEQ
		           AND CU1.USER_SEQ = UU.USER_SEQ
		           AND CM1.DEPT_SEQ = D.DEPT_SEQ
		           AND -- 현재 및 미래 반
		               (
		                       TO_CHAR(SYSDATE, 'YYYYMMDD') BETWEEN CM1.START_DT AND CM1.END_DT OR CM1.START_DT > TO_CHAR(SYSDATE, 'YYYYMMDD')
		               )
		           AND CM1.END_DT >= CM1.START_DT
		           AND -- 현재 및 미래 학생 배정
		               (
		                       TO_CHAR(SYSDATE, 'YYYYMMDD') BETWEEN CU1.START_DT AND CU1.END_DT OR CU1.START_DT > TO_CHAR(SYSDATE, 'YYYYMMDD')
		               )
		           AND CU1.END_DT >= CU1.START_DT
		       )
		   AND NOT EXISTS
			        (SELECT *
			          FROM TB_CLS_USER CU1
			             , TB_CLS_MST CM1
			         WHERE CU1.USER_SEQ = UU.USER_SEQ
			           AND CU1.CLS_SEQ = CM1.CLS_SEQ
			           AND -- 현재 및 미래 반
			               (
			                       TO_CHAR(SYSDATE, 'YYYYMMDD') BETWEEN CM1.START_DT AND CM1.END_DT OR CM1.START_DT > TO_CHAR(SYSDATE, 'YYYYMMDD')
			               )
			           AND CM1.END_DT >= CM1.START_DT
			           AND -- 현재 및 미래 학생 배정
			               (
			                       TO_CHAR(SYSDATE, 'YYYYMMDD') BETWEEN CU1.START_DT AND CU1.END_DT OR CU1.START_DT > TO_CHAR(SYSDATE, 'YYYYMMDD')
			               )
			           AND CU1.END_DT >= CU1.START_DT
			           AND 2 > ROWNUM
			       )
--AND (UU.GT_GRADE LIKE 'GD4010' OR UU.GT_GRADE LIKE 'GD3009')  -- 학년
AND PU.SLEEP_FL = '0'
AND UU.SLEEP_FL = '0'
AND TO_CHAR(UU.LAST_LOGIN_TS, 'YYYYMMDD') > '20200631' -- 최종로그인
AND D.GT_DEPT_TYPE = 'DP3001' -- 분원운영형태
AND D.GT_DEPT_OPR_TYPE IN ('DP4001','DP4002','DP4003')) -- 분원운영형태
GROUP BY 
분원, 분원코드, 분영운영형태, 이름, 아이디, 회원코드, 학교, 학년, 전화번호, 문자허용, 주소, 등록일, 최종로그인
;


SELECT * FROM GT_CODE WHERE GROUP_CODE LIKE 'DP3%'; -- 분원교과구분
SELECT * FROM GT_CODE WHERE GROUP_CODE LIKE 'DP4%'; -- 분원운영형태
SELECT * FROM GT_CODE WHERE GROUP_CODE LIKE 'GD%'; -- 학년
