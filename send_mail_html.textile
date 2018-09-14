#/bin/bash
#data_dir="/home/auto/usr/lean_sh/alex_eadp"
data_dir="/home/auto/usr/"
cd $data_dir
#----------------> Mail Template append to the Mail.txt file  <----------------------#
echo "Start the HTML"
echo "<!DOCTYPE html>" > Mail1.txt
echo "<html><head>" >> Mail1.txt
echo "<style type=\"text/css\">" >> Mail1.txt
echo "table {border-collapse:collapse;}" >> Mail1.txt
echo "table, td, th {border:1px solid black;}" >> Mail1.txt ##
echo "table, td, th {td font-family:\"Arial Black\",Gadget,sans-serif;}" >> Mail1.txt
echo "table, td {font-size:95%;}" >> Mail1.txt
echo "td {text-align:center;}" >> Mail1.txt
echo "</style>" >> Mail1.txt
echo "</head><body text=\"Black\">" >> Mail1.txt
echo "<p style=\"font-size:15px;\">" >> Mail1.txt
echo "  " >> Mail1.txt
echo "<FONT FACE="verdana" size="2">Please direct your queries about this report to <font color=blue>abc@gmail.com</font><br>">>Mail1.txt
echo "<FONT FACE="verdana" size="2">Below is the status for Teradata Loads for  `date +%m/%d`">>Mail1.txt
echo "</p></pre>" >> Mail1.txt
#echo "<table width ="1000" border=\"2\">" >>Mail1.txt
#echo "<tr><FONT FACE="verdana" size="2"><td><font color="Green"><b>"   ETL Load Name   "</td><td><font color="Green"><b>"   Job Name   "</td><td><font color="Green"><b>"   Scheduled Start Time   "</td><td><font color="Green"><b>"   Scheduled Finish Time   "</td><td><font color="Green"><b>"   Actual Start Time   "</td><td><font color="Green"><b>"   Actual Finish Time   "</td><td><font color="Green"><b>"  Job Status  "</td></tr>">>Mail1.txt
echo "ETL Load Name|Job Name|Scheduled Start Time|Scheduled Finish Time|Actual Start Time|Actual Finish Time|Job Status">Final.txt
DAY=`date -d today|cut -d " " -f1`
#----------------------> To get the Control M Jobs Start Time and End Time from the given jobs list in ctm_jobs.txt<-----------------------#
while read -r etl line time1 time2 load1 
do 
f=$(cat /opt/ctmagent/ctmag/ctm/proclog/daily_ctmag_`date  +%Y%m%d`.log |grep $line|grep  "STARTED")
g=$(cat /opt/ctmagent/ctmag/ctm/proclog/daily_ctmag_`date  +%Y%m%d`.log |grep $line|grep  "ENDED OK")
f=$(cat /opt/ctmagent/ctmag/ctm/proclog/daily_ctmag_`date  +%Y%m%d`.log |grep $line|grep  "STARTED")
g=$(cat /opt/ctmagent/ctmag/ctm/proclog/daily_ctmag_`date  +%Y%m%d`.log |grep $line|grep  "ENDED OK")
a=$(echo $f|cut -d " " -f2|cut -c 1-4)
b=$(echo $g|cut -d " " -f2|cut -c 1-4)
if [[ $a == "" ]] && [[ $b == "" ]]
     then
       g=$(echo "<span style=\"background-color:#C0C0C0;color:black\">"  Waiting  "</span>")
       g1=Waiting 
   elif [[ $a != "" ]] && [[ $b != "" ]]
     then
        g=$(echo "<span style=\"background-color:#19F136;color:black\">"  Completed  "</span>")
        g1=Completed
   elif [[ $a != "" ]]
     then
        g=$(echo "<span style=\"background-color:Yellow;color:black\">"  Running  "</span>")
        g1=Running
   else
        g=$(echo "Still waiting")
        g1=Still Waiting
fi
#l1=$(echo $time2|sed 's/://'|sed 's/^0*//')

#if [[ "$b" != "" ]] then
#if [ "`echo $b|sed 's/^0*//'`" -le "$l1" ] then SLA=$(echo "<span style=\"background-color:#19F136;color:black\">"  Meets SLA  "</span>")
#else SLA=$(echo "<span style=\"background-color:Red;color:black\">"  Missed SLA  "</span>") fi else SLA=$(echo "") fi

