## 1/29/2022

**Summary of accomplishments, tasks worked on, tasks completed**

* Finalized all checks and scorestack configs
* Was present and working on troubleshooting scorestack throughout the competition on the 29th
* Emailed developer about bugs that could've caused the failure we saw in tournament

**Issues encountered and how you addressed them**

Scorestack did not function correctly during the competition. It was not due to hardware limitations, or the checks themselves. Sometimes checks would function normally and succeed, while other times they would time out for seemingly no reason. It could've been due to the amount of checks I had, but it was more likely due to the amount of people on the environment at the same time.

**I tried the following during the competition to solve the problem**

* Increase round time to 60, 120, 180, and 500 seconds
* Rebuilt dynamicbeat from source after changing several timeout values for DNS, http, and ssh checks
* Restarted dynamicbeat several times after rebuilding several times
* Checked resources using htop to see if hardware was the issue
* Checked services from the command line, they worked normally

**Skills acquired or strengthened and lessons learned**

I learned that before a big competition I should heavily stress test a scoring engine to see if it can handle the load

I learned how to build dynamicbeat from source using "make"

**Thoughts/ideas that may impact the next week of work on your Capstone**

The next week of work will be mainly deciding if Scorestack is a viable option for regionals. I was disappointed that it didn't function the way I wanted it to during the competition. If it isn't fixed relatively quickly, I will revert back to the scoring system version that worked last for a previous competition.

## 2/6/2022 - Week 03

**Summary of accomplishments, tasks worked on, tasks completed**

This week was relatively light because this was "break week" after qualifiers. The main thing that Jordan and I accomplished was inventorying all of the hardware that was sent in for regionals. We searched through 11 boxes total, team 1-10 and the spare box. All of this information was recorded on a google sheet that was shared with Black Team.

**Issues encountered and how you addressed them**

I didn't run into any issues this week.

**Skills acquired or strengthened and lessons learned**

I have taken inventory before, so this was nothing new to me. 

**Thoughts/ideas that may impact the next week of work on your Capstone**

Next week I will really start diving into the scoring system and getting something functional before regionals. Either figuring out why scorestack was failing under load or finding a new scoring system will be my focus.

## 2/6/2022 Week 04

**Summary of accomplishments, tasks worked on, tasks completed**

- Light research on other scoring engines
- More troubleshooting to determine what went wrong during quals
- Met with Joe G to talk about these issues, got some ansible from him for multi-node Scorestack
- Discovered probable reason why Scorestack failed, lack of resources allocated to Elasticsearch
- Started to go through and modify said ansible

**Issues encountered and how you addressed them**

- No issues this week

**Skills acquired or strengthened and lessons learned**

- Learned to never run Scorestack on a single node in production

- Starting to brush up on ansible for deploying a multi node scorestack

**Thoughts/ideas that may impact the next week of work on your Capstone**

- Need to reference my documentation for deploying ESXI on a supermicro server. Then deploy it for Devin

- Need to get working ansible script by the end of the week

## 2/20/2022 Week 05

**Summary of accomplishments, tasks worked on, tasks completed**

- Cleansed ansibile for multi-node Scorestack
- Used said ansible to deploy multi-node Scorestack locally
- Deployed (OS) for 22 servers

**Issues encountered and how you addressed them**

- Running through all that Ansible was very time consuming, I had to run through the playbook line by line removing any outdated commands. I also had to remove outdated files and make decisions based on what I thought would be the best architecture for Scorestack.

- What took even more time was deploying (OS) across 22 servers. I never created a kickstart file before and that was a bit of a challenge. I had to change root's password, deploy a SSH public key for a particular user, install it on the first disk, and enable DHCP all from the kickstart script. So when I started this out, half my time was spent troubleshooting that script instead of actually installing this OS. When I actually got to that, it took hours to install this across every server. How did I address this problem? I turned on music and worked until it was done XD

**Skills acquired or strengthened and lessons learned**

- Learned how to create a kickstart file and about its purpose.

- Brushed up on ansible

- Next time I have to install an OS tens of times, I think I'm definitely going to automate it.

**Thoughts/ideas that may impact the next week of work on your Capstone**

- If infra is networked so that I can reach it without going onto campus, this next sprint will be much easier.

## 2/27/2022 Week 06

