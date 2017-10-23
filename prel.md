# prel




#! /opt/perl5/bin/perl
use Time::Local;
my $ti = time();
my $now = localtime(time());
my $old_seconds = UnixDate("3 Nov 2008 15:30:02", "%s");
my $new_seconds = UnixDate("$now", "%s");

print $old_seconds . "\n";
print $new_seconds . "\n";

my $difference_in_seconds = $new_seconds - $old_seconds;
print $difference_in_seconds . "\n";
print "\n";



my $old_seconds = UnixDate("3 Nov 2008 15:30:02", "%s");
my $new_seconds = UnixDate("$now_time_1", "%s");

print $old_seconds . "\n";
print $new_seconds . "\n";

my $difference_in_seconds = $new_seconds - $old_seconds;








#!/usr/bin/perl
use 5.12.0;
use warnings;
use strict;
use Time::Local;
my $now1=timelocal(localtime());
say "$now1";
for(my $i=0;$i<60000000;$i++){
}
my $now2=timelocal(localtime());
say "$now2";

my $diff=$now2-$now1;
say "$diff";







一、Time::Local 集合。

这个集合里面主要会用到以下函数：

timelocal()、localtime()。



timelocal()是从格式化的时间输入转换成秒；而localtime()是从秒转换成格式化的时间。

用perl的来表示就是如下结果：

my $second_str = timelocal($ss,$mi,$hh,$dd,$mm,$yy);

our ($sec,$min,$hour,$day,$mon,$year,$wday,$yday,$isdst) = localtime($second_str);$year = $year+1900;

不过这个localtime 稍稍有点复杂，它有两种方式的输出，一种就是如上这一种的数组赋值方式，一种就是直接输出：print localtime($second_str);

这两种的输出结果是不一样的。如下：





[plain] view plain copy print?
01.perl -e '  
02.use Time::Local;  
03.  
04.our ($ss,$mi,$hh,$dd,$mm,$yy) = (0,0,0,16,5,2013);  
05.my $second_str = timelocal($ss,$mi,$hh,$dd,$mm,$yy);  
06.print timelocal($ss,$mi,$hh,$dd,$mm,$yy)."\n";  
07.our ($sec,$min,$hour,$day,$mon,$year,$wday,$yday,$isdst) = localtime($second_str);$year = $year+1900;  
08.print localtime($second_str)."\n";  
09.print "$year-$mon-$day $hour:$min:$sec $isdst:$yday:$wday\n";'  




输出结果：



[plain] view plain copy print?
01.1371312000  
02.Sun Jun 16 00:00:00 2013  
03.2013-5-16 0:0:0 0:166:0  


所以如果使用第一种方式（直接调用，非数组赋值）输出 localtime ，在计算 timelocal 的 second_str 之时，月份要减一，不过第二种的数组赋值方式最后输出的年份要加 1900 才能得到正确的结果。


另外，系统还自带一个 time() 函数，默认返回当前系统时间的 timelocal 。而且还自动月份减一了。

这就有点悲剧了，如果是使用数组方式赋值的话，这个time就不能用了。



话说，这两个函数有什么用捏？

主要用途是用来计算 时间差 的。


#! /opt/perl5/bin/perl
use Time::Local;
our ($ss,$mi,$hh,$dd,$mm,$yy) = (0,0,0,20,9,2016);
my $now1=timelocal($ss,$mi,$hh,$dd,$mm-1,$yy);   #如果使用第一种方式（直接调用，非数组赋值）输出 localtime ，在计算 timelocal 的 second_str 之时，月份要减一
printf "earlier_datetime is %d\n" , $now1;
my $now2=timelocal(localtime());
printf "now_datetime is %d\n" , $now2;
my $diff=$now2-$now1;
printf "diff is %d\n" , $diff;
$diff_in_minutes = $diff / 60;
printf "diff_in_minutes is %f\n" , $diff_in_minutes;
$diff_in_hours = $diff / 3600;
printf "diff_in_hours is %f\n" , $diff_in_hours;
$diff_in_day = $diff / 86400;
printf "diff_in_day is %f\n" , $diff_in_day;