c=$(date -d $a +%H:%M 2>/dev/null)
d=$(date -d $b +%H:%M 2>/dev/null) 
  # echo "Job:$line Start Time:$a End Time:$b Status:$g"


if [[ $load1 == "EADP_HEAD" ]]
then
echo "<table style="width:100%" border=\"2\">" >>Mail1.txt
echo "<tr><FONT FACE="verdana" size="5"><td><font color="Green" text-align:"center"><b>"  Load Status "</tr></table>">>Mail1.txt
echo "<table  style="width:100%" border=\"2\">" >>Mail1.txt
echo "<tr><FONT FACE="verdana" size="2"><td><font color="Green"><b>"   ETL Load Name   "</td><td><font color="Green"><b>"   Job Name   "</td><td><font color="Green"><b>"   Scheduled Start Time   "</td><td><font color="Green"><b>"   Scheduled Finish Time   "</td><td><font color="Green"><b>"   Actual Start Time   "</td><td><font color="Green"><b>"   Actual Finish Time   "</td><td><font color="Green"><b>"  Job Status  "</td></tr>">>Mail1.txt
echo "<tr><FONT FACE="verdana" size="2"><td>$etl</td><td>$line</td><td>$time1</td><td>$time2</td><td>$c</td><td>$d</td><td>$g</td></tr>">>Mail1.txt
else
echo "<tr><FONT FACE="verdana" size="2"><td>$etl</td><td>$line</td><td>$time1</td><td>$time2</td><td>$c</td><td>$d</td><td>$g</td></tr>">>Mail1.txt
fi


#echo "<tr><FONT FACE="verdana" size="2"><td>$etl</td><td>$line</td><td>$time1</td><td>$time2</td><td>$c</td><td>$d</td><td>$g</td></tr>">>Mail1.txt
echo "$etl|$line|$time1|$time2|$c|$d|$g1">>Final.txt
done <$data_dir/ctm_jobs1.txt

echo "</table>">>Mail1.txt
echo "<p><br></p>">>Mail1.txt
echo "<FONT FACE="verdana" size="2"><span style=\"background-color:#C0C0C0;color:black\">Grey      </span> - The job is in waiting state.<br>">>Mail1.txt
echo "<FONT FACE="verdana" size="2"><span style=\"background-color:Yellow;color:black\">Yellow  </span> - The job is in running state.<br>">>Mail1.txt
echo "<FONT FACE="verdana" size="2"><span style=\"background-color:Green;color:black\">Green    </span> - The job is finished.">>Mail1.txt
echo "</p>" >> Mail1.txt
echo "</body></html>" >> Mail1.txt 

var_date=`date +%m/%d-%H:%M`

MAILFROM="abc@gmail.com"

MAILTO="abc@gmail.com," ## you can put multiple emails separated by comma.

SUBJECT="   Data Load Status as of $var_date ET "
#---------------> Send the email<----------------------------------------#
(echo "From: ${MAILFROM}"
echo "To: ${MAILTO}"
echo "Subject: $SUBJECT"
echo "Content-Type: text/html"
#cat  $data_dir/Mail.txt <<EOF) | /usr/sbin/sendmail  -t `echo "${MAILTO}"`
cat  $data_dir/Mail1.txt <<EOF) | /usr/sbin/sendmail  -t "abc@gmail.com"
EOF
### sample file ## 
EADP__PosTranDtl LDM_PosTranDtl_Table_Delete_Load 09:00 10:00 EADP_HEAD
EADP_PosTranDtl LDM_KMT_PosTranDtl_Table_Delete_Load 09:30 10:30 EADP
EADP_SEARSPTD LDM_EADP_PTD_Materialized_Table 09:00 10:00 EADP
EADP__PTD LDM_EADP_KMT_PTD_Materialized_Table 09:00 10:00 EADP
EADP__Summary EADP_SRS_DlyLocnG1_Summary 11:00 11:45 EADP
EADP__Summary EADP_KMT_DlyLocnG1_Summ_Insert 11:00 11:45 EADP
