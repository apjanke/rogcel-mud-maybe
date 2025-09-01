# Configuration and Secrets

There are various configuration points and items in this system, which tell its parts (mainly code) how to hook up to other parts, and connect to the servers and services they are running on.

## Config Contexts

There are a couple main contexts, and "times", where config info can come from and when it is used.

The main sources are local config files and GitHub ("GH") secrets/environment, plus run-time server-side settings on the infrastructure where the system is running. Local config files and GitHub secrets/env are alternative means for how to supply config settings. GitHub configs are used when GitHub Actions are invoked on things that have been pushed to the GitHub repo(s), and local config files are for... well, local development and builds.

For both GitHub config and local config files, many of those things are used during the build steps, and baked in to the dist code that then gets deployed.

## Config Files and Sources

* `.env`
* `.deployment`      - ???
* `CNAME`            - Probably vestigial, from when the frontend ran on GH Pages
* `server/
  * `.env`
  * `firebase-admin.json`
  * `local.settings.json`

Plus corresponding copies of many of these things in the built `dist/` directories, which become distribution artifacts and are deployed to servers.

## Config Items
