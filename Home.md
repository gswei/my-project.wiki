# 自己总结的命令

dos 文件转  unix
dos2unix  xxfile
vi xxfile   输入:set ff=unix    wq


 主机乱码
export  Langues= ' gb180 '

vertica 
SELECT PURGE_TABLE('store.store_sales_fact');


NGN统计fees
awk -F\| 'BEGIN{FS=OFS="|"}{sum+=$12}END{printf "%f",sum}' *

find ./ -type d   
列出当前目录下的文件层级


遍历路径下的所有文件名
#!bin/sh
for file in ./*
do
    if test -f $file
    then
        echo $file 是文件
    fi
    if test -d $file
    then
        echo $file 是目录
    fi
done

date 日期自增   按分钟 自增
        date=`date -d "20150416 12:20 $i minute" +"%Y-%m-%d %H:%M:%S"`


文件大小可以du -sh /var类似这样的，or 简单点 ds -s 文件夹名；
文件数量：
查看文件夹下的文件个数(当前目录的文件数)
ls   -l   |grep   "^-"   |   wc   -l  
ls   -l   长列表输出该目录下文件信息(注意这里的文件，不同于一般的文件，可能是目录、链接、设备文件等)   
  grep   ^-   这里将长列表输出信息过滤一部分，只保留一般文件，如果只保留目录就是   ^d   
  wc   -l   统计输出信息的行数，因为已经过滤得只剩一般文件了，所以统计结果就是一般文件信息的行数，又由于一行信息对应一个文件，所以也就是文件的个数。
查看文件夹下的文件个数(当前目录的文件和子文件夹的文件数)
find   ./   -type   f   |   wc   -l
或者
ls   -lR|grep   "^-"|wc   -l



find ./ -name "*.h" | xargs grep dbConnect  



Linux下core文件调试方法

http://blog.csdn.net/tenfyguo/article/details/8159176

ulimit -c 4000000
运行程序  产生core文件
gdb pscycleeventdeal core.233694
where
(bt)


求一个验证手机号码的正则表达式：

 var search_mobile = /^((13[0-9])|(15[^4,\\D])|(170)|(18[0,5-9])|(14[5,7]))\\d{8}$/; 

 if (txt.search("^0?1[3,4,5,7,8][0-9]{9}$") == 0) { 
return true;
} else {
return false;
}
这个肯定ok的

不同的Linux之间copy文件常用有3种方法：
第一种就是ftp，也就是其中一台Linux安装ftp Server，这样可以另外一台使用ftp的client程序来进行文件的copy。
第二种方法就是采用samba服务，类似Windows文件copy 的方式来操作，比较简洁方便。
第三种就是利用scp命令来进行文件复制。
    scp是有Security的文件copy，基于ssh登录。操作起来比较方便，比如要把当前一个文件copy到远程另外一台主机上，可以如下命令。
scp /home/daisy/full.tar.gz root@172.19.2.75:/home/root
然后会提示你输入另外那台172.19.2.75主机的root用户的登录密码，接着就开始copy了。
    如果想反过来操作，把文件从远程主机copy到当前系统，也很简单。
scp root@/full.tar.gz 172.19.2.75:/home/root/full.tar.gz home/daisy/full.tar.gz
linux 的 scp 命令 可以 在 linux 之间复制 文件 和 目录；
==================
scp 命令
==================
scp 可以在 2个 linux 主机间复制文件；
命令基本格式：
       scp [可选参数] file_source file_target
======
从 本地 复制到 远程
======
* 复制文件：
        * 命令格式：
                scp local_file remote_username@remote_ip:remote_folder
                或者
                scp local_file remote_username@remote_ip:remote_file
                或者
                scp local_file remote_ip:remote_folder
                或者
                scp local_file remote_ip:remote_file
                第1,2个指定了用户名，命令执行后需要再输入密码，第1个仅指定了远程的目录，文件名字不变，第2个指定了文件名；
                第3,4个没有指定用户名，命令执行后需要输入用户名和密码，第3个仅指定了远程的目录，文件名字不变，第4个指定了文件名；
        * 例子：
                scp /home/space/music/1.mp3 root@www.cumt.edu.cn:/home/root/others/music
                scp /home/space/music/1.mp3 root@www.cumt.edu.cn:/home/root/others/music/001.mp3
                scp /home/space/music/1.mp3 www.cumt.edu.cn:/home/root/others/music
                scp /home/space/music/1.mp3 www.cumt.edu.cn:/home/root/others/music/001.mp3
* 复制目录：
        * 命令格式：
                scp -r local_folder remote_username@remote_ip:remote_folder
                或者
                scp -r local_folder remote_ip:remote_folder
                第1个指定了用户名，命令执行后需要再输入密码；
                第2个没有指定用户名，命令执行后需要输入用户名和密码；
        * 例子：
                scp -r /home/space/music/ root@www.cumt.edu.cn:/home/root/others/
                scp -r /home/space/music/ www.cumt.edu.cn:/home/root/others/
                上面 命令 将 本地 music 目录 复制 到 远程 others 目录下，即复制后有 远程 有 ../others/music/ 目录
======
从 远程 复制到 本地
======
从 远程 复制到 本地，只要将 从 本地 复制到 远程 的命令 的 后2个参数 调换顺序 即可；
例如：
        scp root@www.cumt.edu.cn:/home/root/others/music /home/space/music/1.mp3
        scp -r www.cumt.edu.cn:/home/root/others/ /home/space/music/
最简单的应用如下 :
scp 本地用户名 @IP 地址 : 文件名 1 远程用户名 @IP 地址 : 文件名 2
[ 本地用户名 @IP 地址 :] 可以不输入 , 可能需要输入远程用户名所对应的密码 .
可能有用的几个参数 :
-v 和大多数 linux 命令中的 -v 意思一样 , 用来显示进度 . 可以用来查看连接 , 认证 , 或是配置错误 .
-C 使能压缩选项 .
-P 选择端口 . 注意 -p 已经被 rcp 使用 .
-4 强行使用 IPV4 地址 .
-6 强行使用 IPV6 地址 .
 
注意两点：
1.如果远程服务器防火墙有特殊限制，scp便要走特殊端口，具体用什么端口视情况而定，命令格式如下：
#scp -p 4588 remote@www.abc.com:/usr/local/sin.sh /home/administrator
2.使用scp要注意所使用的用户是否具有可读取远程服务器相应文件的权限。

scp ~/lib/shared/libcycleloadd.so.1 tpss_zs@132.121.92.141:~/lib/shared



http://blog.csdn.net/sanshiqiduer/article/details/1933625
top命令的

http://www.jb51.net/LINUXjishu/57937.html
这个是renice   修改进程nice值的


http://www.cnblogs.com/chengmo/archive/2010/10/15/1851983.html
awk  关联合并文件
http://bbs.chinaunix.net/forum.php?mod=viewthread&tid=1729018

$ cat  file1
23  中西
98  红
34  西瓜
53  巴巴
复制代码
$ cat  file2
巴巴    c
红      b
西瓜    d
中西    f
复制代码
得到
23  f
98  b
34  d
53  c
复制代码

g了一下，明白是awk是顺序处理file1、file2、file3...
所以新手来解释下高手ywlscpl代码
awk 'NR==FNR{a[$1]=$2}NR>FNR{print $1,a[$2]}' file2 file1
复制代码
1、NR=已处理的记录数;FNR= 当前文件处理的记录数,明确了这个，那么处理第一个文件时，NR是等于FNR的，处理第二个文件时，NR>FNR
2、所以高手ywlscpl的代码处理第一个文件file2时，只是数组赋值，因为此时NR没有>FNR,即为：
a[巴巴]=c
a[红]=b
a[西瓜]=d
a[中西]=f
3、继续处理第二个文件file1，这时满足NR>FNR的判断条件，所以打印print $1,a[$2],即为：
print 23,a[中西],a[中西]=d，所以输出是23,f
print 98,a[红],a[红]=b，所以输出是98,b
....................................................34,d
.....................................................53,c


http://scmbob.org/get_longest_and_shortest_line_of_file.html

sed -i  '/demo/d' /usr/local/demo
现在要找出包含"demo"的那行，并将这行完整删除，其他行不动（最好直接向上移动一行补齐），该如何实现呢求解

1). 最短的行：
[Bob]@[Fck_without_U]-> awk '(NR==1||length(min)>length()){min=$0}END{print min}' data   
12  
2). 最长的行：
[Bob]@[Fck_without_U]-> awk '{if (length(max)<length()) max=$0}END{print max}' data   
123456  




http://www.cnblogs.com/ggjucheng/archive/2013/01/13/2858470.html
awk学习
awk -F ':''BEGIN {count=0;} {name[count] = $1;count++;}; END{for (i = 0; i < NR; i++) print i, name[i]}' /etc/passwd
当前环境下有哪些用户

$ awk '/^(no|so)/' test      -----打印所有以模式no或so开头的行。
$ awk '/^[ns]/{print $1}' test       -----如果记录以n或s开头，就打印这个记录。


查看文件头文件字段脚本
head -1 gz.sjz_all_prod.20140701.txt.1 |awk '{print substr($0,2)}'| awk -F'|' '{for(i=1; i<NF; i++){ array[i] = $i;print i" = " array[i];}}'
head -1 sz.ps_serv_disc_tags.201412.txt.10 | tr -s "|" "\n" | cat -n


awk -F"※" '{if(NF < '16') {print $0}}' gz.PS_BASE_SERV_201410.txt

awk -F"※" '{if(NF < '列数') {print $0}}' 文件名

文件里面小于列数则输出。

#
awk -F'|' '{print"insert into sjz_all_prod values ("$1",'\''"$2"'\'',"$4","$8","$9","$10",'\''"$3"'\'');commit;"}' 1.dat > 1.sql;
echo 'commit;'>>1.sql;
cat 1.sql;
#
nohup sqlplus username/password@dbname < stu.sql &

取数据文件字段   插入表。


cat test.txt |awk -F '※' '{if(1) printf("%s※'123'\n",$0)}' > ww.txt      //////在文件后面新增一个字段

cat hz.SJHY_HIST_20141153.txt |awk -F '|' '{printf("%s\n",$11)}' > ww.log

cat sz.ps_serv_first_month_tags.201405.txt |awk -F '|' '{if($14!="0:") printf("%s|%s|%s\n",$1,$13,$14)}' > ww.log
awk  用




http://blog.163.com/yang_jianli/blog/static/1619900062010391127338/

查看机器cpu  内存


http://blog.csdn.net/sea_shore/article/details/6102437
1. 批量删除文件扩展名 
$ ls 
1.txt 2.txt 3.txt 4.txt 
$ rename 's//.txt//' * 
$ ls 
1 2 3 4 
2. 批量添加文件扩展名 
   $ ls 
1 2 3 4 
$ rename 's/$//.txt/' * 
$ ls 
1.txt 2.txt 3.txt 4.txt 
3. 按自己的方式批量重命名文件 
$ ls 
1.ext 2.ext 3.ext 4.ext 
$ rename 's/(/d)/第$1 章/' * 
$ ls 
第 1 章.ext 第 2 章.ext 第 3 章.ext 第 4 章.ext 


rename 'TPSS_SERV_INFO_gz.201404' 'TPSS_SERV_INFO_201404.gz' *


设置当前环境语言
#LANG=en_US
LANG=zh_CN
export LANG
http://hi.baidu.com/lrm928/item/3913d11169efc4ed5e53b1c7


http://www.blogjava.net/jasmine214--love/archive/2011/10/12/361040.html
正则表达式

cycle_id=`echo "set heading off pagesize 0 feedback off verify off echo off\nselect min(cycle_id) from td_b_cycle where use_tag = '0';\nexit" | sqlplus -S $oracle`

set trimout on;
set trimspool on;

浮点型正则：
^\d+\.\d+$
整形和浮点型：^\d+(.\d+)?$
整形正则：
^\d+$
=================================
^[1-9]\d*$　 　 //匹配正整数
^-[1-9]\d*$ 　 //匹配负整数
^-?[1-9]\d*$　　 //匹配整数
^[1-9]\d*|0$　 //匹配非负整数（正整数 + 0）
^-[1-9]\d*|0$　　 //匹配非正整数（负整数 + 0）
^[1-9]\d*\.\d*|0\.\d*[1-9]\d*$　　 //匹配正浮点数
^-([1-9]\d*\.\d*|0\.\d*[1-9]\d*)$　 //匹配负浮点数
^-?([1-9]\d*\.\d*|0\.\d*[1-9]\d*|0?\.0+|0)$　 //匹配浮点数
^[1-9]\d*\.\d*|0\.\d*[1-9]\d*|0?\.0+|0$　　 //匹配非负浮点数（正浮点数 + 0）
^(-([1-9]\d*\.\d*|0\.\d*[1-9]\d*))|0?\.0+|0$　　//匹配非正浮点数（负浮点数 + 0）



tar -cvf - data | gzip > data.tar.gz
gunzip -c builder.tar.Z | tar -xvf -


ps -ef|grep -v grep|grep -E "IncreasesubsSnapshot|DaysStatistician|DataLoader|ResultRecorder|PreResultRecorder|autoctl|application.properties|IlogManage"|awk '{print $2}'|xargs kill -9

杀程序

ps -fu $(whoami)|grep accounting_bill |grep -v grep | awk '{print $2}'|xargs kill -9|sh
杀程序的命令

prtconf|more
查看机器信息

 banner

 du -sm * | sort -n
 查看目录下的文件大小

df -sg
sm
查看当前机器磁盘   按g或者m查看

 perl -pi -ne 's/region=SZ/region=FS/' *.conf

 dbx UserSnapShot64_psn ./../shell/st/core.9175694.04023506
 dbx 程序绝对路径   core文件绝对路径
 where  程序代码 core  的地方

温旭升(温旭升) 11:23:42
cat ib_0804_dg.ok|awk -F '|' '{ if($2!="C" && $2!="B" && $2!="D" && $3!="KC" && $3!="LC" && $3!="NC" && $3!="MC") printf("%s|%s|%s|%s\n",$1,$2,$3,$4);}'> ib_0804_dg.ok.chg
姚文杰(姚文杰) 11:24:10
awk -F\~ '{print $1"|"$2"|"$3"|"$4"|"}' 文件名
姚文杰(姚文杰) 11:24:26
~ 是分隔符
温旭升(温旭升) 11:25:44
awk -F '|'  ---拆分字段
if()  ---过滤记录逻辑

 printf("")---生成新字段格式的文本

-------------------
吴宗灵(匆匆一眨眼、已过三十年) 15:20:13
------------------

替换营销方案串特殊字符
 awk -F\| '{print $9}' ib_cbtm_fixfee.fs.20120801 |sort -u > ib_cbtm_fixfee.fs.20120801.9    
 
 perl -pi -ne "s/,/ /g" ib_cbtm_fixfee.fs.20120801.9    
 
 for i in `cat ib_cbtm_fixfee.fs.20120801.9`
 do
 echo $i
 done |sort -u > fixfee.yxplan

特殊符号^H  ctrl+v+h

[fsng@CXCSCZDZ]/usr1/GDNGBOSS/acctbill/billerase/shell$ w
  04:06PM   up 59 days,  20:49,  1 user,  load average: 1.60, 1.60, 1.61
User     tty          login@       idle      JCPU      PCPU what
fsng     pts/0       02:34PM          0         0         0 w
[fsng@CXCSCZDZ]/usr1/GDNGBOSS/acctbill/billerase/shell$ f
Login                               Name               TTY Idle    When    Site Info
fsng                                    ???            p0         Sun 14:34 
[fsng@CXCSCZDZ]/usr1/GDNGBOSS/acctbill/billerase/shell$ 




bczw:/data/bczw/c++_64:(pfile=bczw_64)>find ./ngnszx -name prefeedeal_grp
./ngnszx/grp/ngzw/chargemgr/recharge/prefeedeal_szx/prefeedeal_grp

find . -name ".sh" | xargs grep -E "gdf"


crontab -l
crontab命令常见于Unix和类Unix的操作系统之中，用于设置周期性被执行的指令



uncompress 对.Z文件进行解压

zcat 
zmore 
zgrep
都是对压缩文件进行查看查询的操作


为什么会出现这种情况呢？原因在于windows上ftp到unix主机的时候，会默认的在行尾加^M。

解决方法整理了一下，大概有下面这四种。
 
1. 在本地打开文件的时候，保存到服务器的时候选择ascii码格式，上传之后就不会出现了。
这种文本编辑工具很多，用ue就ok。
 
2. unix上面使用vi打开文件，在编辑的时候使用替换命令，如下：
:%s/^M//g    (全文替换^M为空)
 
3. 使用强大的sed命令，组合参数实现替换。如下：
sed 's/^M$//g > newfilename
 
4. 使用unix上面的工具，unix2dos和dos2unix。
使用方法如下：unix2dos filename1 filename2
注意：有些机器上是没有安装这个工具的，那就不能用这个办法了。
注2：^和M作为特殊字符，如何打印出来？
      ^：ctrl+v
      M：ctrl+m
01-.tar格式
解包：[＊＊＊＊＊＊＊]$ tar xvf FileName.tar
打包：[＊＊＊＊＊＊＊]$ tar cvf FileName.tar DirName（注：tar是打包，不是压缩！）

02-.gz格式
解压1：[＊＊＊＊＊＊＊]$ gunzip FileName.gz
解压2：[＊＊＊＊＊＊＊]$ gzip -d FileName.gz
压 缩：[＊＊＊＊＊＊＊]$ gzip FileName

03-.tar.gz格式
解压：[＊＊＊＊＊＊＊]$ tar zxvf FileName.tar.gz
压缩：[＊＊＊＊＊＊＊]$ tar zcvf FileName.tar.gz 

04-.bz2格式
解压1：[＊＊＊＊＊＊＊]$ bzip2 -d FileName.bz2
解压2：[＊＊＊＊＊＊＊]$ bunzip2 FileName.bz2
压 缩： [＊＊＊＊＊＊＊]$ bzip2 -z FileName

05-.tar.bz2格式
解压：[＊＊＊＊＊＊＊]$ tar jxvf FileName.tar.bz2
压缩：[＊＊＊＊＊＊＊]$ tar jcvf FileName.tar.bz2 DirName

06-.bz格式
解压1：[＊＊＊＊＊＊＊]$ bzip2 -d FileName.bz
解压2：[＊＊＊＊＊＊＊]$ bunzip2 FileName.bz

07-.tar.bz格式
解压：[＊＊＊＊＊＊＊]$ tar jxvf FileName.tar.bz

08-.Z格式
解压：[＊＊＊＊＊＊＊]$ uncompress FileName.Z
压缩：[＊＊＊＊＊＊＊]$ compress FileName

09-.tar.Z格式
解压：[＊＊＊＊＊＊＊]$ tar Zxvf FileName.tar.Z
压缩：[＊＊＊＊＊＊＊]$ tar Zcvf FileName.tar.Z DirName

10-.tgz格式
解压：[＊＊＊＊＊＊＊]$ tar zxvf FileName.tgz

11-.tar.tgz格式
解压：[＊＊＊＊＊＊＊]$ tar zxvf FileName.tar.tgz
压缩：[＊＊＊＊＊＊＊]$ tar zcvf FileName.tar.tgz FileName

12-.zip格式
解压：[＊＊＊＊＊＊＊]$ unzip FileName.zip
压缩：[＊＊＊＊＊＊＊]$ zip FileName.zip DirName

13-.lha格式
解压：[＊＊＊＊＊＊＊]$ lha -e FileName.lha
压缩：[＊＊＊＊＊＊＊]$ lha -a FileName.lha FileName

14-.rar格式
解压：[＊＊＊＊＊＊＊]$ rar a FileName.rar
压缩：[＊＊＊＊＊＊＊]$ rar e FileName.rar     
解压后请将rar_static拷贝到/usr/bin目录（其他由$PATH环境变量
指定的目录也行）：[＊＊＊＊＊＊＊]$ cp rar_static /usr/bin/rar



1. gzip压缩文件的生成 tar -zcvf <压缩文件名>.tar.gz <要压缩的文件夹或者文件名>
复制代码-z表明创建zip压缩文件，后面的后缀一定要是tar.gz 
-c创建打包文件
-v显示压缩过程
-f归档名

示例：桌面有一名为User_Guide.pdf 的文件，试生成压缩为名为test 的gzip文件
进终端->cd ~/Desktop 切换到桌面目录 -> tar -zcvf test.tar.gz User_Guide.pdf 

2. 多文件的zip压缩
可以创建一个文件夹，把文件放进去压缩，或者采用通配符。比如要压缩 .jpg 文件，那么可以用 *.jpg指代该目录下的所有jpg文件

3. 本文重点。文件分卷压缩 split -b <分卷大小> <要拆分的文件名> <分卷名前缀>
复制代码示例：将1.中建立的test.tar.gz 拆分为数个大小不超过900k的文件
进入终端并进入桌面所在目录。 split -b 900k test.tar.gz splt.tar.gz. 
复制代码注意后面的 split.tar.gz. 以"."结尾的，这样拆分的文件就得到 split.tar.gz.aa split.tar.gz.ab....否则得到的是 xaa, xab, xac这样的文件

如果先建立一个压缩文件，再进行拆分的话，虽然可行，但是多少有些不方便。现在用 " | "通道将两个命令一同执行 tar -zcvf - User_Guide.pdf  | split -b 900k - splt.tar.gz.
复制代码这里需要注意的是在原文件和分卷压缩前缀前面都有一个用空格隔开的 "-" ，这个 - 的意义就是指代前者生成的gzip文件以及后者将要分割的目标文件。也就是说这个 - 可以看作一种缓存，将生成的gzip暂时放在缓存里用 - 指代以方便后续的调用。

4. 分卷压缩文件的合并
十分简单，用cat命令合并文件（cat也可用于文本文件的合并），用通配符指定要合并的文件即可
接上例。生成了 splt.tar.gz.aa ~~~~ splt.tar.gz.ad 共四个文件，同样将终端定位到桌面目录下 cat split.tar.gz.a*>new.tar.gz
复制代码执行后即可看到桌面多出一个new.tar.gz 的压缩文件
类似3.当中提到的，这条合并命令一样可以用 | 在一条命令内实现“合并+解压”的任务。 cat split.tar.gz.a* | tar -zxv
复制代码注意这里两步执行的时候同样用到了类似上面的缓存操作，所以并不需要指定合并后的压缩文件的具体名称，后面的tar命令也不需要加上-f参数指定名称了。


prtconf  查看小型机的系统配置信息(机器型号、处理器信息、内存大小、IP地址、卷组等)

uname -a  命令参数snlrvmaxupfFMWS:T:L  可查看机器名、型号、OS版本等信息
oslevel -r   查看OS版本

uptime  查看系统已启动时间
w  当前登陆用户
who  当前登陆用户


lsattr -E -l sys0 -a realmem  查看物理内存

存储相关信息
lspv  列出物理磁盘
lspv PVNAME  查看指定物理磁盘信息

lsvg  列出所有注册的卷组
lsvg -o  列出活动卷组

lsvg VGNAME  查看每个物理分区大小，卷组总大小，空闲大小等信息
lsvg -l VGNAME  列出卷组上的逻辑卷

lslv LVNAME  查看逻辑卷信息

df -g  列出当前已挂载的文件系统

varyonvg vgname  激活卷组
varyoffvg vgname  释放卷组


lsfs -q  查看文件系统类型信息

查看CPU、磁盘、内存使用情况
topas
 h 显示有效命令
  常用
 c 切换CPU详细
 d 切换磁盘详细
 p 切换进程详细

http://hi.baidu.com/enjinkuo/item/80ba4d1899d8ae406826bb00

2. crontab -d [username]

删除用户目前的任务 
3. crontab-c dir- 
指定crontab的目录 

4. 如果想添加一个任务或想编辑任务 使用
crontab -e 命令，进入一个VI的编辑界面，既可以添加或修改任务了 

时间说明 
*　　*　　*　　*　　*　　command
分　时　日　月　周　命令 
第1列表示分钟1～59 每分钟用*或者 */1表示
第2列表示小时1～23（0表示0点）
第3列表示日期1～31
第4列表示月份1～12
第5列标识号星期0～6（0表示星期天）
时间部分
* 逗号(',') 指定列表值。如: "1,3,4,7,8"
* 中横线('-') 指定范围值 如 "1-6", 代表 "1,2,3,4,5,6"
* 星号 ('*') 代表所有可能的值 

