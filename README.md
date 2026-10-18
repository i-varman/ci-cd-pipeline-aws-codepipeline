# ci-cd-pipeline-aws-codepipeline
An automated pipeline that takes a code change from GitHub, builds it with AWS CodeBuild, and deploys it to an Amazon EC2 instance with AWS CodeDeploy, all triggered by a single git push.
# Build a CI/CD Pipeline with AWS CodePipeline

An automated pipeline that takes a code change from GitHub, builds it with AWS CodeBuild, and deploys it to an Amazon EC2 instance with AWS CodeDeploy, all triggered by a single `git push`.

![AWS](https://img.shields.io/badge/AWS-CodePipeline%20%7C%20CodeBuild%20%7C%20CodeDeploy-orange)
![CI/CD](https://img.shields.io/badge/CI%2FCD-automated-brightgreen)
![GitHub](https://img.shields.io/badge/Source-GitHub-181717)

> Guided project built with [NextWork](https://nextwork.ai). Project link: [View Project](https://nextwork.ai/projects/7ade5e2f-0020-55fb-9bba-abede6ce1de9)

---

## Overview

| Item | Detail |
|---|---|
| **Goal** | Automate the path from source commit to a running application |
| **Source** | GitHub repository (`master` branch) |
| **Build** | AWS CodeBuild (dependencies via AWS CodeArtifact) |
| **Deploy** | AWS CodeDeploy to an Amazon EC2 instance |
| **Orchestration** | AWS CodePipeline (Superseded execution mode) |
| **Supporting services** | IAM service roles, Amazon S3 (artifact store) |


## Architecture

```
Developer
   | git push (master)
   v
GitHub repository
   | event trigger
   v
+------------------- AWS CodePipeline -------------------+
|                                                          |
|  1. Source   -->   2. Build        -->   3. Deploy       |
|  (GitHub)          (CodeBuild)           (CodeDeploy)    |
|     |                 |                      |           |
|  SourceArtifact    BuildArtifact          EC2 instance   |
|  (ZIP in S3)       (ZIP in S3)            (live site)    |
+----------------------------------------------------------+
```

## Pipeline Stages

### 1. Source
- Connects CodePipeline to the GitHub repository and watches the default branch (`master`).
- Each commit to that branch triggers a new pipeline execution.
- Output: `SourceArtifact`, a ZIP of the repository stored in S3.

### 2. Build
- CodeBuild takes `SourceArtifact` as its input artifact, compiles and packages the application, and bundles required dependencies.
- Build steps are defined in `buildspec.yml`.
- Output: the build artifact passed to the Deploy stage.

### 3. Deploy
- CodeDeploy takes the build artifact and installs it on the target EC2 instance.
- Deployment steps and lifecycle hooks are defined in `appspec.yml`.

CodePipeline also acts as a central dashboard, showing:
- Visual status and progress for each stage
- Execution history and trigger details
- Links to stage-specific actions (build logs, deployment details)

## Key Configuration Choices

### Execution mode: Superseded
| Mode | Behavior | When to use |
|---|---|---|
| **Superseded** (chosen) | A newer execution cancels the older one in progress | Only the latest code matters |
| Queued | Executions run one after another | Every commit must be processed in order |
| Parallel | Executions run independently at the same time | Multiple branches or independent changes |

I chose Superseded so that only the latest code change is built and deployed, avoiding wasted runs and out-of-order releases.

### Service role
CodePipeline creates an IAM service role during setup. It lets the pipeline act on my behalf, for example reading and writing artifacts in S3 and starting builds in CodeBuild, without sharing my personal credentials.

### Trigger
Pushing to `master` sends an event from GitHub to CodePipeline, which starts a new execution automatically.

## Example Configuration Files

These are templates. Replace them with the files in your repository.

`buildspec.yml`
```yaml
version: 0.2

phases:
  install:
    runtime-versions:
      java: corretto11            # match your project
  build:
    commands:
      - echo Build started
      - mvn clean package
  post_build:
    commands:
      - echo Build completed

artifacts:
  files:
    - target/*.war                # adjust to your build output
    - appspec.yml
    - scripts/**/*
```

`appspec.yml`
```yaml
version: 0.0
os: linux
files:
  - source: /target/<APP_NAME>.war
    destination: /usr/local/tomcat/webapps/    # adjust to your server
hooks:
  BeforeInstall:
    - location: scripts/stop_server.sh
      timeout: 300
  AfterInstall:
    - location: scripts/start_server.sh
      timeout: 300
```

## Testing the Pipeline

1. Edited the JSP files in the repository.
2. Committed and pushed the change to the `master` branch on GitHub.
3. CodePipeline started a new execution automatically.
4. Watched the Source, Build, and Deploy stages complete in the CodePipeline console.
5. Opened the EC2 instance's **Public DNS** in a browser and confirmed the change was live.

```bash
git add .
git commit -m "Update JSP content"
git push origin master
```

## Rolling Back a Change

If a deployment introduces a problem, there are two practical ways to recover:

1. **Revert in Git (recommended):** revert the bad commit and push. The pipeline rebuilds and redeploys the last known good code, and the repository history stays accurate.
   ```bash
   git revert <BAD_COMMIT_SHA>
   git push origin master
   ```
2. **Redeploy a previous version:** re-run a previous successful deployment from the CodeDeploy console.

## Screenshots

Save your screenshots in an `images/` folder and reference them like this:

```markdown
![Pipeline overview](images/pipeline-overview.png)
![Source stage](images/source-stage.png)
![Build stage](images/build-stage.png)
![Deploy stage](images/deploy-stage.png)
![Live site on EC2](images/live-site.png)
```

## Troubleshooting

| Problem | Likely cause | Fix |
|---|---|---|
| Pipeline does not start after a push | Wrong branch, or GitHub connection not authorized | Check the configured branch and the connection status |
| Build fails | Error in `buildspec.yml` or missing dependencies | Open the CodeBuild logs and check commands and permissions |
| Deploy fails | CodeDeploy agent not running, or `appspec.yml` path mismatch | Verify the agent on EC2 and the file paths and hook scripts |
| Access denied errors | Service role missing a permission | Review the IAM policy attached to the failing role |
| Site not updating | Deployment succeeded but server not restarted | Check the hook scripts and the web server status |

## Cleanup (avoid ongoing AWS charges)

Delete these when you are done:
- The CodePipeline pipeline
- CodeBuild project and CodeDeploy application and deployment group
- The EC2 instance
- The S3 artifact bucket
- CodeArtifact repository and domain
- The IAM roles created for the project

## What I Learned

- How CI/CD removes manual steps between a commit and a live deployment
- How the Source, Build, and Deploy stages pass artifacts to each other through S3
- How execution modes (Superseded, Queued, Parallel) change pipeline behavior
- Why service roles are used to give AWS services scoped permissions
- How to verify a release and recover from a bad one



## Author

**Imayavarman Senthilkumar**
Email: i.varman.work@gmail.com

---

*Built with [NextWork](https://nextwork.ai)*
