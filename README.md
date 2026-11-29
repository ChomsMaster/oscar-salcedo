# Oscar Salcedo | DevOps and Platform Engineering

Madrid, Spain · Software development and systems engineering since 1998

I build and operate Linux and Kubernetes infrastructure. My current work at CHOMS Master draws on experience migrating banking software, automating releases, and coordinating technical teams across countries.

[GitHub profile](https://github.com/ChomsMaster) · [CHOMS Master website](https://chomsmaster.com/) · [Technical videos](https://www.youtube.com/@ChomsMaster)

## Selected engineering work

| Project | What I did | Evidence |
| --- | --- | --- |
| CHOMS Platforms | Built and operate a self-hosted, three-node K3s cluster with shared ingress, authentication, persistent storage, monitoring, and logging. | [Architecture](https://github.com/ChomsMaster/CHOMS-HOMELAB/blob/main/docs/architecture.md) · [Runtime inventory](https://github.com/ChomsMaster/CHOMS-HOMELAB/blob/main/docs/inventory/RUNTIME_2026-11-29.md) |
| CHOMS Project Manager | Deployed a project planning application with REST and MCP interfaces and a dedicated PostgreSQL workload. Verified data persistence across a release update. | [Application](https://github.com/ChomsMaster/CHOMS-HOMELAB/tree/main/apps/choms-project-manager) · [Deployment guide](https://github.com/ChomsMaster/CHOMS-HOMELAB/tree/main/stacks/kubernetes/choms-project-manager) |
| CHOMS Memory | Operate an internal memory service with Cognee, PostgreSQL, and separate MCP deployments for Codex and Hermes. | [Operations guide](https://github.com/ChomsMaster/CHOMS-HOMELAB/blob/main/docs/operations/CHOMS_MEMORY.md) |
| CHOMS Master website | Deployed the business website on Kubernetes. The published runtime snapshot recorded two ready replicas. | [Website](https://chomsmaster.com/) |

## Engineering experience

### Banesco | Banking software and release operations

I joined Banesco as a systems analyst after starting my career as a junior developer in Caracas in 1998. I went on to lead the migration of Visual Banker from OS/2 to Windows. I updated the VisualAge for Smalltalk and DB2 stack, moved transactional communications from SNA to TCP/IP, and automated the transfer of versioned changes between both environments. We validated the rollout through a pilot that expanded from one branch to 15.

I used IBM Tivoli for software distribution and wrote REXX scripts to collect workstation crash logs centrally. I also led the adaptation of Visual Banker to Venezuela's currency redenomination, concentrating the change in the numeric read path to limit its impact on the application. On customer lookups, batching records returned by IBM iSeries reduced repeated network round trips.

### everis and PowerJava / LeverIT | Consulting and technical direction

At everis, I worked on functional analysis for Telefónica and Metro de Madrid and coordinated with a distributed development team. At PowerJava / LeverIT, I worked on a wholesale banking project for ISBAN and later led technical support for an endpoint administration product. I coordinated service desks in Colombia and Mexico and worked with developers in the United States on escalations, changes, and releases.

## CHOMS Master | Electronics repair and product development

I founded CHOMS Master around board-level electronics repair and IT consulting. That work informs CHOMS BoardView and CHOMS-Bios. My BoardView work covers board-file compatibility, regression testing, and Linux packaging. I also produce technical repair videos and use market research to guide the services I offer and how I price them.
