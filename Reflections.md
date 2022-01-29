1/29/2022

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