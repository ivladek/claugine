<p align="center"><img src="static/brand/claugine-logo.png" alt="Claugine" width="390"></p>

# Claugine

**CLoud AUtomation enGINE** — a portal to run an OpenNebula-based cloud for many customers: from an organization's
registration to its projects' networks, gateways and quotas on the platforms, and day-2 operations of the sites
themselves. Project site and documentation: [claugine.com](https://claugine.com) ·
[claugine.com/docs](https://claugine.com/docs/).

## What it does

- **Customers:** self-registration of organizations (e-mail confirmation, tax-ID check, checks against automated
  and suspicious registrations), staff approval, organization admins and members, invitations, join requests.
- **Projects:** ordering and approval, deployment on the OpenNebula platforms (group, quotas, users, networks), an
  edge gateway and an internet gateway (VyOS) per project with public subnets, BGP and shaping; changes after
  deployment (speed, subnets, size) as requests for approval; existing projects can be adopted from the platforms.
- **Infrastructure:** sites, platforms, clusters, networks and address registry, secrets (encrypted), router
  configuration templates, core services of a site (name servers, front ends, route reflectors, …), host health
  over IPMI/Redfish, timers that read the platforms and compare routers with their templates.
- **Staff:** roles (super admin, resource manager, support, sales), mandatory two-factor sign-in, audit log of every
  decision, daily reports.
- **The portal itself:** e-mail through its own relay (Postfix + DKIM) or an SMTP server, encrypted backups to a local
  folder, HAProxy with Let's Encrypt in front. The Enterprise edition adds a second site with database replication
  and switch-over, and backups to an S3 bucket.

The provider's name and logo are set in Settings → Provider ("Example Cloud" is only the default).

## Install

This repository holds the **installer** only. The portal's code of both editions comes as a release bundle from
[my.claugine.com](https://my.claugine.com) on your licence key; the installer verifies its checksum before unpacking
it, and updates arrive the same way. The documentation is at [claugine.com/docs](https://claugine.com/docs/).

**From green field** — run portal/init, the installer, as one container on any Linux host that reaches your servers'
IPMI/iLO network, the cloud-core network and the internet (Docker with host networking). It installs the first
site's hosts, its OpenNebula platform and base services, then the production portal on that platform, moves what you
entered to the production portal and locks itself: from then on the production portal manages the platform. A
locked portal/init can be unlocked for a rebuild of the platform from scratch (a double confirmation on
**Installation → Run**; everything on the platform and the production portal's data are lost).

```
mkdir -p ~/claugine
sudo docker run -d --name claugine-init --network host --restart unless-stopped --stop-timeout 120 \
  -v ~/claugine:/data ghcr.io/ivladek/claugine-init:latest
```

The container runs as the folder's owner, so everything in `~/claugine` stays yours. A VyOS image to upload is
copied into `~/claugine/images/service` and picked on the VyOS row of the platform's service images.

A host with no access to the registry loads the image from the file on this repository's release instead:
`gunzip -c claugine-init-<release>-linux-amd64.tar.gz | sudo docker load`, then the same command with
`ghcr.io/ivladek/claugine-init:<release>`.

`:latest` is the newest release, the one every new licence is given. If **Installation → Licence** reports that
your licence names another release, it shows the exact commands to run that release's image on the same folder.

Open `https://<the host>:8443/`. The first sign-in chooses the password (8 characters or more): it encrypts the
installation file `~/claugine/claugine-init.yaml.enc`, which holds everything you enter, and is the sign-in
(login `claugine`). Enter the inventory; **Installation → Licence** (your key and the production portal's name)
unlocks the deployment. Keep the folder: a new container on it continues with the same password.

**A portal on an existing platform** — on an Ubuntu 26.04 VM:

```
bash claugine-install.sh --new --licence-key CLG-… --site-url https://portal.example.com
```

A licence key comes from [my.claugine.com](https://my.claugine.com); see **Licences** below. Configuration lives in
`/etc/claugine-portal/`; management commands run as `sudo claugine-manage <command>`.

## Licences

[my.claugine.com](https://my.claugine.com) provides two licences:

- **Standard — free, with no time limit on use.** No payment, ever. The key is renewed every year at no cost, which
  keeps the installer, updates and restore coming; the portal itself never stops working, renewed or not.
- **Enterprise — commercial.** The Enterprise edition (two portal nodes on one or two sites, S3 backups, every
  update channel) with full support, for a fee.

## Licence

The installer in this repository is **source-available** under the [Business Source License 1.1](LICENSE). Running
it needs a licence key from [my.claugine.com](https://my.claugine.com); the Standard licence is **free of charge**
(see **Licences** above). The portal itself is delivered under the terms of your licence with each release bundle.

### Contributions

Outside contributions are not accepted at this time.