#! /opt/perl5/bin/perl
use Time::Local;
my $now1=timelocal(localtime());
print $now1 . "\n";
for(my $i=0;$i<60000000;$i++){
}
my $now2=timelocal(localtime());
print $now2 . "\n";

my $diff=$now2-$now1;
print $diff . "\n";




------------------------------------------------------------------------------------------------------------




prel 脚本  主要是对数据库进行操作

use DBI;

my $db_user='FSIB';
my $db_pwd='FSIB';
my $db_sid='CSMNCZ';

my $dbh = DBI->connect("DBI:Oracle:$db_sid","$db_user","$db_pwd") || die ('connecting failed!');

$sth = $dbh->prepare( "create table gdf_feeequal as  select b.servnumber ,a.SUBSID  ,a.ACCTID  ,a.PAICLUP newPAICLUP ,b.PAICLUP oldPAICLUP  from  ib_cbtm_fixfee b , ib_cbtm_rhfixfee a where a.subsid=b.subsid and a.ACCTID=b.ACCTID and a.PAICLUP=b.PAICLUP order by acctid , newPAICLUP ");
$rv = $sth->execute;

$sth = $dbh->prepare( "create table gdf_feenotequal as select  b.servnumber ,a.SUBSID  ,a.ACCTID  ,a.PAICLUP newPAICLUP ,b.PAICLUP oldPAICLUP     from  ib_cbtm_fixfee b , ib_cbtm_rhfixfee a where a.subsid=b.subsid and a.ACCTID=b.ACCTID and a.PAICLUP<>b.PAICLUP order by acctid , oldPAICLUP ");
$rv = $sth->execute;

$sth = $dbh->prepare( "create table gdf_notinnew as  select a.SERVNUMBER ,a.SUBSID  ,a.ACCTID  ,a.PAICLUP  from  ib_cbtm_fixfee a where  not exists (select '1' from ib_cbtm_rhfixfee b where a.subsid=b.subsid and a.ACCTID=b.ACCTID  ) order by acctid , PAICLUP");
$rv = $sth->execute;

$sth = $dbh->prepare("create table gdf_notinold as  select SUBSID,ACCTID,PAICLUP   from  ib_cbtm_rhfixfee a where  not exists (select '1' from ib_cbtm_fixfee b where a.subsid=b.subsid and a.ACCTID=b.ACCTID ) order by acctid , PAICLUP ");
 $rv = $sth->execute;
 
 
 print "现网账单量\n";

$sth = $dbh->prepare("select count(*) from ib_cbtm_fixfee");
$rv = $sth->execute;
while (my @row = $sth->fetchrow_array())
{
        my $n = @row;
        for (my $i = 0; $i < $n; $i++)
        {
                print $row[$i]."|";
        }
        print "\n";
}
$sth->finish();

 print "用户、费项、金额 全相同\n";

$sth = $dbh->prepare("select count(*) from gdf_feeequal");
$rv = $sth->execute;
while (my @row = $sth->fetchrow_array())
{
        my $n = @row;
        for (my $i = 0; $i < $n; $i++)
        {
                print $row[$i]."|";
        }
        print "\n";
}
$sth->finish();

 print "新系统有，旧系统无\n";

$sth = $dbh->prepare("select count(*) from  gdf_notinold");
$rv = $sth->execute;
while (my @row = $sth->fetchrow_array())
{
        my $n = @row;
        for (my $i = 0; $i < $n; $i++)
        {
                print $row[$i]."|";
        }
        print "\n";
}
$sth->finish();

 print "新系统无，旧系统有\n";

$sth = $dbh->prepare("select count(*) from gdf_notinnew");
$rv = $sth->execute;
while (my @row = $sth->fetchrow_array())
{
        my $n = @row;
        for (my $i = 0; $i < $n; $i++)
        {
                print $row[$i]."|";
        }
        print "\n";
}
$sth->finish();

 print "费项新旧系统有，但用户数、总金额不等\n";

