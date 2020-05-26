This page aims to illustrate the nature of REDB's data pipeline / workflow.

# ( This page is currently a work in progress )

# Overview

## Extract
REDB-Workflows extracts data of various formats from a centralized location. Each data source is temporarily downloaded and decompressed before being uploaded into an S3 bucket.

## Load
Once every data source is properly uploaded into the S3 bucket, each data source is then downloaded onto an Ec2 instance before copying said data source into REDB's "staging_1" schema. "staging_1" will temporarily persist exact copies of each data source for up to one week, before being updated.

## Transform
