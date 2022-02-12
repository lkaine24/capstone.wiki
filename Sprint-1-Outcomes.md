### Outcomes

- Took inventory with Jordan

- Did minor research on new scoring systems. I stopped this research due to the following outcome...

- Met with Joe G, someone who has worked on the scoring system in the past. He thinks that the scoring system most likely failed because we were running it as a single node stack. He has provided me with some ansible that he used in the previous competition to deploy a multi-node scoring system. I will have to modify the ansible significantly due to recent Dynamicbeat updates before I can use it, and this task will be transferred to the next sprint.

- Discovered possible reason for Scorestack failure: single node Scorestack. Joe G believes this was why it failed because it simply didn't have enough resources. On top of this, when Elasticsearch is deployed via docker, it is only provided 512MB of RAM to work with. No matter how much RAM we gave that machine, none of it would be allocated mast that max value.