$sth = $dbh->prepare(" select count(*) from gdf_feenotequal");
$rv = $sth->execute;
while (my @row = $sth->fetchrow_array())
{
        my $n = @row;
        for (my $i = 0; $i < $n; $i++)
        {
                print $row[$i]."|";
        }
        print "\n";
}
$sth->finish();

 print "对平率\n";





[fsng@CXCSCZDZ]/usr1/run/acctbill/gdf/shell/st$ cat check.pl
#!/usr/bin/perl
print "\r\n";

my $ARGC = @ARGV;
if($ARGC < 5 )
{
        print "Usage:perl gdfchecksubsid dbuser dbpassword dburl billcyc subsid\n";
        exit;
}

use DBI;

$dbh = DBI->connect("dbi:Oracle:".$ARGV[2], $ARGV[0], $ARGV[1],{RaiseError => 1,ChopBlanks => 1,PrintError => 0, AutoCommit => 1});
$nowbillcyc=$ARGV[3];
$subsid=$ARGV[4];

if(length($subsid) < 14)
{
        $sth = $dbh->prepare("select subsid from hsc_subs_subscriber where  servnumber='$subsid'");
        $rv = $sth->execute;
        while (my @row = $sth->fetchrow_array())
        {
        my $n = @row;
        for (my $i = 0; $i < $n; $i++)
        {
                $subsid=$row[$i];
        }
        }
        $sth->finish();
}

$month=$nowbillcyc%10000;
if($month > 1100)
{
    $nextbillcyc = ($nowbillcyc/10000 + 1)*10000 + 100;
}
else
{
    $nextbillcyc = $nowbillcyc + 100;
}
$nowfirstdate=($nowbillcyc+1)*1000000;
$nextfirstdate=($nextbillcyc+1)*1000000;

if(($nowbillcyc/100)%100 == 1 ||
   ($nowbillcyc/100)%100 == 3 ||
   ($nowbillcyc/100)%100 == 5 ||
   ($nowbillcyc/100)%100 == 7 ||
   ($nowbillcyc/100)%100 == 8 ||
   ($nowbillcyc/100)%100 == 10 ||
   ($nowbillcyc/100)%100 == 12
  )
{
        $nowlastdate=($nowbillcyc+31)*1000000+235959;
}
if(($nowbillcyc/100)%100 == 4 ||
   ($nowbillcyc/100)%100 == 6 ||
   ($nowbillcyc/100)%100 == 9 ||
   ($nowbillcyc/100)%100 == 11 
  )
{
        $nowlastdate=($nowbillcyc+30)*1000000+235959;
}
if(($nowbillcyc/100)%100 == 2)
{
        if((($nowbillcyc/10000)%4 == 0) && (($nowbillcyc/10000)%100 <=> 0))
        {
                $nowlastdate=($nowbillcyc+29)*1000000+235959;
        }
        else
        {
                $nowlastdate=($nowbillcyc+28)*1000000+235959;
        }
}

if(($nextbillcyc/100)%100 == 1 ||
   ($nextbillcyc/100)%100 == 3 ||
   ($nextbillcyc/100)%100 == 5 ||
   ($nextbillcyc/100)%100 == 7 ||
   ($nextbillcyc/100)%100 == 8 ||
   ($nextbillcyc/100)%100 == 10 ||
   ($nextbillcyc/100)%100 == 12
  )
{
        $nextlastdate=($nextbillcyc+31)*1000000+235959;
}
if(($nextbillcyc/100)%100 == 4 ||
   ($nextbillcyc/100)%100 == 6 ||
   ($nextbillcyc/100)%100 == 9 ||
   ($nextbillcyc/100)%100 == 11 
  )
{
        $nextlastdate=($nextbillcyc+30)*1000000+235959;
}
if(($nextbillcyc/100)%100 == 2)
{
        if((($nextbillcyc/10000)%4 == 0) && (($nextbillcyc/10000)%100 <=> 0))
        {
                $nextlastdate=($nextbillcyc+29)*1000000+235959;
        }
        else
        {
                $nextlastdate=($nextbillcyc+28)*1000000+235959;
        }
}

