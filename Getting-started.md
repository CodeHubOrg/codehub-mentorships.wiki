# Getting started

These are some instructions on how to get set up. We will use [Laradock](https://laradock.io/) in this case, but you should be able to apply this to other environments.

To use Laradock, make sure you have [Docker](https://docs.docker.com/install/) and [Docker-compose](https://docs.docker.com/compose/install/) installed.

We are going to follow the instructions on the Laradock site here (single new project): https://laradock.io/getting-started/#A2

So you do `git clone https://github.com/laradock/laradock.git`, which creates a _laradock_ directory. Staying in the same directory, clone the repo for the app: `git clone https://github.com/CodeHubOrg/codehub-mentorships` After this, you will have _laradock_ and _codehub-mentorships_ subdirectories. 

Cd into the _laradock_ directory and copy the _env-example_ file to _.env_:
```
cd laradock
cp env-example .env
```
In the _.env_ file, you add the path to the project directory at the top: 
```
APP_CODE_PATH_HOST=../codehub-mentorships/
```
Still inside the _laradock_ directory, start up the containers with `docker-compose up -d nginx mysql`     
Enter the workspace container: `docker-compose exec workspace bash`


