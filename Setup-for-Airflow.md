#### Backend Data Pipeline for CLIxDashboard:
We use Airflow to schedule and create data processing pipelines for CLIxDashboard. Raw school data from syncthing is synced every day and if there is any new data from a school python processing pipeline is triggered. List of schools whose data is updated is divided into four chunks to work on them parallelly.

Data is processed only for the new data that has been added since the last time processing was performed on a particular school. Final output for each school is loaded into postgres DB of CLIxDashboard backend(container: clix_dashboard_postgres).

Following are the steps involved in setting up clix_dashboard_backend_AF:
1.  