print "\r\n";
print "***************************************************************************\n";
print "*\n*\t此脚本使用的镜像表为:  hsc_subs_subscriber_snapshot\n";
print "*\n*\t使用天数表为:  ib_cbtm_proddays\n";
print "*\n*\tCRM固定费结果表为:  ib_cbtm_rhfixfee\n";
print "*\n*\t现网固定费结果表为:  ib_cbtm_fixfee\n*\n";
print "***************************************************************************\n";

print "用户CRM费用结果:\n";
print "VALIDBILLCYC|SUBSID|ACCTID|PAICLUP|ADJUST|RECEIVABLE|PLANLIST|RULELIST|PAICLUPLIST\n";
$sth = $dbh->prepare("select VALIDBILLCYC,SUBSID,ACCTID,PAICLUP,ADJUST,RECEIVABLE,PLANLIST,RULELIST,PAICLUPLIST from ib_cbtm_rhfixfee where subsid=$subsid");
$rv = $sth->execute;
while (my @row = $sth->fetchrow_array())
{
        my $n = @row;
        for (my $i = 0; $i < $n; $i++)
        {
                print $row[$i]."|";
        }
        print "\n";
}
$sth->finish();
print "\n";

print "用户现网费用结果:\n";
print "VALIDBILLCYC|SUBSID|ACCTID|PAICLUP|ADJUST|RECEIVABLE|PLANLIST|RULELIST|PAICLUPLIST\n";
$sth = $dbh->prepare("select VALIDBILLCYC,SUBSID,ACCTID,PAICLUP,ADJUST,RECEIVABLE,PLANLIST,RULELIST,PAICLUPLIST from ib_cbtm_fixfee where subsid=$subsid");
$rv = $sth->execute;
while (my @row = $sth->fetchrow_array())
{
        my $n = @row;
        for (my $i = 0; $i < $n; $i++)
        {
                print $row[$i]."|";
        }
        print "\n";
}
$sth->finish();
print "\n-----------------------------------------------------------------\n";

print "省中心（SZX）用户镜像表数据:\n";
print "用户数据进入镜像表以后才能计算天数，用户状态数据与状态变更日志表不一致时，以镜像表为准。\n";
print "镜像表数据为算费时的用户数据，出账后查问题，用户数据以镜像表为准(镜像表已经被覆盖除外)\n";
print "SUBSID|SERVNUMBER|PRODID|STATUS|STOPKEY|STARTDATE|INVALIDDATE|STATUSDATE|MOBILETYPE|PAYMODE\n";
$sth = $dbh->prepare("select SUBSID,SERVNUMBER,PRODID,STATUS,STOPKEY,STARTDATE,INVALIDDATE,STATUSDATE,MOBILETYPE,PAYMODE from gdib.hsc_subs_subscriber_snapshot where subsid=$subsid");
$rv = $sth->execute;
while (my @row = $sth->fetchrow_array())
{
        my $n = @row;
        for (my $i = 0; $i < $n; $i++)
        {
                print $row[$i]."|";
        }
        print "\n";
}
$sth->finish();
print "\n";