crontab命令的功能是在一定的时间间隔调度一些命令的执行。通常这些要运行的命令放在crontab文件中，该文件为/usr/spool/cron/crontabs下面与用户名相同的文件，或在每次执行时不使用该文件名直接使用crontab -e 指令。命令执行默认的结果，无论是标准输出还是错误输出，都将以邮件形式发给用户。

 crontab命令有三种形式的命令行结构： 
 crontab [cronfile] 
 crontab [-e|-l|-r] 
 crontab -l -u [-e|-l|-r] 

　　 相关文件目录 
 /usr/lib/cron main cron directory 
 /usr/spool/cron/crontabscrontab directory 
 /usr/lib/cron/cron.allowlist of allowed users 
 /usr/lib/cron/cron.deny list of denied users 
 /usr/lib/cron/queuedefs cron data file 

 1) crontab [cronfile] 
 cronfile是命令文件的名字。如果在命令行中指定了这个文件，那么执行crontab命令，则将这个文件拷贝到crontabs目录下；如果在命令行中没有制定这个文件，crontab命令将接受标准输入（键盘）上键入的命令，并将他们也存放在crontab目录下。（不建议使用该方式，如果用crontab cronfile ，将会把原来的已经提交的cron作业删除） 
 cronfile 是具有一定格式的普通文件，在文件中可以包含多余一个的作业信息，每个作业作为一个登记项，独占一行，用空格分开的6个字段，前五个字段可以取整数值，指定何时开始工作，第六个域是字符串，称为命令字段，其中包括了crontab调度执行的命令。
crontab文件语法  
* * * * * command to be executed  
- - - - -  
| | | | |  
| | | | +----- 星期 (1 - 7) (monday = 1)  
| | | +------- 月 (1 - 12)  
| | +--------- 天 (1 - 31)  
| +----------- 时 (0 - 23)  
+------------- 分 (0 - 59) 
 2) -l 
　　 显示已经提交的cron 作业 
 3）-e 
　　 对已经提交的cron 作业编辑，或添加，删除作业建议使用该方式添加cron作业，相比手工修改/usr/spool/cron/crontabs/username文件，使用crontab -e 可以对提交的作业进行语法检查，如果没有按照规定6个字段提交作业，会提示相应错误信息。如果手工对/usr/spool/cron/crontabs/username 编辑，为确保作业提交可按照以下步骤执行用crontab -e 编辑该文件 :x存盘退出或用ps 命令查找cron进程，用kill 杀下/etc/cron进程， rm /usr/lib/cron/FIFO;/etc/cron 
　　 注释： /usr/lib/cron/FIFO，当新的作业提交由crontab完成时，一个发送消息到cron守护进程的命令管道。 
 4) -r 删除当前已经提交的cron 作业 
 5) -u user 对指定用户的cron 作业进行维护。