### systemd based environments

Create two files named `airflow-webserver.service` and `airflow-scheduler.service`, (all the paths below are dummy and the values inside <> are placeholders)    

`airflow-webserver.service`      

      [Unit]
      Description=Airflow webserver daemon
      After=network.target redis.service
      Wants=redis.service

      [Service]
      Environment="PATH=~/.local/share/virtualenvs/<venv_name>/bin/:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin"
      Environment="AIRFLOW_HOME=/path/to/bhavcopy-searchified/airflow"
      User=<user>
      Group=<group>
      WorkingDirectory=/path/to/bhavcopy-searchified/scraper
      Type=simple
      ExecStart=/usr/local/bin/pipenv run airflow webserver --port 8081
      Restart=always
      RestartSec=5s

      [Install]
      WantedBy=multi-user.target

`airflow-scheduler.service`      

      [Unit]
      Description=Airflow scheduler daemon
      After=network.target redis.service
      Wants=redis.service

      [Service]
      Environment="PATH=~/.local/share/virtualenvs/<venv_name>/bin/:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin"
      Environment="AIRFLOW_HOME=/path/to/bhavcopy-searchified/airflow"
      User=<user>
      Group=<group>
      WorkingDirectory=/path/to/bhavcopy-searchified
      Type=simple
      ExecStart=/usr/local/bin/pipenv run airflow scheduler
      Restart=always
      RestartSec=5s

      [Install]
      WantedBy=multi-user.target

* Now put following in `scheduler/init_airflow.sh`

      sudo cp airflow-webserver.service /etc/systemd/system/airflow-webserver.service
      sudo cp airflow-scheduler.service /etc/systemd/system/airflow-scheduler.service
      sudo systemctl enable airflow-webserver.service
      sudo systemctl enable airflow-scheduler.service
      
      sudo systemctl daemon-reload
      
      sudo systemctl start airflow-webserver.service
      sudo systemctl start airflow-scheduler.service

### SysV based environments

Create two files named `airflow-webserver` and `airflow-scheduler`, (all the paths below are dummy and the values inside <> are placeholders)    

`airflow-webserver`

      #!/bin/bash

      EXEC_SCRIPT=/usr/local/bin/pipenv
      CMDNAME=`basename $0`
      LOG_DIR=/var/log/airflow
      PID_DIR=/var/run
      PID_FILE="$PID_DIR"/airflow_webserver.pid
      LOG_FILE="$LOG_DIR"/webserver.log
      PORT=8081
      RUN_USER=<user>

      if ! grep "^$RUN_USER:" /etc/passwd > /dev/null
      then
        echo "no user : $RUN_USER"
        exit
      fi

      test -d $LOG_DIR || mkdir $LOG_DIR; chmod -R 777 $LOG_DIR

      RETVAL=0

      case "$1" in
          start)
             if [ ! -f "$PID_FILE" ]; then
                echo -n "Starting Airflow WebServer"
                $EXEC_SCRIPT run airflow webserver --port $PORT 0<&- &> $LOG_FILE &
                ps aux | grep "airflow webserver" | grep -v grep | awk '{ print $2 }' > $PID_FILE
             else
                echo -n "Airflow WebServer is already running"
                RETVAL=1
             fi
             ;;
         stop)
             if [ -f "$PID_FILE" ]; then
                echo -n "Stopping Airflow WebServer"
                test -f $PID_FILE && cat $PID_FILE | xargs kill -s SIGKILL
                ps aux | grep "gunicorn: master \[airflow.webserver\]" | awk '{ print $2 }' | xargs kill -s SIGKILL 
                ps aux | grep "gunicorn: worker \[airflow.webserver\]" | awk '{ print $2 }' | xargs kill -s SIGKILL 
                rm -f $PID_FILE
            else
                echo -n "Airflow WebServer is not running"
                RETVAL=1
            fi
                echo
            ;;
         restart)
             $0 stop
             $0 start
             ;;
         *)
             echo "Usage: $0 {start|stop|restart|reload}"
             exit 1
            ;;
      esac

      exit $RETVAL

`airflow-scheduler`

      #!/bin/bash

      EXEC_SCRIPT=/usr/local/bin/pipenv
      CMDNAME=`basename $0`
      LOG_DIR=/var/log/airflow
      PID_DIR=/var/run
      PID_FILE="$PID_DIR"/airflow_scheduler.pid
      LOG_FILE="$LOG_DIR"/scheduler.log
      RUN_USER=<user>

      if ! grep "^$RUN_USER:" /etc/passwd > /dev/null
      then
        echo "no user : $RUN_USER"
        exit
      fi

      test -d $LOG_DIR || mkdir $LOG_DIR; chmod -R 777 $LOG_DIR

      RETVAL=0

      case "$1" in
          start)
             if [ ! -f "$PID_FILE" ]; then
                echo -n "Starting Airflow Scheduler"
                $EXEC_SCRIPT run airflow webserver --port $PORT 0<&- &> $LOG_FILE &
                ps aux | grep "airflow webserver" | grep -v grep | awk '{ print $2 }' > $PID_FILE
             else
                echo -n "Airflow Scheduler is already running"
                RETVAL=1
             fi
             ;;
         stop)
             if [ -f "$PID_FILE" ]; then
                echo -n "Stopping Airflow Scheduler"
                test -f $PID_FILE && cat $PID_FILE | xargs kill -s SIGKILL
                ps aux | grep "gunicorn: master \[airflow.webserver\]" | awk '{ print $2 }' | xargs kill -s SIGKILL 
                ps aux | grep "gunicorn: worker \[airflow.webserver\]" | awk '{ print $2 }' | xargs kill -s SIGKILL 
                rm -f $PID_FILE
            else
                echo -n "Airflow Scheduler is not running"
                RETVAL=1
            fi
                echo
            ;;
         restart)
             $0 stop
             $0 start
             ;;
         *)
             echo "Usage: $0 {start|stop|restart|reload}"
             exit 1
            ;;
      esac

      exit $RETVAL

* Now put following in `scheduler/init_airflow.sh`

      sudo cp airflow-webserver /etc/init.d/airflow-webserver
      sudo cp airflow-scheduler /etc/init.d/airflow-scheduler
      update-rc.d airflow-webserver defaults
      update-rc.d airflow-scheduler defaults
      
      sudo /etc/init.d/airflow-webserver start
      sudo /etc/init.d/airflow-scheduler start

* Now run the script        

      . scheduler/init_airflow.sh