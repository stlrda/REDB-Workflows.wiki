This page aims to illuminate new contributors on important details concerning how the project has been developed thus far. Various platforms, services, and tools were used including: Docker, Airflow, AWS (S3), AWS (Ec2), and AWS (Aurora). The development environment strives to simulate the production environment in key areas without mimicking it entirely as to optimize cost and delivery speed. 

The production environment utilizes an Airflow cluster featuring numerous nodes, each with different responsibilities, whereas the development environments do not. The production environment also foregoes Docker containerization. These are important discrepancies to keep in mind.

Below, you will find further details as to how each element of the development environment has been set up and/or used.

## Docker / Airflow
    Creating volumes

    Relaunching Airflow after shutdown

    Scheduling DAGS

## RDS

## S3

## Ec2

## Admin Tools

Airflow Cluster 1 worker (Ubuntu, CPU, RAM)

Regional Entity Database Amazon Aurora PostGreSQL (Instances, CPU, RAM, Writers, Readers)

S3 Bucket

