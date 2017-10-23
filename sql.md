# 自己总结的sql

http://www.cnblogs.com/lumnm/archive/2012/08/31/2666155.html
存储过程定时执行

select sum(bytes)/1024/1024 "表大小(M)" from user_segments where segment_name='D_TOLL_BASE_RESULT_201510';

查看全部表大小
select segment_name, bytes/1024/1024
from user_segments
where segment_type = 'TABLE'  and segment_name='D_NGN_BASE_RESULT_201603';
----and segment_name like '%201601%';



http://book.51cto.com/art/201306/397279.htm
在SQL*Plus里执行代码块

SELECT 'Waiting' AS "STATUS", --等待资源的会话
       A.SID,
       A.SERIAL#,
       A.STATUS AS "SESSION_STATUS",
       A.LAST_CALL_ET AS "Seconds", --等待持续的时间
       C.OWNER || '.' || C.OBJECT_NAME AS "OBJECT",
       A.USERNAME,
       A.MACHINE,
       A.OSUSER,
       A.PROGRAM
FROM SYS.V_$SESSION A, DBA_OBJECTS C, SYS.V_$LOCKED_OBJECT D
WHERE A.USERNAME IS NOT NULL
AND A.LAST_CALL_ET > 1
AND A.LOCKWAIT IS NOT NULL
AND D.SESSION_ID(+) = A.SID
AND C.OBJECT_ID = D.OBJECT_ID
UNION
SELECT 'Locking' AS "STATUS", --锁住资源的会话
       A.SID,
       A.SERIAL#,
       A.STATUS AS "SESSION_STATUS",
       A.LAST_CALL_ET AS "Seconds", --加锁持续的时间
       C.OWNER || '.' || C.OBJECT_NAME AS "OBJECT", --被锁住
       A.USERNAME,
       A.MACHINE,
       A.OSUSER,
       A.PROGRAM
FROM SYS.V_$SESSION A, DBA_OBJECTS C, SYS.V_$LOCKED_OBJECT D
WHERE A.USERNAME IS NOT NULL
AND A.LAST_CALL_ET > 1
AND A.LOCKWAIT IS NULL
AND D.SESSION_ID(+) = A.SID
AND C.OBJECT_ID = D.OBJECT_ID
ORDER BY STATUS, SID, SERIAL#, OBJECT;


解决sqlplus 显示不全sum 数值问题
col x format 999999999999999999999999;
select sum(a.fees) as x from d_Znw_Month_Result_201507 a ;

sql语法:http://www.w3school.com.cn/sql/sql_alter.asp


-------重复记录查询
select sum(a.counts),sum(a.seconds) from d_issf_base_result_201510 a where (a.callee_zone,a.counts,a.seconds,a.filetime) in
(select b.callee_zone,b.counts,b.seconds,a.filetime from d_issf_base_result_201510 b
group by b.callee_zone,b.counts,b.seconds,a.filetime  having count(*) > 1)
select sum(a.counts),sum(a.seconds) from d_issf_base_result_201510 a;
148454557	22306896446

140365031  20979963253






对于一些项目来说，不能使用plsqldev直接连上数据库，而只能通过telnet、ssh等方式登上终端，再在终端上运行sqlplus来查询。有时查询出来的数据太多，一个屏幕装不下，或者需要对查出来的数据作进一步整理、统计，这时就需要把查询结果导出成一个文件。
使用sqlplus的spool功能也能做到，但比较复杂。经过我几次总结，并结合网上的实例，整理出一个方便的方法，帖上来与大家分享一下。
1.新建一个expqry.sh的shell，写下如下语句：
#!/bin/bash
sqlplus -s user/pass@db << EOFa
set pagesize 0 linesize 2000 feedback off tab off colsep |
@somesql.sql
disconnect;
quit;
EOFa
 
配置expqry.sh，设置数据库的用户名user，密码pass，数据库db；
本例中将字段分隔符设为“｜”，如果不喜欢，想用默认的TAB的话，可以将第三行改为
set pagesize 0 linesize 2000 feedback off tab off
2.新建一个sql文件somesql.sql，写上一些sql语句；
3.expqry.sh和somesql.sql放到同一目录下；
4.执行expqry.sh > outfile，就可将查询结果导出到outfile了。

用spool+unix shell生成文本文件
http://blog.csdn.net/s_sword/article/details/581140




有一个表名为tb，字段段名为name，数据类型nchar(20)。

