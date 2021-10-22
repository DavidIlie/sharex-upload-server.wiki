> This guide assumes you already have a running version of the [ShareX Upload Server](https://github.com/davidilie/sharex-upload-server), if you don't have a upload server setup you can follow the [installation guide](https://github.com/davidilie/sharex-upload-server/wiki/Installation-Guide).

There are three ways in which you can upgrade your instance.

-   [docker-compose](#upgrading-with-docker-compose) (Dead Easy)
-   [Ansible](#upgrading-with-ansible) (Dead Easy)
-   [The alternative way](#upgrading-the-alternate-way) (Depends)

## Upgrading with docker-compose

You would need to pull the latest code on your server:

```bash
cd sharex-upload-server/deployment/docker-compose
git pull
```

This makes sure that the latest code is part of the `docker-compose` config.

Afterwards you can run the `docker-compose` command again to update the images:

```bash
docker-compose up -d
```

## Upgrading with Ansible

You would need to pull the latest code:

```bash
cd sharex-upload-server/deployment/docker-compose
git pull
```

Afterwards you run the playbook again:

```bash
ansible-playbook main.yml --become --ask-become-pass
```

## Upgrading the alternate way

If you run this in environments such as Kubernetes, the only thing you would need to do is tell your system to redownload the images. This could be a `rollout restart` with Kubernetes, or whatever it is for you.
