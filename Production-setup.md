* Update the Django secret key in `bhavcopy_api/bhavcopy_api/settings.py` for production.
* For setting up airflow, follow the [Airflow production automation](https://github.com/curioswati/bhavcopy-searchified/wiki/Aifrlow-production-automation) guide.
* Update `airflow/airflow.cfg` with

      dags_folder = /path/to/scheduler/tasks
      load_examples = False
      base_url = <your-domain>/airflow (the path after domain should match what you set in your reverse proxy).

* Restart the scheduler and webserver after this

      sudo systemctl restart airflow-webserver.service
      sudo systemctl restart airflow-scheduler.service
      
* build the frontend

      cd frontend
      npm run build

* collect static files for django to serve    

      cd bhavcopy-api
      python manage.py collectstatic

* Follow the instructions to [deploy Django with Gunicorn + Nginx](https://www.digitalocean.com/community/tutorials/how-to-set-up-django-with-postgres-nginx-and-gunicorn-on-ubuntu-18-04) : from "Creating systemd Socket and Service Files for Gunicorn"

* To run `airflow` with nginx: [Running Airflow behind a reverse proxy](https://airflow.apache.org/docs/apache-airflow/stable/howto/run-behind-proxy.html#running-airflow-behind-a-reverse-proxy)