**Summary of accomplishments, tasks worked on, tasks completed**

- Configured and networked every node required for Scorestack on black team infrastructure
- Deployed Scorestack on black team infrastructure
- Hauled some desktops to Skiff with Devin
- Helped Jordan record MAC addresses for every blue team machine

**Issues encountered and how you addressed them**

- Cloning on ESXi isn't a thing, so I tried to copy a VM's folder in ESXi for each node I needed. However, I think that each VM was sharing the same virtual disk so I ran out of space. To get around this I just exported an OVA and deployed each node from that. 

**Skills acquired or strengthened and lessons learned**

- Learned more about ESXi cloning methodology
- Also learned that exporting an OVA is much easier than copying folders in the datastore browser (which takes forever)

**Thoughts/ideas that may impact the next week of work on your Capstone**

- I think I will be focusing on creating checks this next coming week for the competition

## 3/6/2022 Week 07

**Summary of accomplishments, tasks worked on, tasks completed**

- Created several checks

- Created certificates for Scorestack infrastructure after they expired last week

- Tested power supplies, power cords, and power strips for each blue team, recorded functionality on google sheets shared with team

**Issues encountered and how you addressed them**

- Ran into issues with one SSH check, changing sshd config helped fix the issue

- Ran into issues creating certificates with openssl. Research helped with this, eventually got it figured out

**Skills acquired or strengthened and lessons learned**

- Gained skills with PKI

**Thoughts/ideas that may impact the next week of work on your Capstone**

- Need blue team infra online so I can start testing these checks in full

## 3/27/2022 Week 09

**Summary of accomplishments, tasks worked on, tasks completed**

- Finished up with the competition
- Started work on documenting checks
- Moved many things from and to Foster

**Issues encountered and how you addressed them**

- No issues were encountered this week

**Skills acquired or strengthened and lessons learned**

- No skill was acquired or strengthened this week

**Thoughts/ideas that may impact the next week of work on your Capstone**

- Need to ramp up work on documentation, I want to get all checks documented this week if possible. I'll have to figure out how to sanitize them so that they don't contain any information about the competition environment, user accounts, user passwords, etc

## 4/03/2022 Week 10

**Summary of accomplishments, tasks worked on, tasks completed**

- Documented all checks
- Documented how to deploy multi-node Scorestack

**Issues encountered and how you addressed them**

- No issues were encountered this week

**Skills acquired or strengthened and lessons learned**

- No skill was acquired or strengthened this week

**Thoughts/ideas that may impact the next week of work on your Capstone**

- Need to clean up and work on finishing with Documentation

## 4/13/2022 Week 11

**Summary of accomplishments, tasks worked on, tasks completed**

- This was a slow week, so I didn't get much more documentation done. There isn't too much left, but I'll add what's needed next week as well as make it look a bit more readable. 

**Issues encountered and how you addressed them**

- No issues were encountered this week

**Skills acquired or strengthened and lessons learned**

- No skill was acquired or strengthened this week

**Thoughts/ideas that may impact the next week of work on your Capstone**

- I'm pretty close to finishing my documentation so I will spend some time making it look nicer. Maybe I'll throw some comments on my old scripts that we used to automate certain services.

## 4/19/2022 Week 12

**Summary of accomplishments, tasks worked on, tasks completed**

Added the following to documentation:

- Preventing teams from seeing full scoreboard
- Making changes to checks during the competition
- Adding checks during the competition
- Risks involved with adding/changing checks during the competition

**Issues encountered and how you addressed them**

- No issues were encountered this week

**Skills acquired or strengthened and lessons learned**

- Documentation skills

**Thoughts/ideas that may impact the next week of work on your Capstone**

- Soon it will be time to start working on the final presentation, as documentation is pretty much wrapped up. The only other thing I can see adding is my script to automatically add users to Kibana, but I will have to pull that off of the black team hypervisor so I'll have to ask around to see if it still exists. If not I can write it again

## 4/24/2022 Week 13

**Summary of accomplishments, tasks worked on, tasks completed**

Created demo environment, will be showing off during the presentation

**Issues encountered and how you addressed them**

- No issues were encountered this week

**Skills acquired or strengthened and lessons learned**

- No skills were acquired or strengthened this week

**Thoughts/ideas that may impact the next week of work on your Capstone**

- Have to ramp up work on presentation