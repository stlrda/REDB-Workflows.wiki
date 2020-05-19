This page aims to illuminate new contributors on important details concerning how the project has been developed thus far. Various platforms, services, and tools were used including: Docker, Airflow, and AWS. This page will be focusing on setting up and using Airflow via Docker containerization.

Note:\
`The production environment utilizes an Airflow cluster featuring numerous nodes, each with different responsibilities, whereas the development environments do not. The production environment also foregoes Docker containerization. These are important discrepancies to keep in mind.`

## Directory Tree
The production directory tree:
<pre>
usr
    local
        airflow
            dags
                admintools
                    dags
                    scripts
                    sql
                    resources
                redb
                    dags
                    scripts
                    sql
                    resources
                dashboard211
                    dags
                    scripts
                    sql
                    resources
</pre>
Project files in local Windows machine:<br/>`
c:/Users/tim0416/Documents/Regional-Data-Exchange/REDB-Workflows`<br/>

Project files in Ubuntu container or Ec2:<br/>
 `/usr/local/airflow/dags/redb`

Below, you will find further details as to how Docker and Airflow have been set up and/or used.

## Docker / Airflow

The link below will take you to a tutorial on Airflow in Docker. Our setup follows these steps closely:\
[Getting Started with Airflow using Docker](https://towardsdatascience.com/getting-started-with-airflow-using-docker-cd8b44dbff98)

In summary, running the command below will create an Airflow container in your Docker environment in which all of the contents from the directory where you ran the command is linked to the path specified after the colon in your Docker container:<br/>

`docker run -d -p 8080:8080 -u root -v {local directory}:{directory inside container} --name webserver  puckel/docker-airflow:latest webserver`


### Relaunching Airflow after shutdown

### Scheduling DAGS


## Admin Tools

