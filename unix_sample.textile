grep -E 'word1.*word2|word2.*word1' "$@"
************************************************

to set  current working directory as ur prompt

PS1="[\d \t \u@\h:\w ] $ "

********************************************
zmore file.gz

*************************
vi commandss

set list
set nolist
*******************************************************


$ cat file1
123$ty5%98&0asd
1@356fgbv78
09*&^5jkns43(

$ sed "s/[^a-z|0-9]//g;" file1 > file2
$
$ cat file2
123ty5980asd
1356fgbv78
095jkns43

-----------------------------------------

search and replace the string :%s/old/new/g

seach and replace the date  :%s/2013\/09\/18/2013-09-18/g


-----------------------------------------------------------

find . -type f -print0 | xargs -0 grep -l "FACT_SHC_CDS_DLY_FS_FCS_SLS.sql"

	

--------------------------------------------------------------------
orchadmin :

export DSHOME=$(cat /.dshome)
. $DSHOME/dsenv

export LD_LIBRARY_PATH=$APT_ORCHHOME/lib
export APT_CONFIG_FILE=$DSHOME/../Configurations/default.apt
export PATH=$DSHOME/bin:$APT_ORCHHOME/bin:/$PATH
------------------------------------------------------
List empty files in dierectory 

ls -l | awk ' { if ($5 == 0) print $9 }'
find . -type f -empty



________________________________________________
echo | mutt -a testmail2.sh schevva@mail.com

------------------------------------------------

second and thrid higest sal in unix

#!/bin/sh
Col=$(cat "$1" l sed -n '1p' l awk -F "," ' { for (i=1;i<=NF;i++)
if($i=="sal")
print i}')

cat "$1" l sort -t, -k"$Col"nr l sed -n '2,3p'


---------------------------------------------------------
Initial Upgrade – GUI initiation:
P:\KIS\CONTROL-M\8.0\Control-M V8 Docs\BMC Control-M Workload Automation_v8.0.00.docx



------------------------------------------------
date=01140028-01yymmdd

-------------------------------------------------------------------
 cat Claim_RMIS|cut -d "|" -f 138 |sort |uniq -d |wc -l
 1266  cd
 1267  pwd
 1268  ls -lrt
 1269  more load2.txt
 1270  ls lrt
 1271  vi sort
 1272  cat sort |sort |uniq -c
 1273  cd ..
 1274   cat Claim_RMIS|cut -d "|" -f 138 |sort |uniq -c |more
 1275   cd -
 1276   cat Claim_RMIS|cut -d "|" -f 138 |sort |uniq -c |more
 1277   cat Claim_RMIS|cut -d "|" -f 138 |sort |uniq >123
 1278  more 123 |wc -l
 1279   cat Claim_RMIS|cut -d "|" -f 138 |sort |uniq -c >1234
 1280   cat Claim_RMIS|cut -d "|" -f 138 |sort |uniq -d >12345
 1281  wc -l 1234
 1282  wc -l 12345
 1283  more 12345
 1284   cat Claim_RMIS|cut -d "|" -f 138 |sort |uniq -d
 1285  cd /di/data/corparp/inbound/lp_rptg/
 1286  ls -lrt
 1287  hostname
 1288   cat Claim_RMIS|cut -d "|" -f 138 |sort |uniq -d
 1289   cat Claim_RMIS|cut -d "|" -f 138 |sort |uniq -d |wc -l
 1290  cd -
 1291  ls -lrt
 1292  more 12345
 1293  cd -
 1294  ls -lrt
 1295  cat Claim_RMIS |grep a0CC000000V6wwmMAB
 1296  vi Claim_RMIS
 1297   cat Claim_RMIS|cut -d "|" -f 138 |sort |uniq -d |wc -l
 1298  more Claim_RMIS
 1299  more Claim_RMIS |grep RMI
 1300  head -1 Claim_RMIS |grep RMI
 1301  vi Claim_RMIS
---------------------------------------------------

paste start_time.txt end_time.txt| cut -f 1,2 >start_end_time.txt

------------------------------------

find . -type f -print | while read file; do year=`date -r "$file" "+%Y"`; if [ $year == 2017 ] ; then dest="/home/auto/schevva/mma_2016/mma2017" ;  cp  -p "$file" "$dest" ; else echo "no files" ; fi  done 

find . -type f -print | while read file; do year=`date -r "$file" "+%Y%b"`; if [ $year == 2016Jul ] ; then dest="/home/auto/schevva/mma_2016/jul16/" ;  cp  -p "$file" "$dest" ; else echo "no files" ; fi  done


----------------------------------
/di/Projects/di_utils/bin/archive_file.ksh -f /home/auto/schevva/mma_2016/*.gz  -t /home/auto/schevva/mma_2016/archive_mma/ -p 60



find /di/data/bi_ext/outbound/APT/archive -maxdepth 1 -type f -name "$purge_pattern" -mtime +$purge_time


/di/Projects/di_utils/bin/archive_file.ksh -f /di/data/bi_ext/outbound/APT/apt_*.gz  -targetdir /di/data/bi_ext/outbound/APT/archive -p 720


find . -maxdepth 1 -type f  -mtime +365 -exec rm -f {} \;
--------------------------------------------------

VI Editor Tips:
---For example, if you want to copy the contents of the file "peach" into the file "fruit," you would first position the cursor to the desired line in "fruit" and then type

:r peach


---For example, to append the contents of a currently open file named "pear" to the file named "apple," type

:w>> apple
-----------------------------------------------------------------------------------


count=$(echo "SELECT '>'||COUNT(*) FROM YOUR_DBNAME.YOUR_TABLENAME" | bteq .LOGON ${HOST}/${USER},${PASSWORD} 2>&1 |grep '^>' |sed -e "s/^>//");

--------------------------------------------------------
find . -type f -print0 | xargs -0 grep -l "LDM_PosTranDtl_list"
-------------------------------------------------------------
There are several ways to translate a file between ASCII CR+LF (DOS/Windows) and LF (Unix) newlines. The following are different options to remove, convert or translate the ^M characters:

The simplest solution, use the dos2unix command (sometimes named fromdos, d2u or unix2dos):
dos2unix filename

Use the stream editor sed:
sed -e "s/\^M//" filename > newfilename
Note: To enter ^M, type CTRL-V + M. That is, hold down the CTRL key then press V and M in succession.

You can also use vi:
Inside vi [in ESC mode] type: :%s/^M//g
Note: To enter ^M, type CTRL-V + M. That is, hold down the CTRL key then press V and M in succession.
----------------------------------------------------------------------------------------------------

Connecting via SSH to your server
Browse to your user directory with the following command:
cd ~
Create a .vimrc file with the following command:
vi .vimrc
Click i for insert mode.
Type the following command below to enable syntax and give a specific colorscheme. This example uses the desert colorscheme:
syntax on

colorscheme desert
Hold Shift and hit : then type wq to save and quit the file.
You should now be able to use vi and the colorscheme you choose to edit files on your Grid.
-------------------------------------------------------
sed: Remove All Except Digits (Numbers) From Input
in Categories BASH Shell, CentOS, Debian / Ubuntu, FreeBSD, Linux, RedHat and Friends, Suse, Ubuntu Linux, UNIX last updated August 19, 2009

How do I remove all (text, special characters, white spaces, tabs etc) from my text file (input) except numbers (digits) using sed command?

You need to use simple regular expression to remove all but numbers from the input. For example, ‘s/^[0-9]*//g’ will remove all but numbers from the input. Type the following command:
$ echo 'This is a test. 123456789 and 2nd number is 34. 3M3i4x5' | sed 's/[^0-9]*//g'

You can remove all except digits from a text file:

sed 's/[^0-9]*//g' input.txt
sed 's/[^0-9]*//g' input.txt > output.txt
sed -i 's/[^0-9]*//g' input.txt
---------------------------------
