# Jenkins macOS nodes for Mantid

This describes how to deploy a macOS build node. Such a node is able to perform any of the macOS jobs.

## Prerequisites

- Access to the Keeper password manager and the `ISIS Jenkins Nodes` file.
- Access to the [`mantidproject/dockerfiles`](https://github.com/mantidproject/dockerfiles) repository.
- If the machine was already setup, you will need your SSH key adding to the list so you can connect remotely.

## Ansible Vault

Names and Jenkins Secrets for existing nodes are stored in this repository, encrypted, by Ansible Vault. Set this up locally so that you can access and amend any relevant secrets.

- Create a new file in this directory called `vault-password.txt`. Ensure it is not being tracked by git.
- Copy the password, stored in Keeper, for the "Mac Inventory Ansible Vault" into this password file.
- The `inventory_template.txt` file contains the names and secrets for all macOS nodes currently setup at ISIS.
- When performing operations on macOS nodes, use the following to view the template and use it to create a regular `inventory.txt` file for the nodes you want to deploy.

```sh
ansible-vault view --vault-password-file vault-password.txt inventory_template.txt > inventory.txt
```
- If a new node has been created on Jenkins, or a new Mac has been set up, edit the file to add the new hostnames, Jenkins node names, and secrets to the template:

```sh
ansible-vault edit --vault-password-file vault-password.txt inventory_template.txt
```

- If the entire inventory template is copied, then `--limit <TAG>` can be used in any ansible commands to only run playbooks on specific nodes. For example:

```sh
ansible-playbook --limit ndw2559 clean-jenkins-agents.yml -i inventory.txt  -u mantidbuilder -t pr
```

## Manual Setup

There are few steps that need to be manually taken on a brand new machine before ansible can take over. Note that some of the settings may move as the macOS version increases, so you may have to search for them.

- Login to the provided administrator account.
- Set up a `mantidbuilder` user on the new machine:

    - Open the `System Preferences -> Users & Groups` menu.
    - Press the `+` button below the list of users and add a new administrator account. Use `mantidbuilder` for both the name fields and provide a strong password.

- Enable remote access:

    - Open `System Preferences -> Sharing`. May also be `System Preferences -> General -> Sharing`.
    - Enable `Remote Login` for all users and allow full disk access.
    - Make a note of the `ssh` login instructions, especially the hostname after the `@`.
    - Store the chosen password and the hostname in the `ISIS Jenkins Nodes` file in Keeper.
    - Enable `Remote Management` for all users.
    - Click the `i` button and enable `VNC viewers may control screen with password`.

- Set security settings to allow for builds and consistent access:

    - Open `System Preferences -> Security & Privacy`.
    - In `General`, untick the `Require password [...] after sleep or screensaver begins` checkbox.
    - In `FileVault` press the button to `Turn Off FileVault`.
        - FileVault encrypts the contents of the disk until the first login. This means that the `ssh` service is not started until someone logs in on the physical machine, which makes the machine a pain to access after reboot.

- Install XCode Command Line Tools:

    - Launch a terminal.
    - Run:

        ```sh
        xcode-select --install
        ```

    - Wait for the popup to appear and click `Install`.


- Back on the machine you will be doing the deployment on, you will need to add your SSH key to the new mac:

    ```sh
    ssh-copy-id mantidbuilder@<HOST>
    ```

## Jenkins Controller Node Creation

- Provision a new node in [Jenkins](https://builds.mantidproject.org/computer) with the following changes:
  - Set *Remote root directory* to `/jenkins_workdir`
  - Set environment variables:
    - `BUILD_THREADS` => set based on system, e.g. number of cores
    - `MANTID_DATA_STORE` => `/mantid_data`
- Once created make a note of the node's name and secret (the long string of letters and numbers)

## Deploying to the Agent

**We're calling nodes _agents_ from here on out. There's some nuance, but they're mostly interchangeable terms.**

The ansible scripts will set up the machine and connect it to the Jenkins controller ready for running builds and other jobs.

The Jenkins-specific roles (`java`, `agent`) live in `ansible/roles`. The roles that set up the machine itself (`homebrew`, `sdk`, `create_dmg`, `other_dependencies`, `settings`, `make_sudo`, `unmake_sudo`) live in [`macOS/common/roles`](../common/roles) and are shared with the [macOS GitHub runner](../github-runner/readme.md) playbook. `ansible.cfg` adds that directory to the `roles_path`, so run `ansible-playbook` from the `ansible/` directory.

### Getting the Right Environment

1. Clone the [`dockerfiles`](https://github.com/mantidproject/dockerfiles) repo and navigate to `macOS/jenkins-node/ansible`.

1. Create and activate a new conda environment for installing ansible:

    ```sh
    mamba create --prefix ./condaenv ansible
    ```

    ```sh
    mamba activate ./condaenv
    ```

    Note: You can activate the environment from anywhere by providing the full path to the `condaenv` directory.

1. Install or Update the required collections from Ansible Galaxy by running:

    ```sh
    ansible-galaxy install -r requirements.yml --force
    ```

1. Time to use that secret you made a note of. Create an `inventory.txt` file with the details of the machines to deploy to (one per line):

    ```ini
    [all]
    <IP_ADDRESS_OR_HOSTNAME_1> agent_name=<NAME_OF_AGENT_ON_JENKINS_1> agent_secret=<SECRET_DISPLAYED_ON_CONNECTION_SCREEN_1>
    <IP_ADDRESS_OR_HOSTNAME_2> agent_name=<NAME_OF_AGENT_ON_JENKINS_2> agent_secret=<SECRET_DISPLAYED_ON_CONNECTION_SCREEN_2>
    ```

    If you've forgotten the secret, it can be found under `System Information` -> `System Properties` ->  `sun.java.command` on the agent page.

    If it's not appearing there for some reason, run the following command in the [Jenkins Console](https://builds.mantidproject.org/script):

    ```groovy
    jenkins.model.Jenkins.getInstance().getComputer("<NAME_OF_AGENT_ON_JENKINS>").getJnlpMac()
    ```

### Running the Script to Deploy the Agent

1. Add your SSH key to the host by running the following in a terminal:

    ```sh
    ssh-copy-id mantidbuilder@<HOSTNAME>
    ```

2. Run the playbook to deploy to all the machines defined in your `inventory.txt` file:

    ```sh
    ansible-playbook -i inventory.txt jenkins-agent.yml -u mantidbuilder -K
    ```

3. When prompted, enter the agent's password that you made earlier. If you weren't the one who made the password, check for it in the "Mac Nodes" folder in the Mantid DevOps vault on keeper.
4. Wait for the play to complete and visit `builds.mantidproject.org/computer/NAME_OF_AGENT_ON_JENKINS`. The agent should be connected within five minutes.

    - Note: The agent is kept connected to the controller by a crontab entry that runs on every 5th minute. This means that on first setup the agent may not connect until a minute divisible by five has passed. 

## Cleaning nodes

- Before cleaning any nodes mark them temporarily offline on Jenkins and ensure no jobs are running on them before cleaning.

- Update the `inventory.txt` file [as above](#getting-the-right-environment), including only the nodes you intend to clean.

- If you haven't done it already, add your SSH key to the host.

    ```sh
    ssh-copy-id mantidbuilder@<HOSTNAME>
    ```

- The tasks in the cleaning playbook make use of tags to determine what is cleaned:

  - `pr`: Pull Requests.
  - `nightly`: Nightly deployments for main and release next.
  - `package`: Build Packages from Branch.
  - `docs`: Docs build and publish.
  - `core`: Core Team test pipeline builds.

- Run the following with the desired tags (using a comma-separated list):

    ```sh
    ansible-playbook -i inventory.txt clean-jenkins-agents.yml -u mantidbuilder -K -t pr,nightly,package,docs,core
    ```

- Set the nodes you shut down back online.

## Troubleshooting

- You may need to log in manually or by using VNC at least once to allow the ansible script to run. This can be due to FileVault blocking SSH connections until the machine is unlocked.
    - To make use of VNC from a mac: Open finder and press `Cmd+K`, then enter `vnc://<HOSTNAME>`. Use the `mantidbuilder` login for the machine.
