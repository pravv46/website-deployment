# DevOps Assignment — Static Website on Azure App Service

A simple static website, deployed automatically to Microsoft Azure App Service through a CI/CD pipeline: **GitHub Actions triggers Jenkins**, which builds and deploys the app.

## Technology Stack

- **Frontend:** HTML5, CSS3, vanilla JavaScript
- **Server:** Node.js + Express (serves the static site on Azure App Service)
- **Source control:** GitHub
- **CI/CD:** GitHub Actions (trigger) → Jenkins (build & deploy)
- **Cloud hosting:** Microsoft Azure App Service (Linux, Node runtime)

## Deployment Architecture

```
Developer
   │  git push (main)
   ▼
GitHub Repository
   │  push event
   ▼
GitHub Actions  ──────────────►  Jenkins Server
                  remote trigger      │
                                      │ 1. Checkout code
                                      │ 2. npm install
                                      │ 3. Package app.zip
                                      │ 4. az login (service principal)
                                      │ 5. az webapp deploy
                                      ▼
                          Azure App Service (Linux)
                                      │
                                      ▼
                          Live website for end users
```

## CI/CD Workflow

1. Code is pushed to the `main` branch on GitHub.
2. A **GitHub Actions** workflow (`.github/workflows/trigger-jenkins.yml`) fires on push and sends a remote build request to a Jenkins job via the Jenkins REST API.
3. **Jenkins** picks up the job and runs the pipeline defined in the `Jenkinsfile`:
   - Checks out the latest code
   - Installs dependencies (`npm install`)
   - Packages the app into `app.zip`
   - Authenticates to Azure using a service principal
   - Deploys the zip package to **Azure App Service** using `az webapp deploy`
4. Azure App Service restarts and serves the updated site — no manual steps required after the initial setup.

## One-time setup required (not part of the code itself)

**Azure:**
1. Create a resource group and an App Service (Linux, Node 18+ runtime).
2. Create a service principal with contributor access to that resource group:
   ```bash
   az ad sp create-for-rbac --name "jenkins-deploy-sp" --role contributor \
     --scopes /subscriptions/<SUBSCRIPTION_ID>/resourceGroups/<RESOURCE_GROUP>
   ```
   This returns `appId` (client ID), `password` (client secret), and `tenant`.

**Jenkins:**
1. Install the Azure CLI on the Jenkins agent.
2. Add a Jenkins credential (Username/Password type, ID: `azure-service-principal`) using the service principal's `appId` / `password`.
3. Add `AZURE_TENANT_ID` as an environment variable or credential.
4. Create a Jenkins pipeline job pointing at this repo, using the included `Jenkinsfile`.
5. Update `AZURE_WEBAPP_NAME` and `AZURE_RESOURCE_GROUP` at the top of the `Jenkinsfile`.
6. Generate a Jenkins API token (your user icon → Configure → API Token) for the GitHub Actions trigger to use.

**GitHub repo secrets** (Settings → Secrets and variables → Actions):
| Secret | Value |
|---|---|
| `JENKINS_URL` | e.g. `https://your-jenkins-domain.com` |
| `JENKINS_USER` | your Jenkins username |
| `JENKINS_API_TOKEN` | the API token generated above |
| `JENKINS_JOB_NAME` | the name of the Jenkins pipeline job |

## Running locally

```bash
npm install
npm start
```
Then open `http://localhost:8080` in your browser.

## Assumptions & Challenges

- Assumed the reviewers only need **one** CI/CD engine doing the actual deploy work (Jenkins), with GitHub Actions used purely as the trigger — this avoids duplicating deployment logic in two places.
- Assumed Jenkins is already installed and reachable from the internet (or via a webhook-capable tunnel) so GitHub Actions can call its REST API.
- Assumed an Azure service principal with Contributor access on the target resource group is an acceptable authentication method for Jenkins-to-Azure deployment (this is Microsoft's documented approach for CI/CD).
- The Node/Express server is a thin wrapper whose only job is to serve the static HTML file, since Azure App Service expects an application process rather than raw static files (this is simpler and more reliable than the alternative static-file-only options for App Service).
