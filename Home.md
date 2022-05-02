# Lucas Kaine's Capstone Wiki

## Introduction

My partner, Jordan Kimball, and I worked on the Black Team for both qualifiers and regionals this year. Both of us were tasked with several different projects, with my main focus being on the scoring system. I also set up the hypervisors for each blue team, scripted the deployment of several services, took inventory of devices for blue teams, and assisted with the transportation of all competition hardware. 

## Objectives

- Deploy a scoring system for Qualifiers and Regionals
- Create many checks for each competition
- Improve automation skills by creating several scripts in Bash, Powershell, and Python
- Deploy hypervisors for blue teams
- Assist with troubleshooting during each competition

## Outcome summary

While there were some issues with Scorestack during Qualifiers, such as check timeouts and overall instability, Regionals was a success. This was due to the change in approach to how Scorestack was deployed. During qualifiers, I deployed a single-node Scorestack that simply did not have enough resources to handle the load being thrown at it. This was mostly due to I/O and RAM constraints. For regionals, I moved to deploy a multi-node Scorestack through ansible. This consisted of 4 Elasticsearch nodes (1 for load balancing and 3 for data replication), 1 Kibana node where teams could view their check statuses, and 1 dedicated Dynamicbeat node that handled the actual service scoring. This worked very well and even with 250 checks running every 60 seconds, the most checks in NECCDC history, Scorestack had a 99.93% uptime. To put that into perspective, there were a total of 18000 checks over ~48 hours with only 18 failed checks. Overall this was a fantastic experience that boosted my skills in troubleshooting, scripting in several languages, and teamwork.

# Documentation Links

**DISCLAIMER**

All documentation links are hosted on NECCDC 2022's GitHub Repository and are private. If you wish to view these documents you will have to be added by the admins of that repository.

### Landing Page

- [Scorestack Landing Page](https://github.com/NE-Collegiate-Cyber-Defense-League/neccdc-2022/tree/main/Regionals/docs/scorestack)

### General

- [Multi-Node Scorestack Deployment Instructions](https://github.com/NE-Collegiate-Cyber-Defense-League/neccdc-2022/blob/main/Regionals/docs/scorestack/deploy_instructions.md)
- [Scorestack Infrastructure Overview](https://github.com/NE-Collegiate-Cyber-Defense-League/neccdc-2022/blob/main/Regionals/docs/scorestack/infrastructure.md)

### Check Documentation
- [DNS Checks](https://github.com/NE-Collegiate-Cyber-Defense-League/neccdc-2022/blob/main/Regionals/docs/scorestack/check_documentation/DNS.md)
- [HTTP Checks](https://github.com/NE-Collegiate-Cyber-Defense-League/neccdc-2022/blob/main/Regionals/docs/scorestack/check_documentation/HTTP.md)
- [HTTPS Checks](https://github.com/NE-Collegiate-Cyber-Defense-League/neccdc-2022/blob/main/Regionals/docs/scorestack/check_documentation/HTTPS.md)
- [ICMP Checks](https://github.com/NE-Collegiate-Cyber-Defense-League/neccdc-2022/blob/main/Regionals/docs/scorestack/check_documentation/ICMP.md)
- [SSH Checks](https://github.com/NE-Collegiate-Cyber-Defense-League/neccdc-2022/blob/main/Regionals/docs/scorestack/check_documentation/SSH.md)

# Wiki Navigation Links

### About Me

- [LinkedIn](https://www.linkedin.com/in/lucaskaine/)
- [Email](mailto:lkaine24@gmail.com)

### Capstone Design (CCC 410)

- [[Concerns and Implications]]

### Capstone Topic Ideas

- [[NECCDC Scoring System]]
- [[SEC335 Target Developer]]

### NECCDC Scoring System Decomposition

- [[NECCDC Scoring System Decomposition]]

### Milestones

- [[Design Project 1 Complete]]
- [[Design Project 1 - Demonstration]]
- [[Design Project 2]]

### Sprints

- [[Sprint 1]]
- [[Sprint 2]]
- [[Sprint 2 Outcomes]]

### Capstone References

- [[References]]

### Capstone Reflections

- [[Reflections]]

### Miscellaneous

- [[Implementation Table]]
- [[Background and History]]