print "省中心（SZX）用户用户表数据:\n";
print "如果用户数据没有进镜像表，就要从用户表查原因。一般原因如下：\n";
print "1、主体产品不合要求（如果产品在IB_CB_PRODINFO中就不会被镜像，有时会出现之前有出现在没出的情况，通常是由于之前该产品没有添加到该表中后来补进去了）\n";
print "2、用户状态不合要求（US10、US30、US22、US531、US532的全部镜像，US20和US27只有STATUSDATE在当前账期内的才镜像）\n";
print "SUBSID|SERVNUMBER|PRODID|STATUS|STOPKEY|STARTDATE|INVALIDDATE|STATUSDATE|MOBILETYPE|PAYMODE\n";
$sth = $dbh->prepare("select SUBSID,SERVNUMBER,PRODID,STATUS,STOPKEY,STARTDATE,INVALIDDATE,STATUSDATE,MOBILETYPE,PAYMODE from gdhsc.hsc_subs_subscriber where subsid=$subsid");
$rv = $sth->execute;
while (my @row = $sth->fetchrow_array())
{
        my $n = @row;
        for (my $i = 0; $i < $n; $i++)
        {
                print $row[$i]."|";
        }
        print "\n";
}
$sth->finish();
print "\n";

print "省中心（SZX）用户产品类型:ProdType_Person(个人)|ProdType_Family（家庭）|ProdType_Group（集团）\n";
print "PRODTYPE\n";

$sth = $dbh->prepare("select a.PRODTYPE from PC_PROD_SORTATION a, gdhsc.hsc_subs_subscriber b where a.prodid=b.prodid and b.subsid=$subsid");
$rv = $sth->execute;
while (my @row = $sth->fetchrow_array())
{
        my $n = @row;
        for (my $i = 0; $i < $n; $i++)
        {
                print $row[$i]."|";
        }
        print "\n";
}
$sth->finish();

print "\n-----------------------------------------------------------------\n\n";

print "生产节点（Node）用户镜像表数据:\n";
print "用户数据进入镜像表以后才能计算天数，用户状态数据与状态变更日志表不一致时，以镜像表为准。\n";
print "镜像表数据为算费时的用户数据，出账后查问题，用户数据以镜像表为准(镜像表已经被覆盖除外)\n";
print "SUBSID|SERVNUMBER|PRODID|STATUS|STOPKEY|STARTDATE|INVALIDDATE|STATUSDATE|MOBILETYPE|PAYMODE\n";
$sth = $dbh->prepare("select SUBSID,SERVNUMBER,PRODID,STATUS,STOPKEY,STARTDATE,INVALIDDATE,STATUSDATE,MOBILETYPE,PAYMODE from hsc_subs_subscriber_snapshot where subsid=$subsid");
$rv = $sth->execute;
while (my @row = $sth->fetchrow_array())
{
        my $n = @row;
        for (my $i = 0; $i < $n; $i++)
        {
                print $row[$i]."|";
        }
        print "\n";
}
$sth->finish();
print "\n";

print "生产节点（Node）用户用户表数据:\n";
print "如果用户数据没有进镜像表，就要从用户表查原因。一般原因如下：\n";
print "1、主体产品不合要求（如果产品在IB_CB_PRODINFO中就不会被镜像，有时会出现之前有出现在没出的情况，通常是由于之前该产品没有添加到该表中后来补进去了）\n";
print "2、用户状态不合要求（US10、US30、US22、US531、US532的全部镜像，US20和US27只有STATUSDATE在当前账期内的才镜像）\n";
print "SUBSID|SERVNUMBER|PRODID|STATUS|STOPKEY|STARTDATE|INVALIDDATE|STATUSDATE|MOBILETYPE|PAYMODE\n";
$sth = $dbh->prepare("select SUBSID,SERVNUMBER,PRODID,STATUS,STOPKEY,STARTDATE,INVALIDDATE,STATUSDATE,MOBILETYPE,PAYMODE from hsc_subs_subscriber where subsid=$subsid");
$rv = $sth->execute;
while (my @row = $sth->fetchrow_array())
{
        my $n = @row;
        for (my $i = 0; $i < $n; $i++)
        {
                print $row[$i]."|";
        }
        print "\n";
}
$sth->finish();
print "\n";

print "生产节点（Node）用户产品类型:ProdType_Person(个人)|ProdType_Family（家庭）|ProdType_Group（集团）\n";
print "PRODTYPE\n";

