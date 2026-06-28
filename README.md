#!/usr/bin/env bash
############################################
##        H.ESMAEILI  2026/06/17          ##
##		  Version.2   2026/06/27          ##
############################################

export ORACLE_BASE=/u01/app/oracle
export ORACLE_HOME=$ORACLE_BASE/product/11.2.0/db
export ORACLE_SID=DOP2
export PATH=$PATH:$ORACLE_HOME/bin:/usr/sbin
export LD_LIBRARY_PATH=$ORACLE_HOME/lib
export NLS_LANG=AMERICAN_AMERICA.AR8MSWIN1256
#export TNS_ADMIN=/u01/app/oracle/product/19c/db/network/admin
export LD_LIBRARY_PATH=$ORACLE_HOME/lib
############################################################################################

####  create or replace directory PUMP_DAILY as '/home/oracle/hamed/EXP_DAILY/';
####  create or replace directory PUMP_WEEKLY as '/home/oracle/hamed/EXP_WEEKLY/';
####  create or replace directory PUMP_HOUR as '/home/oracle/hamed/EXP_HOUR/';

############################################################################################

clear
set -u
set -o pipefail
skip=0
case "$1" in
    -h)
        TYPE="HOUR"
        DIRECTORY="DIRECTORY=PUMP_HOUR"
        CONTENT=""
        EXTRA="parallel=4 cluster=n compression=all exclude=statistics data_options=xml_clobs"
        BACKUP_ROOT="/home/oracle/hamed/EXP_HOUR"
        BACKUP_DIR="$BACKUP_ROOT/$(date +%F_%H-%M)"
        RETENTION=10
        ;;

    -d)
        TYPE="DAILY"
        DIRECTORY="DIRECTORY=PUMP_DAILY"
        CONTENT="CONTENT=DATA_ONLY"
        EXTRA="parallel=4 cluster=n compression=all exclude=statistics data_options=xml_clobs"
        BACKUP_ROOT="/home/oracle/hamed/EXP_DAILY"
        BACKUP_DIR="$BACKUP_ROOT/$(date +%F_%H)"
        RETENTION=10
        ;;

    -w)
        TYPE="WEEKLY"
        DIRECTORY="DIRECTORY=PUMP_WEEKLY"
        CONTENT="CONTENT=METADATA_ONLY"
        EXTRA="parallel=4 cluster=n compression=all exclude=statistics data_options=xml_clobs"
        BACKUP_ROOT="/home/oracle/hamed/EXP_WEEKLY"
        BACKUP_DIR="$BACKUP_ROOT/$(date +%F)"
        RETENTION=30
        ;;

    help)
        echo
        echo "Usage:"
        echo "  $0 -h    Hourly Backup"
        echo "  $0 -d    Daily Backup"
        echo "  $0 -w    Weekly Backup"
        exit 1
        ;;
esac

PARFILE_DIR="$BACKUP_ROOT"
RUN_LOG_DIR="$BACKUP_ROOT/log"
DATE=$(date +%F_%H-%M)


BLINK='\033[5m'
GREEN='\033[1;32m'
NC='\033[0m'
YELLOW='\033[1;33m'
BOLD='\033[1m'
BLUE='\033[1;34m'
RED='\033[1;31m'

START_ALL=$(date +%s)

mkdir -p "$RUN_LOG_DIR"/error
>$RUN_LOG_DIR/error/error_exp_"$(date '+%Y%m%d')".log
mkdir -p "$RUN_LOG_DIR"

if [ ! -d "$PARFILE_DIR" ]; then
 echo "Parfile directory does not exist: $PARFILE_DIR"
exit 1
fi

shopt -s nullglob

mkdir -p $BACKUP_DIR

parfiles=("$PARFILE_DIR"/*.par)
if [ ${#parfiles[@]} -eq 0 ]; then
 echo "No .par files found in: $PARFILE_DIR"
 exit 0
fi


for parfile in $(printf "%s\n" "${parfiles[@]}" | sort); do
base_name="$(basename "$parfile" .par)"
timestamp="$(date '+%Y%m%d_%H%M%S')"
run_log="$RUN_LOG_DIR/${base_name}_${timestamp}.log"

echo -e "${NC}Starting export: $parfile"|tee -a "$run_log"
echo "Start time: $(date)" |tee -a "$run_log"

expdp "'/ as sysdba'" "$DIRECTORY" "$CONTENT" "$EXTRA" parfile="$parfile" >> "$run_log" 2>&1
status=$?

echo "End time: $(date)" |tee -a "$run_log"
echo "Exit status: $status" |tee -a "$run_log"

#if [ $status -ne 0 ]; then
# echo "Export failed for: $parfile"
# echo "See log: $run_log"
# exit "$status"
#fi

if [ $status -ne 0 ]; then
 echo -e  "${BLINK}${YELLOW}Export failed for:${NC} $parfile"|tee -a "${run_log}"
 echo "See log: $run_log" |tee -a "$run_log"
 mkdir -p "$RUN_LOG_DIR/error/"
 echo $parfile >> "$RUN_LOG_DIR/error/error_exp_"$(date '+%Y%m%d')".log"
 echo -e "${GREEN}${BLINK}Skipping to next parfile...${NC}"|tee -a "$run_log"
 echo -e "${YELLOW}${BOLD}-------------------------------------------${NC}"
skip=1
 continue
fi

echo -e "Export completed successfully ${YELLOW}${parfile}${NC}"
echo -e "-----------------------------------------------------------"
done

if [ $skip -ne 0 ];then
echo -e "${BLINK}${YELLOW}${BOLD}EXPORTS COMPLETED SUCCESSFULLY WITH SOME ERRORS:( ${NC}"
echo -e "${BLUE}List of parfile failed at $RUN_LOG_DIR/error/error_exp_"$(date '+%Y%m%d')".log${YELLOW}"
cat $RUN_LOG_DIR/error/error_exp_"$(date '+%Y%m%d')".log
echo -e "${BLUE}${BOLD}All logs at ${YELLOW}ll -ltrn ${RUN_LOG_DIR}${NC}"
else
echo -e "${BLINK}${GREEN}${BOLD}ALL EXPORTS COMPLETED SUCCESSFULLY:)${NC}"
echo -e "${BLUE}${BOLD}All logs at ${YELLOW}ll -ltrn ${RUN_LOG_DIR}${NC}"
fi

END_ALL=$(date +%s)
ELAPSED=$((END_ALL-START_ALL))
echo -e "${GREEN}Total runtime: ${ELAPSED} sec${NC}"

mv $PARFILE_DIR/*.dmp $BACKUP_DIR
mv $PARFILE_DIR/*.log $BACKUP_DIR

#RMDAY=`perl -MPOSIX -e 'print strftime("%F*",localtime(time-86400*10))'`
#RMDAY=`perl -MPOSIX -e 'print strftime("%F*",localtime(time-86400*$RETENTION))'`  
#echo "$RMDAY"
#/bin/rm -rf $PARFILE_DIR/*$RMDAY*  

find "$BACKUP_ROOT" \
    -mindepth 1 \
    -maxdepth 1 \
    -type d \
    -mtime +$RETENTION \
    -print \
    -exec rm -rf {} +

rm -f $PARFILE_DIR/export.log
