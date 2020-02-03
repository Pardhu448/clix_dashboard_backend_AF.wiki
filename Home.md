Welcome to the clix_dashboard_backend_AF wiki!

We use Airflow to schedule and create data processing pipelines for CLIxDashboard. Raw school data from syncthing is synced every day and if there is any new data from a school python processing pipeline is triggered. List of schools whose data is updated is divided into four chunks to work on them parallelly.

Data is processed only for the new data that has been added since the last time processing was performed on a particular school. Final output for each school is loaded into postgres DB of CLIxDashboard backend(container: clix_dashboard_postgres).

Following are some of the tips for designing and executing data pipelines:
* Make your dags comprising of as many tasks as possible each of which is a pure functions
* Parallelise as much as possible   
* Try to make every task idempotent, meaning, if you run the same function again result shouldnt change given the same input
* Please refer this [link](https://medium.com/@maximebeauchemin/functional-data-engineering-a-modern-paradigm-for-batch-data-processing-2327ec32c42a) for some detailed tips