1、假设字段数据为空，则不管改为什么字段类型，可以直接执行：
alter table tb modify (name nvarchar2(20));





ORACLE在使用SELECT /*+parallel(表名称,并行度)*/进行查询时,需要在多SERVER集群下才可以充分发挥优势,

游标使用全解
http://www.cnblogs.com/sc-xx/archive/2011/12/03/2275084.html
-- 声明游标；CURSOR cursor_name IS select_statement
--For 循环游标
--（1）定义游标
--（2）定义游标变量
--（3）使用for循环来使用这个游标
declare
       --类型定义
       cursor c_job
       is
       select empno,ename,job,sal
       from emp
       where job='MANAGER';
       --定义一个游标变量v_cinfo c_emp%ROWTYPE ，该类型为游标c_emp中的一行数据类型
       c_row c_job%rowtype;
begin
       for c_row in c_job loop
         dbms_output.put_line(c_row.empno||'-'||c_row.ename||'-'||c_row.job||'-'||c_row.sal);
       end loop;
end;





http://blog.sina.com.cn/s/blog_5037eacb0100ystd.html
在pl/sql中，对一个多于4000的字符串做substr或sleect  from dual;时会 把这个字符转换成long型，所以报上面的错误。


修改字段格式的sql语句：
alter table tablename alter column colname newDataType
比如：alter table mytable alter column mycol1 int default 0


刷新物化视图
 exec dbms_mvview.refresh('MV_NAME');

手动刷新物化视图： 
begin 
     dbms_mview.refresh(TAB=>'an_user_base_file_no_charge', 
                                       METHOD=>'COMPLETE', 
                                       PARALLELISM=>8);   --PARALLELISM并行控制参数 
end; 
/ 

增量刷新就不需要使用什么并行了，通常情况下，是没有那个必要的。 

begin 
     dbms_mview.refresh(TAB=>'an_user_base_file_no_charge', 
                                       METHOD=>'FAST', 
                                       PARALLELISM=>1); 
end; 
/ 


//在Oracle记录中寻找非数字的记录
http://blog.csdn.net/chenxianping/article/details/6338045

select trim(translate(RTRIM(LTRIM('1234A')), '#0123456789', '#'))
  from dual
 Where trim(translate(RTRIM(LTRIM(ITEM_NUMBER)), '#0123456789', '#')) is not null;


declarc
begin
DBM_MVIEW.REFRESH('TD_B_PRODUCT','C');
end;


ORACLE在使用SELECT /*+parallel(表名称,并行度)*/进行查询时,需要在多SERVER集群下才可以充分发挥优势

select to_char(sysdate,'ww') from dual   本周第几周


这个是当月首日时间
trunc(sysdate,'mm')
这个是当周首日时间
trunc(sysdate,'dd')

随机抽取数据
select * from   table_name sample(50) where rownum < 50;

转字符串
 SELECT  TO_CHAR(a.user_id)  FROM转数字
TO_NUMBER    


dbms_output.put_line(m);
set serveroutput on 


http://www.cnblogs.com/swcjd/articles/1150893.html
查询锁表



加入可转授权的权限：
grant all on CMSUSER.UM_GROUP to jkfx with grant option; 


oracle  插入  &
insert into CARRIER_DIRECTION (CARRIER_ID, VALID_FLAG, CARRIER_DESC, SOURCE_ID, CUST_CODE)
select 121, 'Y', 'HONGKONG WHARF T'||'&'||'T', 'ISSF', 'HKG07' from dual;


 改表名
ALTER TABLE d_ngn_month_result_201512_t RENAME TO d_ngn_day_result_201512_t;



Oracle转换字符串为数组

1. CREATE OR REPLACE TYPE mytable AS TABLE OF varchar2(500)；
2. 方法：
复制代码
CREATEORREPLACEFUNCTION SEND_SPLIT (src VARCHAR2, delimiter varchar2)
RETURN mytable IS
  psrc VARCHAR2(500);  
  a mytable := mytable();  
  i NUMBER :=1;   
  j NUMBER :=1;  
BEGIN
  psrc :=RTrim(LTrim(src, delimiter), delimiter);  
  LOOP  
    i := InStr(psrc, delimiter, j);  
--Dbms_Output.put_line(i);  
IF i>0THEN
      a.extend;  
      a(a.Count) := Trim(SubStr(psrc, j, i-j));  
      j := i+1;  
