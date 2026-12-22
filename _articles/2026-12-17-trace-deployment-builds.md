---
title: "Which builds went into an Azure Pipelines deployment?"
author: "Steven Ryssaert"
author_github: "binair-io"
date: 2026-12-17
tags: [azure-devops, azure-pipelines, deployment-history, release-engineering]
description: "Trace a production deployment back to two component builds and spot where the evidence runs out."
---

## Can you answer the handover question?

Someone asks whether web build 418 is in production. You see a green tick next to 418. A teammate says the last release was 82. Both numbers come from Azure Pipelines. Which one goes into the handover?

Try this with a teammate. Take a minute each to write down the web build, the API build and what you can say about the running application. Use only these fictional records. You don't need an Azure account.

| Record | Evidence |
| --- | --- |
| Web build 418 | Build and tests passed |
| Release 83 | Selected web 418 and API 206. Waiting for production approval |
| Production deployment history | Release 82, job DeployApp, succeeded at 10:12 UTC |
| Release 82 pipeline resources | Web 417 from run ID 9517. API 206 from run ID 7302 |
| Release 82 job log | Downloaded web from 9517 and API from 7302. Deployed both packages successfully |
| Running application | No independent version check recorded |

## Start at the environment

In Azure DevOps Services, open **Pipelines > Environments**, choose the production environment and open **Deployments**. Several pipelines can target the same environment. Find the job for the application you care about and open its run.

A YAML deployment job records history against its target environment. A stage called Production alone doesn't establish that anything was deployed. Read the job steps to see what happened.

In the example, release 82 owns the successful deployment. Release 83 is still waiting. You can answer the question without approving anything.

## Follow each artifact back to its build

An artifact is the output a build makes available to another job or pipeline. A release can bring together outputs from several builds. That release has its own run number.

For a release using pipeline resources, check the selected versions in the run details. Follow each resource to its producing run, then check the download steps. Did the deployment use those files, or did a script fetch another version?

Here, the web download points to run ID 9517. Its build number is 417. The API download points to 7302, which produced build 206. The numbers 82, 417 and 206 each belong to a different pipeline.

If the logs only say “download latest” and you can't trace the resolved version, record it as unknown. Looking up the latest successful build today won't recover what that step fetched yesterday.

## Change one fact

Suppose the successful job in the environment history only printed “approval received”. A separate job was meant to deploy the packages but failed while downloading them. Would you still report 417 and 206 as deployed?

The successful job now proves only that the gate ran. Check the separate deployment job and the previous successful release. If a deployment stopped halfway through, verify each component independently before reporting its version.

## Compare your answers

For the original records, I'd write this in the handover.

> At 10:12 UTC, production release 82 recorded successful deployments of web 417 and API 206. Release 83 with web 418 and API 206 is awaiting approval. Running versions haven't been independently checked.

If the question is what users are running right now, check an approved source of runtime evidence, such as a version endpoint or a deployed image digest. A rollback outside the pipeline could have changed the answer.

## References

- [Azure Pipelines environments and deployment history](https://learn.microsoft.com/en-us/azure/devops/pipelines/process/environments?view=azure-devops)
- [Pipeline resources, versions and traceability](https://learn.microsoft.com/en-us/azure/devops/pipelines/process/resources?view=azure-devops)
