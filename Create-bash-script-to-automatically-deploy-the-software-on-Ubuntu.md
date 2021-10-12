Script is located [here](https://github.com/lkaine24/capstone/blob/main/deploy.sh)

Six main functions

## install_reqs

This function downloads the required packages for scorestack to function correctly including:

- docker

- docker-compose

- git

- curl

- unzip

## d_binaries

This function downloads the dynamicbeat binary so we can set it up as a service later in the script.

## mv_dynamicbeat

This script creates a directory at /opt/dynamicbeat and places a standard configuration file there via echo.

## change_configs

This function makes a couple necessary configuration changes to ensure that dynamicbeat functions correctly.

## deploy_dynamicbeat

This function checks to see whether a configuration file already exists. If it does, it asks the user whether or not they want to replace it.

## install_scorestack

This function checks to see if a "scorestack" directory exists, and if it doesn't, it git clones scorestack's GitHub repository.

Next, it builds scorestack on the Elastic stack via docker.

Then it setups elasticsearch and kibana using the "dynamicbeat setup" command.

Finally, dynamicbeat is started and setup as a service.