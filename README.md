# AnsibleForms Docker Compose

[![CI](https://img.shields.io/github/actions/workflow/status/ansibleforms/docker/ci.yml?branch=main&label=CI)](https://github.com/ansibleforms/docker/actions/workflows/ci.yml)
[![License](https://img.shields.io/badge/license-GPL--3.0-blue)](LICENSE)
[![Docs](https://img.shields.io/badge/docs-ansibleforms.com-informational)](https://ansibleforms.com)

A Docker Compose setup that runs [AnsibleForms](https://github.com/ansibleforms/ansibleforms) with its MySQL
database, sample playbooks and sample forms, so docker and docker compose are all you need to get started.
The full installation guide is at [ansibleforms.com](https://ansibleforms.com/installation).

## Getting started

Clone the repository, review the settings in `.env` (change every password), and start the stack.
The app then listens on https://localhost with a self-signed certificate; log in as `admin` with the `ADMIN_PASSWORD`
of `.env`. While that is still the public default, `AnsibleForms!123`, the app first asks you to choose a new password.

```bash
git clone https://github.com/ansibleforms/docker.git ansibleforms
cd ansibleforms
sudo chown -R 1000:1000 data
sed -i "s/^ENGINE_SOCKET_GID=.*/ENGINE_SOCKET_GID=$(stat -c %g /var/run/docker.sock)/" .env
docker compose up -d
```

The `chown` gives `data/` to the user the containers run as (uid 1000), and the `sed` lets the Runner start jobs through Docker's socket.

## What you get

Everything under `data/` is mounted into the containers and survives a restart or an upgrade.

- The Controller, a Runner and a MySQL database, started in the right order
- A Runner that runs each playbook in its own container, with ansible, Python 3 and Galaxy collections
- A config seed, `data/seed.yaml`, that registers the `rte` container as the default runner
- A database user of its own for the app, with rights on its schema only
- Demo roles and categories (`data/roles`, `data/categories`) and sample forms
- Sample maintenance playbooks and a `dummy.yaml` playbook
- Sample custom JavaScript functions and jq definitions to extend AnsibleForms
- Docker or Podman, chosen with `RTE_ENGINE` and `ENGINE_SOCKET` in `.env`
- A setup for several nodes in [scale/](scale), with its own [README](scale/README.md)

## The AnsibleForms ecosystem

The repositories that make up AnsibleForms:

| Repository | Description |
| ---------- | ----------- |
| [controller](https://github.com/ansibleforms/ansibleforms) | The Controller: self-service forms, Designer, REST API and jobs |
| [installer](https://github.com/ansibleforms/installer) | Installs or upgrades a Controller, Runner or Builder in one command |
| [docker](https://github.com/ansibleforms/docker) | Docker Compose setup for the Controller, with MySQL and samples |
| [helm-charts](https://github.com/ansibleforms/helm-charts) | Helm chart for the Controller and its database on Kubernetes |
| [runner](https://github.com/ansibleforms/runner) | The Runner: runs the Controller's playbooks and workflows in containers |
| [builder](https://github.com/ansibleforms/builder) | The Builder: builds the Ansible execution environments |
| [rte](https://github.com/ansibleforms/rte) | Ready-made Ansible execution environments (RTE): base, core and full |
| [website](https://github.com/ansibleforms/website) | Source of the documentation at ansibleforms.com |

## Contributing

Contributions are welcome. Start with these files:

- [CONTRIBUTING.md](CONTRIBUTING.md): how to propose a change and open a pull request
- [SECURITY.md](SECURITY.md): how to report a security issue

## License

[GPL-3.0](LICENSE).
