# Fully managed with dedicated app services

![managed](https://user-images.githubusercontent.com/32770108/196888931-15578a52-34cc-4e45-a863-5aebc70ebfcc.png)

Costs: €216.03/month

Advantages:
* Underlying software is managed by Azure
* Building managed by azure

Disadvantages:
* Costly
* Code follows platform
* Github integration not always straightforward

# Docker Compose in a single app service
## Preffered solution

![docker-compose](https://user-images.githubusercontent.com/32770108/196889022-cbbef8f7-98bd-4030-bf60-88ed01104b41.png)

Costs: €92.78/month

Advantages:
* Easy deployment from github with docker images
* Cheapest solution

Disadvantages:
* Docker-compose support is still in Beta
* Managing underlying software will be our task
* Everything in a single app services so no easy scaling or advanced networking possibilities

# Azure Kubernetes Service

![kubernetes](https://user-images.githubusercontent.com/32770108/196889094-ed13fed4-3500-4567-81df-1822ff8723f3.png)

Costs: €114.22/month

Advantages:
* Full flexibility
* Easy deployment from github with docker images
* Kubernetes managed by Azure

Disadvantages
* Limited Kubernetes knowledge 
* Overkill infrastructure in relation to the application and load