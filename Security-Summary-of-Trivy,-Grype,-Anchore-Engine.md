
## Introduction:

Many of the projects comes with an alternative container/docker file to work on and therefore the container security has utmost importance in these days.

Container security is the use of security tools and policies to protect the container, its application and performance including infrastructure, software supply chain, system tools, system libraries, and runtime against cyber security threats.

Even, during development of docker file, it is of great importance that it should be threat free in order to have a safe execution. To achieve this safe execution, the configuration along with the docker image also needs to be assessed.

For this analysis, we brought 3 applications, which is Trivy, Anchore-engine, Grype that comes under 'Open-source Security Tool' tech stack under [Be-Secure tech stacks](https://be-secure.github.io/Be-Secure/tech_stack.html).

## Objective:

Understand and evaluate a set of identified open source container security tools to shortlist the best suited ones for consumption. And therefor the key focus area of this document is to find the best tool among below. 

1. Trivy

2. Anchore-engine

3. Grype

## Overview of container security tools:

|                               | Trivy                                                                                                                                  | Grype                                                                                                                                                                                                                                                                                                                                                                                                                                   | Anchore-Engine                                                                                                                                                                                                                                                                                                                                                                                                            |
|-------------------------------|----------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Tool Details and feature list | Capable of identifying vulnerabilities of container images, file systems and git repos <br><br> It will also detects configuration issues to | Capable of identifying vulnerabilities in container images and file systems <br><br> Very quick and easy install using binary <br><br> Works with Syft, the powerful SBOM (software bill of materials) tool for container mages and filesystems. <br><br> Scan the contents of a container image or filesystem to find known vulnerabilities.  <br><br>  Supports Docker and OCI image formats  <br><br> Able to identify vulnerabilities for language-specific /OS packages. | This is a centralized service for identifying vulnerabilities in container images only <br><br>   Provides a centralized service for inspection, analysis, and certification of container images. <br><br> The Anchore-Engine is provided as a Docker container image that can be run standalone or within an orchestration platform such as Kubernetes, Docker Swarm, Rancher, Amazon ECS, and other container orchestration platforms. |
| License type                  | Apache 2.0 license                                                                                                                     | Apache 2.0 license                                                                                                                                                                                                                                                                                                                                                                                                                      | Apache 2.0 license                                                                                                                                                                                                                                                                                                                                                                                                        |
| Details of  organization    | Aqua security                                                                                                                          | Anchore lnc.                                                                                                                                                                                                                                                                                                                                                                                                                            | Anchore lnc.                                                                                                                                                                                                                                                                                                                                                                                                              |
| GitHub status                 | Lang: Go                                                                                                                               | Lang: Go                                                                                                                                                                                                                                                                                                                                                                                                                                | Lang: Python                                                                                                                                                                                                                                                                                                                                                                                                              |
<br><br>

## Expected Outcome:

Identify the open source container security tool which meets majority or all the evaluation criteria.


## Evaluation technique:

For performing the evaluation of the tool based on various factors, below steps are being executed.

1. Installing the tool using available information.

Mostly, complete details of tool and its execution steps are available in readme page itself. In some cases, corresponding sites of GitHub will provide more information.

2. Running the tools against a set of container images, repos, and configuration files (as applicable) to assess the outcome from these tools

Identified various container entities for performing the tests/validations. Some tools like Trivy will scan configuration files too, in that case normal and faulty configurations are to be identified to feed the tool and obtain the output.

## Evaluation criteria.

1. Number of forks

2. Commit rate

3. Set up/Execution simplicity.

4. Clarity of Generated output.

5. Count of CVE details

6. Formatting capability.


## Entities scanned

o Docker file of be-secure/mkdocs [only for Trivy]

o A sample yaml for K8s eg. kub.yml [only for Trivy]

o Container image, python3.4-alpine, alpine-3.12.8 [All]

<br><br>

## Observations

| Evaluation parameter                                     | Trivy                                                                                                                                            | Grype                                                                                            | Anchore-Engine                                                                                                                                                                                                                                                                   |
|----------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Number of forks and  Commit rate                       | High number of forks (752)/count and commit rate.                                                                                                | Comparatively least number of forks (83) but frequent commits are observed                       | Fair forks(232) and Relatively less commit rate                                                                                                                                                                                                                                  |
| Execution simplicity and Count of CVE details            | Easy to execute. <br><br>   CVEs with elaborated content. <br><br>   The data presentation is in clear table format. <br><br>  [CVE list count for python 3.4-alpine: 37] | Easy to execute but missing elaborated CVE details.  [CVE list count for python 3.4-alpine: 4] | Initial set up is difficult and error prompt.                                                                                                                                                                                                                                    |
| Clarity of Generated  output and Formatting  capability | Good clarity easy to understand                                                                                                                  | Good clarity easy to understand but least compared to Trivy                                      | Based on document its fair.                                                                                                                                                                                                                                                      |
| Setup                                                    | Easy set up and perform execution. Hardly 3 steps to setup                                                                                       | Hardly 3 steps to setup                                                                          | Difficult to setting up.   <br><br> Available as docker container so docker tool is a pre-requisite.  <br><br>  Initial loading time is 3 to 4 times higher than that of the documented time. <br><br>   Around 6 Steps for config with docker/docker compose <br><br>   Current build status is failed (9th Sept)" |


### Sample screenshots:

Trivy (Scanning image Python:3.4-alpine) <br>
![trivy_python](https://github.com/Be-Secure/BeSman/blob/master/src/images/Trivy_py_alpine.PNG)

Trivy (Scanning image Alpine-3.12.8)<br>
![trivy_alpine_img](https://github.com/Be-Secure/BeSman/blob/master/src/images/Trivy_alpine.PNG)

Trivy (Scanning Docker/K8 file)<br>
![trivy_docker](https://github.com/Be-Secure/BeSman/blob/master/src/images/Trivy_yml.PNG)

Grype (Scanning image Python:3.4-alpine<br>
![grype_python_alpine](https://github.com/Be-Secure/BeSman/blob/master/src/images/Grpe_py_alpine.PNG)

Grype (Scanning image Python:3.4-alpine<br>
![grype_alpine](https://github.com/Be-Secure/BeSman/blob/master/src/images/Grpe_alpine.PNG)


## Issues Raised:

### Anchore-engine

Currently, raised issue for anchore-engine as installation stuck while loading the CVE info to the server. Command for the same is not completing the execution, hence terminated the step after 1 hour and raised issue for the same. https://github.com/anchore/anchore-engine/issues/1206


## Summary:

Based on the evaluation we have conducted, Trivy tool is recommended as open source container security tool for active consumption.

### Key factors driving this decision are

1. Number of forks

2. Commit rate

3. More/complete information while scanning.

