+++
date = '2026-10-18T15:33:38Z'
draft = false
title = 'From Alpine Linux'
+++


This post was created on a Alpine Linux VM running in OpenBSD VMM. 

I used Gemini to trim down the unneeded go and npm modules. 

- OpenBSD Learning
	- Learning PF firewall rules
	- VMM switches
	- Automate build of Alping Linux and Openbsd vms
- Hugo Learning
	- Hugo is in a github
	- Improve writing
	- Learn hugo themes and structure



```mermaid
graph TD;
	A[OpenBSD vmm] -->|Hosts| B[Alpine Linux VM];
	B -->|Hugo Server| C[Local Preview];
	B -->|Git Push| D[GitHub];
	D -->|CI/CD Build| E[Cloudflare Pages];
```
