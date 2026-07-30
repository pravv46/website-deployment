# Website Deployment - CI/CD to AWS

This project is a simple website that gets deployed automatically whenever I push code to GitHub. Once I push a change, GitHub notifies Jenkins through a webhook, Jenkins pulls the latest code, uploads it to an S3 bucket, and then clears the CloudFront cache so the update goes live right away. I don't have to do any manual deployment steps after pushing.

**Live URL:** https://d2v1pkuyv2o5kx.cloudfront.net
**Repository:** https://github.com/pravv46/website-deployment

---

## Technology Stack

I used the following tools and services for this project:

- HTML5 and CSS3 for the website itself (a single static page)
- Git and GitHub for version control
- Jenkins for the CI/CD pipeline, running on an AWS EC2 instance I set up myself
- A GitHub webhook to trigger Jenkins builds automatically on every push
- AWS S3 to host the static website
- AWS CloudFront as a CDN in front of S3, so the site is served over HTTPS
- A dedicated IAM user with permissions limited to just S3 and CloudFront, used only by Jenkins

---

## Deployment Architecture

Here's how a change moves from my laptop to the live site:

1. I push code to the `main` branch on GitHub.
2. GitHub sends a webhook notification to Jenkins.
3. Jenkins checks out the latest code from the repository.
4. Jenkins runs `aws s3 sync` to upload the changed files to the S3 bucket.
5. Jenkins runs `aws cloudfront create-invalidation` to clear the CDN cache.
6. The updated site is now live on the CloudFront URL.

The S3 bucket (`prav-website-deploy`, hosted in eu-north-1) stores and serves the actual website files. CloudFront sits in front of it, so visitors get the site over HTTPS with edge caching instead of hitting S3 directly. Jenkins runs on its own EC2 instance and keeps the AWS credentials stored securely in its built-in credentials manager, never in the code itself.

---

## CI/CD Workflow

Every deployment goes through the same three stages in the Jenkins pipeline:

1. **Checkout** - Jenkins pulls the latest commit from the GitHub repository.
2. **Sync to S3** - the website files are uploaded to the S3 bucket using `aws s3 sync`, while files like the Jenkinsfile, README, and git metadata are excluded so only the actual site gets deployed.
3. **Invalidate CloudFront Cache** - a cache invalidation request is sent so CloudFront serves the newest version immediately instead of an old cached copy.

This whole process kicks off automatically the moment I push to `main` - I don't trigger it manually. I can see the result of every run, success or failure, in the Jenkins console output.

---

## Assumptions and Challenges

A few honest notes on how this came together:

I used AI assistance to generate the HTML and CSS for `index.html`, then reviewed and adjusted it myself. All of the AWS, Jenkins, and CI/CD setup, however, I configured, tested, and debugged manually.

While setting up Jenkins on the EC2 instance, I ran into a disk space issue - the instance's `/tmp` directory was smaller than Jenkins' minimum threshold, which caused Jenkins to mark my build node offline. I fixed this by resizing `/tmp` to 2GB and made the change permanent by updating `/etc/fstab`, so it survives a reboot.

