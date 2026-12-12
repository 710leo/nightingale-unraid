# Nightingale for Unraid

[Nightingale (n9e)](https://n9e.io/) evaluates alert rules against metrics, logs and SQL data sources. This Unraid Community Applications template uses the [upstream Docker image](https://hub.docker.com/r/flashcatcloud/nightingale) and a single persistent appdata directory.

## First login

1. Install on a trusted network. Keep TCP port 17000 off the public internet.
2. Open **WebUI** in Unraid. On a fresh installation, sign in as `root` with the initial password `root.2020`. Change the password immediately.
3. Add a data source and [create an alert rule](https://n9e.io/docs/).

## Storage and updates

The startup command selects the server instead of the image's default help command. It places SQLite in `/app/data/n9e.db`, keeps the embedded database in `/app/data/tsdb` and disables the profiling and metrics endpoints. Use one container per data directory.

Stop the container and back up the entire appdata directory before changing versions. Keep the same host path when recreating the container. The default host path is `/mnt/user/appdata/nightingale`.

[Template issues](https://github.com/710leo/nightingale-unraid/issues) · [Nightingale issues](https://github.com/ccfos/nightingale/issues) · [Embedded storage](https://n9e.io/docs/install/embedded-tsdb)

The template is licensed under Apache-2.0. The image and linked assets are provided by their respective projects.
