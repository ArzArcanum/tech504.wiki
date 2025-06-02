# Webhooks

**Webhooks** can be setup to allow **external systems (like GitHub, GitLab, or Bitbucket)** to automatically **trigger Jenkins jobs** when certain events happen — most commonly, when you **push code** to a repository.

## Github webhook flow

- **You push code to GitHub.**
- GitHub sends an HTTP POST request (the **webhook**) to Jenkins.
- Jenkins receives the request at a special endpoint (e.g. `/github-webhook/`).
- Jenkins triggers the appropriate job (e.g. a **Pipeline** or **Multibranch Pipeline**).
- Jenkins starts building and testing your updated code.

## Creating a GitHub webhook

This guide will outline how to setup a github webhook triggering a build on each push to the repository’s dev branch. Once triggered, our job will clone the new push, build it, and test it.

### Configure the Jenkins Job

- Go to the configuration page of your Jenkins project.
- check **GitHub project**
    - **Project URL:** Github repo URL
- Under **Source Code Management**, check **Git**
    - **Repository URL:** provide the SSH remote for your git repo (remove .git from the end)

        ![GitHub SSH link](https://github.com/ArzArcanum/tech504/blob/main/documentation/gitSshCred.png) 
    - **Credentials →** Add → Jenkins
        - **Domain:** Global credentials (unrestricted)
        - **Kind:** SSH Username with private key
            - **Scope:** Global
            - **ID:** A sensible ID for your key pair.
            - **Description**: A description of your key pair
            - **Username:** same as ID
            - **Do not** check **Treat username as secret**
            - **Private key → Enter directly**
                - Paste in your private key
            - **Do not** enter a P**assphrase.**
        - Click **Add**.
    - Select your new **Credentials** from the drop-down box.
    - **Branches to build → Add branch →** */your-branch-name
    - **Repository browser:** (auto)
- Under **Build Triggers**, check the desired trigger condition.
- Under **Build Environment**, check **Provide Node & npm bin/ folder to PATH**
    - **NodeJS Installation:** NodeJS version 20
    - **npmrc file:** - use system default -
    - **Cache location:** Default
- **Save changes.**

## Add Key on GitHub

- On your GitHub repo page, go to **Settings → Deploy keys → Add deploy key**
- **Name:** Preferably same as the ID you gave to your Jenkins credentials.
- **Key:** paste in your public key
- Check **Allow write access**
- **Add key**

## Configure Webhook on GitHub

- On your GitHub repo page, go to **Settings → Webhooks → Add webhook**
- **Payload URL:** [Jenkins_server_URL]/github-webhook/
- **Content type:** application/x-www-form-urlencoded
- **Secret:** leave blank
- **SSL verification:** Enabled
- **Trigger events:** for the demo, choose **Just the push event.**
- Check **Active**.
- **Add webhook**.