--Dbms_Output.put_line(a(a.Count-1));  
ENDIF;  
EXITWHEN i=0;  
END LOOP;  
IF j <= Length(psrc) THEN
    a.extend;  
    a(a.Count) := Trim(SubStr(psrc, j, Length(psrc)+1-j));  
ENDIF;  
RETURN a;  
END; 
复制代码
3.测试：
SELECT*FROM users WHERE userid in (SELECT*FROMTABLE(CAST(SEND_SPLIT(UIDS, ',')AS mytable)))


sqlplus或者PL/SQL SQL窗口
输入(单独调用存储过程):
无参数
EXEC 过程名;
或者
BEGIN
过程名
END;

IN 参数
EXEC 过程名(入参数..);
或者
BEGIN
过程名(入参数...)
END;

OUT参数，IN OUT参数
variable 绑定变量名 数据类型; //定义一个变量接收出参数的值;
EXEC 过程名(:绑定变量名);



http://www.cnblogs.com/ajian/archive/2009/03/25/1421063.html
to_date   使用方法

 Partition_Id In (To_Number(To_Char(to_date(to_char(:VCURRDAY),'yyyymmdd'), 'MM'))

两个时间相减默认的是天数
oracle 两个时间相减默认的是天数*24 为相差的小时数
oracle 两个时间相减默认的是天数*24*60 为相差的分钟数
oracle 两个时间相减默认的是天数*24*60*60 为相差的秒数
如下:
SQL>select sysdate from dual;
2008-2-20 14:32:35
SQL> select (sysdate-to_date('2008-02-17 23:00:00','yyyy-mm-dd hh24:mi:ss')) from dual;


SQL> select (sysdate-to_date('2008-02-17 23:00:00','yyyy-mm-dd hh24:mi:ss'))*24 from dual;

SQL> select (sysdate-to_date('2008-02-17 23:00:00','yyyy-mm-dd hh24:mi:ss'))*24*60*60 from dual;
1、对于2个DATE类型直接相减，就可以得到天数的值，如：

select to_date('2006-05-11 12:30:01','YYYY-MM-DD HH24:MI:SS') -to_date('2006-05-11 12:30:00','YYYY-MM-DD HH24:MI:SS') T from dual;

结果：
T
-------------------
.000011574

这个得到的天数很容易换算成秒，如 0.000011574*24*60*60=1s。
获取时间的sql

加法 
select sysdate,add_months(sysdate,12) from dual; --加1年 
select sysdate,add_months(sysdate,1) from dual; --加1月 
select sysdate,to_char(sysdate+7,'yyyy-mm-dd HH24:MI:SS') from dual; --加1星期 
select sysdate,to_char(sysdate+1,'yyyy-mm-dd HH24:MI:SS') from dual; --加1天 
select sysdate,to_char(sysdate+1/24,'yyyy-mm-dd HH24:MI:SS') from dual; --加1小时 
select sysdate,to_char(sysdate+1/24/60,'yyyy-mm-dd HH24:MI:SS') from dual; --加1分钟 
select sysdate,to_char(sysdate+1/24/60/60,'yyyy-mm-dd HH24:MI:SS') from dual; --加1秒 

减法 
select sysdate,add_months(sysdate,-12) from dual; --减1年 
select sysdate,add_months(sysdate,-1) from dual; --减1月 
select sysdate,to_char(sysdate-7,'yyyy-mm-dd HH24:MI:SS') from dual; --减1星期 
select sysdate,to_char(sysdate-1,'yyyy-mm-dd HH24:MI:SS') from dual; --减1天 
select sysdate,to_char(sysdate-1/24,'yyyy-mm-dd HH24:MI:SS') from dual; --减1小时 
select sysdate,to_char(sysdate-1/24/60,'yyyy-mm-dd HH24:MI:SS') from dual; --减1分钟 
select sysdate,to_char(sysdate-1/24/60/60,'yyyy-mm-dd HH24:MI:SS') from dual; --减1秒 

ORACLE时间函数(SYSDATE)简析 
1:取得当前日期是本月的第几周 
SQL> select to_char(sysdate,'YYYYMMDD W HH24:MI:SS') from dual; 
TO_CHAR(SYSDATE,'YY 
------------------- 
20030327 4 18:16:09 
SQL> select to_char(sysdate,'W') from dual; 
T 
- 
4 
2:取得当前日期是一个星期中的第几天,注意星期日是第一天 
SQL> select sysdate,to_char(sysdate,'D') from dual; 
SYSDATE T 
--------- - 
27-MAR-03 5 

select to_char(sysdate,'yyyy') from dual; --年 
select to_char(sysdate,'Q' from dual; --季 
select to_char(sysdate,'mm') from dual; --月 
select to_char(sysdate,'dd') from dual; --日 
ddd 年中的第几天 
WW 年中的第几个星期 
W 该月中第几个星期 
D 周中的星期几 
hh 小时(12) 
hh24 小时(24) 
Mi 分 
ss 秒 select to_char(sysdate,'yyyy') from dual; --年 
select to_char(sysdate,'Q' from dual; --季 
select to_char(sysdate,'mm') from dual; --月 
select to_char(sysdate,'dd') from dual; --日 
ddd 年中的第几天 
WW 年中的第几个星期 
W 该月中第几个星期 
D 周中的星期几 
hh 小时(12) 
hh24 小时(24) 
Mi 分 
ss 秒 

select * from gdf_notinnew where subsid in (select /*+ parallel(a, 16) */ a.subsid from hsc_subs_subscriber_snapshot a  where a.subsid in(select subsid from ib_cbtm_fixfee) and a.prodid <>'858' and  not exists(select /*+ parallel(b, 16) */ 'x' from swhsc.hsc_subs_product2012 b where b.subsid=a.subsid ));


--------亚信查询
select c.CUST_NAME,b.serial_number,c.PSPT_ID, c.PSPT_ADDR from  tf_f_user b,TF_F_CUST_PERSON c where b.cust_id = c.cust_id  and  c.PSPT_ADDR like '河南信阳%' and rownum <100;


select c.CUST_NAME,b.serial_number,c.PSPT_ID, c.PSPT_ADDR from  tf_f_user b,TF_F_CUST_PERSON c where b.cust_id = c.cust_id  and c.pspt_addr like '河南信阳市息县%'and c.cust_name not in ('万众卡用户(OCS)','新势力用户(OCS)') and rownum <10;


select * from TF_F_CUST_PERSON where PSPT_ADDR like '河南信阳%' and rownum <100;

orader by 和 rownum  连用

SELECT * FROM (SELECT ID, NAME, ROWID FROM   TEST ORDER BY NAME) WHERE  ROWNUM < 6;

http://blog.csdn.net/yitian20000/article/details/6256716
当前表空间
select username,default_tablespace from user_users;



SQL ALTER TABLE 语法

改变字段长度
alter table D_MONTH_CHECK_RESULT modify CDR_FEE_I  NUMBER(20);
alter table D_MONTH_CHECK_RESULT modify CDR_FEE_O  NUMBER(20);


如需在表中添加列，请使用下列语法:
ALTER TABLE table_name
ADD column_name datatype
要删除表中的列，请使用下列语法：
ALTER TABLE table_name 
DROP COLUMN column_name
注释：某些数据库系统不允许这种在数据库表中删除列的方式 (DROP COLUMN column_name)。
要改变表中列的数据类型，请使用下列语法：
ALTER TABLE table_name
ALTER COLUMN column_name datatype

 su oracle
oracle

sqlplus '/as sysdba'
 
 查看所有表空间
  select * from v$tablespace;
  
  
  1、用dba权限的用户查看数据库都有哪些锁

select t2.username,t2.sid,t2.serial#,t2.logon_time
from v$locked_object t1,v$session t2
where t1.session_id=t2.sid order by t2.logon_time;

如：testuser 339 13545 2009-3-5 17:40:05
知道被锁的用户testuser，sid为339，serial#为13545

2、根据sid查看具体的sql语句，如果sql不重要，可以kill

select sql_text from v$session a,v$sqltext_with_newlines b
  where DECODE(a.sql_hash_value, 0, prev_hash_value, sql_hash_value)=b.hash_value
  and a.sid=&sid order by piece;

查出来的sql，如： begin :id := sys.dbms_transaction.local_transaction_id; end;

3、kill该事务
alter system kill session '339,13545';

4、这样就可以执行其他的事务sql语句了

如增加表的主键：
alter table test
  add constraint PK_test primary key (test_NO)；


  
  
  查看 表空间大小
  select tablespace_name,count(*),sum(blocks),sum(bytes)/1024/1024 from dba_data_files group by tablespace_name;
  
  新建用户属主：
oracle权限：
create user user01 identified by u01;

select * from jyhsc.HSC_SUBS_PRODUCT2010 where  prodid like '%66313010120050' and subsid= 6634017132191;
select * from jyhsc.HSC_SUBS_PRODUCT2010 where  prodid like '%66313010120033' and subsid= 6634009544661;
select * from jyhsc.HSC_SUBS_PRODUCT2010 where  prodid like '%66313010120041' and subsid= 6634012433914;
select * from jyhsc.HSC_SUBS_PRODUCT2010 where  prodid like '%66313010120017' and subsid= 6634017158195;
select * from jyhsc.HSC_SUBS_PRODUCT2010 where  prodid like '%66313010120029' and subsid= 6634017018233;
select * from jyhsc.HSC_SUBS_PRODUCT2010 where  prodid like '%66313010120009' and subsid= 6634017000206;
select * from jyhsc.HSC_SUBS_PRODUCT2010 where  prodid like '%66313010120013' and subsid= 6634017265806;
select * from jyhsc.HSC_SUBS_PRODUCT2010 where  prodid like '%66313010120021' and subsid= 6634016992221;
select * from jyhsc.HSC_SUBS_PRODUCT2010 where  prodid like '%66313010120037' and subsid= 6634012571448;
select * from jyhsc.HSC_SUBS_PRODUCT2010 where  prodid like '%66313010120045' and subsid= 6634009281632;



这个方法很多吧，可以使用语句查询，也可以使用oracle数据库工具查看，还可以用EM。我这有个自己写的sql脚本，是平时自己看公司数据库表空间状态时用的。你可以参考下：.查看所有表空间的碎片程度（值在30以下表示碎片很多）
 select tablespace_name,sum(bytes),sum(free),sum(free)*100/sum(bytes) from   (select   b.file_id file_ID,   b.tablespace_name tablespace_name,   b.bytes Bytes,   (b.bytes-sum(nvl(a.bytes,0))) used,   sum(nvl(a.bytes,0)) free,   sum(nvl(a.bytes,0))/(b.bytes)*100       Percent   from dba_free_space a,dba_data_files b   where a.file_id=b.file_id   group by b.tablespace_name,b.file_id,b.bytes   order by b.file_id) group by tablespace_name order by sum(free)*100/sum(bytes)； 
 查看表空间是否自动扩展
  select file_name,autoextensible,increment_by from dba_data_files; 
 表空间自动扩展 
 alter database datafile 'path:\datafile name' autoextend on  next 1M maxsize 100M;  
 表空间大小 
  select tablespace_name,count(*),sum(blocks),sum(bytes)/1024/1024 from dba_data_files group by tablespace_name; 
  
 使用情况 
select df.tablespace_name "表空间名",totalspace "总空间M",freespace "剩余空间M",round((1-freespace/totalspace)*100,2) "使用率%"  from    (select tablespace_name,round(sum(bytes)/1024/1024) totalspace  from dba_data_files   group by tablespace_name) df,   (select tablespace_name,round(sum(bytes)/1024/1024) freespace  from dba_free_space   group by tablespace_name) fs   where df.tablespace_name=fs.tablespace_name;


4:如何定位重要(消耗资源多)的SQL
  select sql_text 
  from v$sql 
where disk_reads > 1000 or (executions > 0 and buffer_gets/executions > 30000);

5:如何跟踪某个session的SQL
  exec dbms_system.set_sql_trace_in_session(sid,serial#,&sql_trace);

select sid,serial# from v$session where sid = (select sid from v$mystat where rownum = 1);
  exec dbms_system.set_ev(&sid,&serial#,&event_10046,&level_12,'');

6:SQL调整最关注的是什么
  查看该SQL的response time(db block gets/consistent gets/physical reads/sorts (disk))


查询打开游标（判断游标是否忘记关闭）
select * from (
SELECT sql_id,count(*) FROM V$OPEN_CURSOR
group by sql_id
order by count(*) desc)
where rownum < 10;

查询正在执行的sql语句
select a.program, b.spid, c.sql_text,c.SQL_ID
  from v$session a, v$process b, v$sqlarea c
 where a.paddr = b.addr
   and a.sql_hash_value = c.hash_value
   and a.username is not null;
   
   数据库正在执行的语句

select sql_text from v$sqlarea where sql_id='5saurxpgk0aba';
select * from v$sqlarea where sql_id='5saurxpgk0aba';


数据回滚操作rollback;

oracle 权限执行：ANALYZE TABLE GDIB.IB_CBB_UNWOFFCUST ESTIMATE STATISTICS;


@inf(GDHSC_GROUP_MEMBER756);

select OWNER,TABLE_NAME,TABLESPACE_NAME from all_tables where table_name like '%756%';

select region , count( region ) from GDHSC_3.GDHSC_SUBS_SUBSCRIBER756 group by region;

select acctid , count( acctid ) from gdf_notinnew_sw group by acctid;

select count(*) from ib_cbtm_fixfee  where subsid not in( select subsid from hsc_subs_subscriber);

TRUNCATE table hsc_subs_subscriber_now;


创建存储过程
create procedure sp_name
@[参数名] [类型],@[参数名] [类型]
as
begin
.........
end
以上格式还可以简写成：
create proc sp_name
@[参数名] [类型],@[参数名] [类型]
as
begin
.........
end
调用存储过程
1.基本语法：exec sp_name [参数名]
删除存储过程
1.基本语法：
drop procedure sp_name
2.注意事项
(1)不能在一个存储过程中删除另一个存储过程，只能调用另一个存储过程
其他常用命令
1.show procedure status
显示数据库中所有存储的存储过程基本信息，包括所属数据库，存储过程名称，创建时间等
2.show create procedure sp_name
显示某一个mysql存储过程的详细信息
3、exec sp_helptex tsp_name
显示你这个sp_name这个对象创建文本


dbtool 功能

@tab();
@(   )
括号里面的功能类似于like

select  * from all_synonyms where table_name like  'SA_DB_DICTITEM';
查看数据库中所有的表likeSA_DB_DICTITEM

drop SYNONYM HSC_SUBS_STATE; 删除同义词
CREATE OR REPLACE SYNONYM  FSIB.HSC_CA_ACCOUNT for FSHSC.HSC_CA_ACCOUNT ;    新建替换同义词


DROP TABLE mytable           删除一个表mytable
TRUNCATE TABLE mytable       清空mytable，但是不删除表
ALTER TABLE mytable ADD mynewcolumn INT NULL    增加一列字段mynewcolumn
这个语句向表mytable中增加了一个新字段mynewcolumn。当你增加新字段时，你必须允许它接受空值，因为表中原来可能已经有了许多记录。

CREATE TABLE creditcards (creditcard_number CHAR(20) NOT NULL,
Creditcard_expire DATETIME NOT NULL)

not null  不允许为空



为了在创建一个表时指定缺省值，你可以使用表达式DEFAULT。请看下面这个在创建表时使用缺省值的例子：
CREATE TABLE addresses (street VARCHAR(60) NULL,
city VARCHAR(40) NULL,
state VARCHAR(20) NULL
zip VARCHAR(20) NULL,
country VARCHAR(30) DEFAULT ‘USA’)
在这个例子中，字段country的缺省值被指定为美国。注意单引号的使用，引号指明这是字符型数据。




查看一个表是不是被锁的SQl是什么？

SELECT /*+ rule */ s.username, 
decode(l.type,'TM','TABLE LOCK', 
               'TX','ROW LOCK', 
               NULL) LOCK_LEVEL, 
o.owner,o.object_name,o.object_type, 
s.sid,s.serial#,s.terminal,s.machine,s.program,s.osuser 
FROM v$session s,v$lock l,dba_objects o 
WHERE l.sid = s.sid 
AND l.id1 = o.object_id(+) 
AND s.username is NOT NULL  and o.OBJECT_NAME='PC_PS_YXPLAN';







grant update on hsc_subs_subscriber to zhib;


给zhib属主赋update权限


建索引

create index  FILETIMEEX  on D_N1X_BASE_RESULT_201511(FILETIME);
create index Stusex on student(sex);
create index Stugrade on student(grade);


oracle权限进去  查看数据库查询问题

select a.program, b.spid, c.sql_text,c.SQL_ID
  from v$session a, v$process b, v$sqlarea c
 where a.paddr = b.addr
   and a.sql_hash_value = c.hash_value
   and a.username is not null;
   
select a.* from v$sql a where a.SQL_ID= ？


增加业务类型字段
alter talbe IB_CB_BANKCHECKAUTO add BUSTYPE VARCHAR2(10);

alter table ib_pp_chargelog rename to ib_pp_chargelog_bak;
create table ib_pp_chargelog as select * from ib_pp_chargelog_bak;
insert into ib_pp_chargelog select * from ib_pp_chargelog_bak;

想了一下，，备份一个表，可以这样子。