* add following in the `scheduler/init_airflow.sh` (all paths below are dummy, values inside <> are placeholders)     

      web_service_file=/etc/systemd/system/airflow-webserver.service
      touch $web_service_file
      echo "[Unit]" >> $web_service_file
      echo "Description=Airflow webserver daemon" >> $web_service_file
      echo "After=network.target redis.service" >> $web_service_file
      echo "Wants=redis.service" >> $web_service_file
      echo "" >> $web_service_file
      echo "[Service]" >> $web_service_file
      echo 'Environment="PATH=/path/to/home/.local/share/virtualenvs/<venv_name>/bin/:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin"' >> $web_service_file
      echo 'Environment="AIRFLOW_HOME=/path/to/bhavcopy-searchified/airflow"' >> $web_service_file
      echo "User=<user>" >> $web_service_file
      echo "Group=<group>" >> $web_service_file
      echo "WorkingDirectory=/path/to/bhavcopy-searchified/scraper" >> $web_service_file
      echo "Type=simple" >> $web_service_file
      echo "ExecStart=/usr/local/bin/pipenv run airflow webserver -p 8081" >> $web_service_file
      echo "Restart=on-failure" >> $web_service_file
      echo "RestartSec=5s" >> $web_service_file
      echo "PrivateTmp=true" >> $web_service_file
      echo "" >> $web_service_file
      echo "[Install]" >> $web_service_file
      echo "WantedBy=multi-user.target" >> $web_service_file

      scheduler_service_file=/etc/systemd/system/airflow-scheduler.service
      touch $scheduler_service_file
      echo "[Unit]" >> $scheduler_service_file
      echo "Description=Airflow scheduler daemon" >> $scheduler_service_file
      echo "After=network.target redis.service" >> $scheduler_service_file
      echo "Wants=redis.service" >> $scheduler_service_file
      echo "" >> $scheduler_service_file
      echo "[Service]" >> $scheduler_service_file
      echo 'Environment="PATH=/path/to/home/.local/share/virtualenvs/<venv_name>/bin/:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin"' >> $scheduler_service_file
      echo 'Environment="AIRFLOW_HOME=/path/to/bhavcopy-searchified/airflow"' >> $scheduler_service_file
      echo "User=<user>" >> $scheduler_service_file
      echo "Group=<group>" >> $scheduler_service_file
      echo "WorkingDirectory=/path/to/bhavcopy-searchified/scraper" >> $scheduler_service_file
      echo "Type=simple" >> $scheduler_service_file
      echo "ExecStart=/usr/local/bin/pipenv run airflow scheduler" >> $scheduler_service_file
      echo "Restart=always" >> $scheduler_service_file
      echo "RestartSec=5s" >> $scheduler_service_file
      echo "" >> $scheduler_service_file
      echo "[Install]" >> $scheduler_service_file
      echo "WantedBy=multi-user.target" >> $scheduler_service_file
      
      systemctl enable airflow-webserver.service
      systemctl enable airflow-scheduler.service
      
      systemctl daemon-reload
      
      systemctl start airflow-webserver.service
      systemctl start airflow-scheduler.service

* Now run the script        

      . scheduler/init_airflow.sh