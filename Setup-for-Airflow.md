#### Backend Data Pipeline for CLIxDashboard:
Following are the steps involved in setting up clix_dashboard_backend_AF:

1. Clone github repository of [clix_dashboard_backend_AF](https://github.com/Pardhu448/clix_dashboard_backend_AF) in the same folder as clix_dashbaord_backend, clix_dashboard_ui and CLIxDashboard. Move into clix_dashboard_backend_AF directory
2. Set 'DOCKER_UID' argument in 'docker-compose.yml' file to user-id of current user of the host machine
3. Create all the required directories in clix_dashboard_backend_AF directory, which are mounted on airflow container:
   - run 'mkdir school_syncthing_data_live syncthing_data_static_vis state_level_data_logs'
4. Update following host specifc variables in [clix_config.py](https://github.com/Pardhu448/clix_dashboard_backend_AF/blob/master/dags/config/clix_config.py) file:
       1.  <Host Username> - username of the current user on the host
       2. <Host Server IP> - IP address of the host machine. To be able to do ssh from airflow dockerfile
       3. <Host server password> - to be able to ssh into host machine 
       4. <backend db admin username> - admin of postgres DB used in [CLIxDashboard backend](https://github.com/Pardhu448/clix_dashboard_backend)
       5. <backend db admin password> - password of the same postgres DB
       6. <backend db port> - port on which postgres DB is available 
       7. <backend db name> - name of the db used inside postgres DB 
5. Then run 'docker-compose up -d'
6.    
