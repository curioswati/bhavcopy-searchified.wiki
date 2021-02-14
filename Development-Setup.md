* initialize `airflow`     

      . scheduler/init_airflow.sh
      
* It should create a directory named `airflow` in the current directory, inside that is `airflow.cfg`, open it and edit the following variable

      dags_folder = /path/to/scheduler/tasks
      load_examples = False

* If you do not want to manage the crawling with `airflow` then create the following directories in the path set in `scraper/settings.py`     

      mkdir -p data/zip data/csv
      
### Setup - Development Run

* Start redis via init

      sudo update-rc.d redis_6379 defaults
      sudo /etc/init.d/redis_6379 start

* To locally scrape and store the data    

      cd scraper
      python downloader.py dd mm yyyy
      python extractor.py dd mm yyyy
      python loader.py dd mm yyyy

* Start Vue   

      cd frontend
      npm run serve
      npm run watch (optionally in a separate terminal to live reload the changes)

* Start Django    

      cd bhavcopy_api
      python manage.py migrate
      python manage.py runserver

The App should be live on `localhost: 8000`.

* If you want to schedule crawls with airflow

      airflow scheduler
      airflow webserver --port 8081

Now visit `localhost:8081` and turn the dag on.