/opt/IBM/Engine/InformationServer/Server/DSEngine/bin
 
 ./dsjob -run -mode NORMAL -warn 0 -jobstatus str_item copy_duplicates 

 
  DSHOME=/opt/IBM/Engine/InformationServer/Server/DSEngine 
  export DSHOME
  echo $DSHOME
  
   echo $APT_ORCHHOME
   
   APT_ORCHHOME=/opt/IBM/Engine/InformationServer/Server/PXEngine
 export APT_ORCHHOME
 
 
  export PATH=$PATH:$APT_ORCHHOME/bin
 
  . $DSHOME/dsenv
  
  

DSHOME=/opt/IBM/Engine/InformationServer/Server/DSEngine ;export DSHOME ;echo $DSHOME 

APT_ORCHHOME=/opt/IBM/Engine/InformationServer/Server/PXEngine;export APT_ORCHHOME ;echo $APT_ORCHHOME

ODBCINI=$DSHOME/.odbc.ini; export ODBCINI ; HOME=${HOME:-/}; export HOME    

export PATH=$PATH:$APT_ORCHHOME/bin  ;
  
  . $DSHOME/dsenv
 
 cd  /opt/IBM/Engine/InformationServer/Server/DSEngine/bin
now you can excute ds job commands  
./dsjob -ljobs planiplan  
 
 cd /opt/IBM/Engine/InformationServer/Server/DSEngine/bin 
 while read line 
 do 
 
 ./dsjob -jobinfo corp $line >>~/projdsx_all/corparp_jobstatus.txt 

done < projdsx_all/corparp