$sth = $dbh->prepare("select a.PRODTYPE from PC_PROD_SORTATION a, hsc_subs_subscriber b where a.prodid=b.prodid and b.subsid=$subsid");
$rv = $sth->execute;
while (my @row = $sth->fetchrow_array())
{
        my $n = @row;
        for (my $i = 0; $i < $n; $i++)
        {
                print $row[$i]."|";
        }
        print "\n";
}
$sth->finish();

print "\n-----------------------------------------------------------------\n\n";


print "用户NG天数结果:\n";
print "月底出账用户必须要有天数才能有费用\n";
print "VALIDBILLCYC|SUBSID|PRODID|USEDDAYS|STOPDAYS|ISINITSTOP|ISSHARE|ISMAINPROD|TARIFFITEMID|SELLFEE|GROUPID\n";
$sth = $dbh->prepare("select VALIDBILLCYC,SUBSID,PRODID,USEDDAYS,STOPDAYS,ISINITSTOP,ISSHARE,ISMAINPROD,TARIFFITEMID,SELLFEE,GROUPID from ib_cbtm_proddays where subsid=$subsid");
$rv = $sth->execute;
while (my @row = $sth->fetchrow_array())
{
        my $n = @row;
        for (my $i = 0; $i < $n; $i++)
        {
                print $row[$i]."|";
        }
        print "\n";
}
$sth->finish();
print "\n";

print "\n-----------------------------------------------------------------\n";


print "用户现网天数结果:\n";
print "VALIDBILLCYC|SUBSID|PRODID|USEDDAYS|STOPDAYS|ISINITSTOP|ISSHARE|ISMAINPROD\n";
$sth = $dbh->prepare("select VALIDBILLCYC,SUBSID,PRODID,USEDDAYS,STOPDAYS,ISINITSTOP,ISSHARE,ISMAINPROD from ib_cbtm_proddays_now where subsid=$subsid");
$rv = $sth->execute;
while (my @row = $sth->fetchrow_array())
{
        my $n = @row;
        for (my $i = 0; $i < $n; $i++)
        {
                print $row[$i]."|";
        }
        print "\n";
}
$sth->finish();

print "\n-----------------------------------------------------------------\n";

print "用户产品订购关系:\n";
print "增值产品需要有挂计费ID才能计算天数，主体产品就统一计算天数\n";
print "    SUBSID|PRODID|STARTDATE|ENDDATE|TARIFFITEMID|PRICE|GROUPID\n";
$sth = $dbh->prepare("select a.SUBSID,a.PRODID,a.STARTDATE,a.ENDDATE,TARIFFITEMID,PRICE,GROUPID from hsc_subs_product a where a.STARTDATE<=to_date('$nowlastdate','YYYYMMDDHH24MISS') and (a.enddate is null or a.enddate>=to_date('$nowfirstdate','YYYYMMDDHH24MISS')) and a.subsid=$subsid");  
$rv = $sth->execute;
while (my @row = $sth->fetchrow_array())
{
        my $n = @row;
        for (my $i = 0; $i < $n; $i++)
        {
                print $row[$i]."|";
        }
        print "\n";
}
$sth->finish();

print "\n";
#-----------------------------------------------------------

print "用户订购的产品的信息:\n";
print "如果主体产品在pc_pp_product表没有定义，则不能计算天数\n";
print "PRODID|PRODNAME|ISSOLUTION\n";
$sth = $dbh->prepare("select a.PRODID,a.PRODNAME,a.ISSOLUTION from pc_pp_product a,hsc_subs_product b where a.prodid = b.prodid and b.STARTDATE<=to_date('$nowlastdate','YYYYMMDDHH24MISS') and (b.enddate is null or b.enddate>=to_date('$nowfirstdate','YYYYMMDDHH24MISS')) and b.subsid=$subsid");  

$rv = $sth->execute;
while (my @row = $sth->fetchrow_array())
{
        my $n = @row;
        for (my $i = 0; $i < $n; $i++)
        {
                print $row[$i]."|";
        }
        print "\n";
}
$sth->finish();
print "\n";
#-----------------------------------------------------------

