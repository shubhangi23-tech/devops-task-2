Task 2: Simple Jenkins Pipeline for CI/CD

This repository contains the configuration for a basic Jenkins pipeline as part of my DevOps Internship Task 2.

Project Overview

The goal of this task was to set up a Jenkins pipeline to automate the process of building, testing, and deploying an application using a Jenkinsfile.

Deliverables

Jenkinsfile: The core pipeline configuration.

README.md: Documentation and Interview Questions.

Screenshot: Proof of successful pipeline execution (Stage View).

Interview Questions & Answers

1. What is Jenkins, and how is it used in CI/CD?

Jenkins is an open-source automation server. It is used to automate the stages of software development like building, testing, and deployment, which forms the CI/CD pipeline.

2. What is a Jenkinsfile?

A Jenkinsfile is a text file that contains the definition of a Jenkins Pipeline. It allows us to treat our pipeline as code (Pipeline as Code).

3. How do you create and configure Jenkins pipelines?

In the Jenkins dashboard, we create a "New Item," select the "Pipeline" type, and then either write the script directly in Jenkins or point it to a Jenkinsfile in a Git repository.

4. What are some common stages in a Jenkins pipeline?

The most common stages are Build (preparing the app), Test (checking for bugs), and Deploy (making it live).

5. What is the difference between a declarative and scripted Jenkins pipeline?

Declarative: Easier to read, has a strict structure (starts with pipeline { ... }).

Scripted: More flexible, based on Groovy, but harder to write.

Submitted by: Shubhangi Mishra