![NECCDC](https://user-images.githubusercontent.com/54637271/132401385-0e514859-00ee-412d-90fd-d01026bcdd37.jpg)

This was created with MindMap. This map can be found at [NECCDC MindMap](https://drive.mindmup.com/map/1p0eavVKpCCk9ggjJI5Mtb26BZz9JutFu)

# NECCDC Scoring System

Install, deploy, and configure the NECCDC Scoring System. This will be my focus for this Capstone while Jordan's will be the other critical infrastructure.

## Scorestack

This is the scoring system being used for NECCDC. It is built on the Elastic Stack and is deployed via Docker.

* Dashboards

	I will have to create dashboards so that the white team can view each team's score in real time. This will allow them to determine the winner at the end of the competition.
	* Team Overviews

		I will have to ensure that there is a scoreboard for each team separate from the general scoreboard.
	* Scoreboard

		I will have to ensure that the scoreboard is functioning properly.
	* Create Custom Dashboards

		There is a possibility that I will have to create custom dashboards determined by what my stakeholders want. This is orange because this is typically done with Dynamicbeat, while I'm used to doing it manually through Kibana. It will just take a bit of time to learn.
* Dynamicbeat

	Dynamicbeat is the service that reads from check files to check team's services to determine whether or not they receive points
	* Install and Deploy

		I will be installing and deploying Dynamicbeat as a part of the Scoring System.
	* Checks

		Checks are what Dynamicbeat utilizes to determine if teams should get points.
		* Create Custom Checks

			I will have to create custom checks based on what my stakeholders ask of me. They will be complex and could be unique for each team. This is orange because it is new to me and I will have to understand exactly how the checks work in order to do this.
			* Team Overrides

				In some cases, Team Overrides may need to be created in order to change how each team is being checked.
				* Templating

					Override templating is one method of doing Team Overrides, where the template value will fill in attributes based on Golang variables.
				* Replacement

					This is more in line with what I think of when I hear "override." Any attribute that has the same name as a replacement override will be overwritten by the override.
			* Metadata

				The check metadata determines how checks look in Kibana and how Dynamicbeat runs them.
			* Definition

				Check definitions contain parameters that determine how checks are executed.
			* Attributes

				Attributes are named variable references located in check definitions. They allow values to insert into checks before they run using Golang templates. It is colored orange because I haven't worked with Golang before. I will have to get familiar with it to correctly utilize check attributes.
			* Add checks to Scorestack

				After creating checks, I will have to add them to Scorestack using Dynamicbeat.
		* Ensure checks can communicate with services

			I will have to make sure that checks can actually reach services to correctly gauge whether they succeed or fail.
* Automate Deployment

	I will have to create a script of some kind that can automatically deploy a Scorestack instance on the fly. I will probably be doing this with a bash or python script.

# Other Critical Infrastructure

This will not be my area of focus, but I will be aiding Jordan with deploying other critical infrastructure.

## VM Generation

We will be responsible for creating VM's for the Blue Team to work with.

## Create Blue Team Environment

We will be responsible for creating the blue team environment. The environments will include several different machines including firewalls, AD domain services, Web Servers, Databases, etc

* Firewalls

	Will have to set up firewalls for each team
* Domain services

	Will have to set up domain services for each team
* Web Servers

	Will have to set up web servers for each team
* Databases

	Will have to set up databases for each team

## Deployment

We will be deploying VM's with ansible based off of the gold images that we create.

* NAS Server

	Will have to set up a NAS Server containing all of the "Gold Images" so that VM's can be deployed quickly.
* Gold Images

	Will have to create "Gold Images" that will be used on command to deploy VM's.
* Ansible Scripts

	Ansible scripts will need to be created in order to automate the deployment of VM's. This is marked orange because I have not used Ansible for some time, and it will take a bit of practice to get up to speed.