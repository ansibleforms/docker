# Changelog

Each release of the docker setup has the version of the AnsibleForms release it follows, and is published with it.
The changes made to the setup between two releases wait under Unreleased and go out with the next one.

## Unreleased

## 7.14.0

The Docker Compose setup of [AnsibleForms 7.14.0](https://github.com/ansibleforms/ansibleforms/releases/tag/7.14.0).

### Fixed

- **The comments in `.env` give the app's defaults since 7.6.0:** finished jobs are kept for 90 days
  (`JOB_RETENTION_DAYS`) and 30 nightly backups are kept (`NIGHTLY_BACKUP_RETENTION`).
  To keep every job, set `JOB_RETENTION_DAYS=0`

## 7.13.0

The Docker Compose setup of [AnsibleForms 7.13.0](https://github.com/ansibleforms/ansibleforms/releases/tag/7.13.0).

### Changed

- **The several-nodes example runs MariaDB 12.3 LTS:** an existing 11.8 database is upgraded when it starts.
  Back it up first, as 11.8 cannot start on it afterwards

## 7.12.0

The Docker Compose setup of [AnsibleForms 7.12.0](https://github.com/ansibleforms/ansibleforms/releases/tag/7.12.0).

### Fixed

- **A runner's jobs may write the roles and collections:** the Galaxy install playbook works again
  ([ansibleforms/ansibleforms#1758](https://github.com/ansibleforms/ansibleforms/issues/1758))

## 7.11.0

The Docker Compose setup of [AnsibleForms 7.11.0](https://github.com/ansibleforms/ansibleforms/releases/tag/7.11.0).

## 7.10.0

The Docker Compose setup of [AnsibleForms 7.10.0](https://github.com/ansibleforms/ansibleforms/releases/tag/7.10.0).

## 7.9.0

The Docker Compose setup of [AnsibleForms 7.9.0](https://github.com/ansibleforms/ansibleforms/releases/tag/7.9.0).

## 7.8.0

The Docker Compose setup of [AnsibleForms 7.8.0](https://github.com/ansibleforms/ansibleforms/releases/tag/7.8.0).

## 7.7.0

The Docker Compose setup of [AnsibleForms 7.7.0](https://github.com/ansibleforms/ansibleforms/releases/tag/7.7.0).

## 7.6.0

The Docker Compose setup of [AnsibleForms 7.6.0](https://github.com/ansibleforms/ansibleforms/releases/tag/7.6.0).

## 7.5.0

The Docker Compose setup of [AnsibleForms 7.5.0](https://github.com/ansibleforms/ansibleforms/releases/tag/7.5.0).

## 7.4.2

The Docker Compose setup of [AnsibleForms 7.4.2](https://github.com/ansibleforms/ansibleforms/releases/tag/7.4.2).

## 7.4.1

The Docker Compose setup of [AnsibleForms 7.4.1](https://github.com/ansibleforms/ansibleforms/releases/tag/7.4.1).

## 7.4.0

The Docker Compose setup of [AnsibleForms 7.4.0](https://github.com/ansibleforms/ansibleforms/releases/tag/7.4.0).

## 7.3.0

The Docker Compose setup of [AnsibleForms 7.3.0](https://github.com/ansibleforms/ansibleforms/releases/tag/7.3.0).