print "用户状态变更日志:\n";
print "OLDSTATUS|OLDSTOPLOCK|NEWSTATUS|NEWSTOPLOCK|CHANGEDATE\n";
$sth = $dbh->prepare("select chg1.region, chg1.SubsID, chg1.Status OldStatus,chg2.status NewStatus,chg1.StopLock OldStopLock,chg2.stoplock NewStopLock,chg1.ChangeDate 
 from hsc_subs_state chg1, hsc_subs_state chg2 
 where chg1.ChangeDate between to_date('$nowfirstdate','YYYYMMDDHH24MISS')  
 and to_date('$nowlastdate','YYYYMMDDHH24MISS')   
 and chg1.subsid = chg2.subsid and chg1.enddate = chg2.startdate 
 and chg1.SubsID = $subsid 
 order by chg1.ChangeDate desc ");
$rv = $sth->execute;
while (my @row = $sth->fetchrow_array())
{
        my $n = @row;
        for (my $i = 0; $i < $n; $i++)
        {
                print $row[$i]."|";
        }
        print "\n";
}
$sth->finish();
print "\n";

print "-----------------------------------------------\n";


print "检查用户产品月租资费数据:\n";
print "产品的固定费特殊标识位比较重要，第1位是代表是否减免1费项的基本月租,第12位代表是否周套餐，第12、13位合起来代表周套餐的一个周期天数，第16位代表此产品在现网是营销方案还是产品\n";
print "PRODID|ACCTID|FEETYPE|WRAPFEE|SELETEFIXFEES\n";
$sth = $dbh->prepare("select a.prodid,c.acctid,c.FEETYPE, c.wrapfee, c.seletefixfees from hsc_subs_product a,hsc_ps_ratingrelation b,hsc_ps_ratingfeedisc c where c.feediscid = b.TariffItemCode and b.TariffItemkind = 'HSC_PS_RATINGFEEDISC' and  b.TariffItemID = a.TariffItemID and a.subsid=$subsid");  
$rv = $sth->execute;
while (my @row = $sth->fetchrow_array())
{
        my $n = @row;
        for (my $i = 0; $i < $n; $i++)
        {
                print $row[$i]."|";
        }
        print "\n";
}
$sth->finish();
print "\n";

#-----------------------------------------------------------

print "检查用户集团步长优惠数据（暂时只提取三个分段数据）:\n";
print "用法说明：用户的集团步长优惠数据，主要用来计算世导总机，ADC成员费等业务。\n";
print "正式表是正式出账时用\n";
print "TARIFFITEMID|ACCTID|GROUPFREECOUNT|GROUPFREEFEE|MAXMEMCOUNT|BEGIN1|END1|FEE1|BEGIN2|END2|FEE2|BEGIN3|END3|FEE3\n";
$sth = $dbh->prepare("select b.TariffItemID, c.ACCTID, c.groupfreecount,c.groupfreefee,c.maxmemcount,c.BEGIN1,c.END1,c.fee1,c.BEGIN2,c.END2,c.fee2,c.BEGIN3,c.END3,c.fee3  from ib_cbtm_proddays a,hsc_ps_ratingrelation b,HSC_PS_RATINGGROUPSTEPRICE c where c.GROUPSTEPID = b.TariffItemCode and b.TariffItemkind = 'HSC_PS_RATINGGROUPSTEPRICE' and  b.TariffItemID = a.TariffItemID and a.subsid=$subsid");
$rv = $sth->execute;
while (my @row = $sth->fetchrow_array())
{
        my $n = @row;
        for (my $i = 0; $i < $n; $i++)
        {
                print $row[$i]."|";
        }
        print "\n";
}
$sth->finish();
print "\n";

print "检查用户营销方案优惠数据:\n";
print "用法说明：用户订购的营销方案数据，会对某些费项进行打折减免优惠，当RECDISAMT不为0，则针对费项金额减免RECDISAMT值；如果RECDISAMT为0，则对费项金额打DISCCOUNT折。\n";
print "PRODID|ACCTID|DISCTYPE|RECDISAMT|DISCCOUNT\n";
$sth = $dbh->prepare("select a.prodid,c.ACCTID,c.DISCTYPE,c.RECDISAMT,c.DISCCOUNT from ib_cbtm_proddays a,hsc_ps_ratingrelation b,HSC_PS_RATINGFIXFEE c where c.FIXFEEID = b.TariffItemCode and b.TariffItemkind = 'HSC_PS_RATINGFIXFEE' and  b.TariffItemID = a.TariffItemID and a.subsid=$subsid");
$rv = $sth->execute;
while (my @row = $sth->fetchrow_array())
{
        my $n = @row;
        for (my $i = 0; $i < $n; $i++)
        {
                print $row[$i]."|";
        }
        print "\n";
}
$sth->finish();
print "\n";

print "用户欠费表数据:\n";
print "US10用户不需判断欠费表数据,其他状态用户需要判断欠费表数据,如果欠费3个月一般不出费\n";
print "EBOXID|SUBSID|ACCTID|VALIDBILLCYC|RECAMT|PAICLUPAMT|STATE\n";
$sth = $dbh->prepare("select EBOXID,SUBSID,ACCTID,VALIDBILLCYC,RECAMT,PAICLUPAMT,STATE from ib_cbb_unwoffcust where subsid=$subsid order by VALIDBILLCYC");
$rv = $sth->execute;
while (my @row = $sth->fetchrow_array())
{
        my $n = @row;
        for (my $i = 0; $i < $n; $i++)
        {
                print $row[$i]."|";
        }
        print "\n";
}
$sth->finish();
print "\n";

print "检查用户固定费优惠数据:\n";
print "用法说明：用户哪些费项的优惠数据，针对特定用户特定账期的优惠，DISCTYPE为0代表打折，为1代表减至定额，为2代表减免定额，打折减免使用的值都是DISC\n";
print "SUBSID|FIXFEEDISCID|BEGBILLCYC|ENDBILLCYC|DISCTYPE|ACCTID|DISC\n";
$sth = $dbh->prepare("select SUBSID,FIXFEEDISCID,BEGBILLCYC,ENDBILLCYC,DISCTYPE,ACCTID,DISC from IB_PF_FIXFEEDISC where BegBillCyc<=$nowbillcyc and EndBillCyc>=$nowbillcyc and SubsID=$subsid");
$rv = $sth->execute;
while (my @row = $sth->fetchrow_array())
{
        my $n = @row;
        for (my $i = 0; $i < $n; $i++)
        {
                print $row[$i]."|";
        }
        print "\n";
}
$sth->finish();
print "\n";

#-----------------------------------------------------------
print "检查用户订购属性表的信息:\n";
print "用法说明：主要用于一些规定的月租费，即ilog中的一些MonthRent相关的费用所需数据都是这里得到。另外，移动企业邮箱、域名注册的费用也与这里相关。其中移动企业邮箱的费用还应结合集团用户表的状态及状态时间进行判断，业务规则是当月加入不收费，当月退出或者停机之类的也要收费\n";
print "ATTRID|ATTRVALUE\n";
$sth = $dbh->prepare("select attrid,attrvalue from hsc_subs_prodattr where (attrid like '%MonthRent' or attrid='NFactor' or attrid='PrdName' or attrid like 'CorpDomain%' or attrid like 'Startefft%' or attrid ='ifHaveConfer' or attrid='ipAddrTotalFee' or attrid='VideoPointNum' or attrid='PayFee' or attrid='ContractRent' or attrid='PayFee') and subsid=$subsid");  
$rv = $sth->execute;
while (my @row = $sth->fetchrow_array())
{
        my $n = @row;
        for (my $i = 0; $i < $n; $i++)
        {
                print $row[$i]."|";
        }
        print "\n";
}
$sth->finish();
print "\n";

#-----------------------------------------------------------
$dbh->disconnect();
print "************数据核查完毕************\n";
EOF
