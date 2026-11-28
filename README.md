# Ansible Docker Deployment

This project:

- Installs and starts Docker on the EC2 instance.
- Installs the Docker Compose plugin and adds `ec2-user` to the Docker group.
- Copies the Compose file to the instance, logs in to Docker Hub, and starts
  the Java, MySQL, and phpMyAdmin containers.
- Uses AWS EC2 dynamic inventory to discover instances and group them by tags;
  static hosts can also be configured.

The infrastructure used for this Ansible project is created with the
[aws-infrastructure-terraform repository](https://github.com/AnantLuthra/aws-infrastructure-terraform/tree/for_ansible).

## What gets deployed

[`docker-compose-full.yaml`](./docker-compose-full.yaml) starts:

- The Java application on port `8080`
- MySQL on port `3306`, with a named volume for its data
- phpMyAdmin on port `8083`

## Requirements

- Python 3 and a virtual environment on the Ansible control machine
- SSH access and a supported Linux distribution on the target
- AWS credentials configured on the control machine when using dynamic inventory
- Docker Hub credentials for the playbooks' `docker_login` task

Install the Python dependencies and Ansible collections:

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
ansible-galaxy collection install -r requirements.yml
```

The playbooks load `credentials.yaml` for the `dockerhub_pass` variable. Create
it locally (it is gitignored), preferably with Ansible Vault:

```bash
ansible-vault create credentials.yaml
```

Add `dockerhub_pass: <your Docker Hub password>` to the encrypted file, then
pass `--ask-vault-pass` when running a playbook.

## Inventory

`ansible.cfg` sets `./inventory` as the default inventory directory, so the
AWS dynamic inventory is used without passing `-i`. The project includes:

- [`inventory/hosts`](./inventory/hosts) contains static hosts and their
  connection settings. This file is ignored by Git; create it locally with
  your host IPs, inventory groups, SSH user, private-key path, and Python
  interpreter.
- [`inventory/inventory_aws_ec2.yaml`](./inventory/inventory_aws_ec2.yaml)
  configures the AWS EC2 dynamic inventory plugin for `ap-south-1` and groups
  instances by tags.

The inventory plugins for both files are enabled in `ansible.cfg`. To inspect
the default inventory or the static inventory specifically:

```bash
ansible-inventory --graph
ansible-inventory -i inventory/hosts --graph
```

## Deploy

For the current AWS dynamic inventory setup, run:

From the project root:

```bash
ansible-playbook deploy-docker.yaml
```

The playbook targets `tag_Name_prod_server`; make sure your EC2 tags,
AWS credentials, and SSH access are configured. If `credentials.yaml` is
encrypted with Ansible Vault, add `--ask-vault-pass` to the command.

For static hosts, [`deploy-docker-new-user.yaml`](./deploy-docker-new-user.yaml)
targets the `docker_server` group in `inventory/hosts`:

```bash
ansible-playbook -i inventory/hosts deploy-docker-new-user.yaml --ask-vault-pass
```

The ignored local files you need to create or configure are `inventory/hosts`
for static hosts and `credentials.yaml` for Docker Hub credentials. Keep your
SSH private key in your local `~/.ssh` directory and point the inventory to it;
do not commit keys or passwords.

## Tear down the containers

Stop and remove the containers and Compose network on the EC2 instances:

```bash
ansible tag_Name_prod_server -m ansible.builtin.command \
  -a "docker compose -f /home/ec2-user/docker-compose.yaml down"
```

This keeps the `mysql-data` volume, so database data is retained. To also
remove that volume and permanently delete its data, use `down --volumes`
instead. Teardown removes the Compose containers/network only; it does not
remove Docker or the EC2 infrastructure.

## Playbook notes

- `deploy-docker.yaml` is currently written for EC2: it uses `yum`, assumes the
  `ec2-user` account, and targets the `tag_Name_prod_server` inventory group.
  Running it on a DigitalOcean Droplet requires changes for the Droplet's
  operating system, SSH user, and inventory.
- `deploy-docker-new-user.yaml` creates an `anant` user instead of assuming
  `ec2-user` exists. It is a more general starting point, but it still uses
  `yum` and assumes a systemd-based Linux host. Replace its example user
  password hash before using it.
- The compose file contains example application and database settings. Change
  them to suit your deployment before exposing the services.
