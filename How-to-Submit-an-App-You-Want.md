How to Submit an App You Want

Prerequisites:
- The project should be an active open-source project.
- It should provide an officially maintained Docker image.
- You should understand Docker and Docker Compose.

Process:
1. Fork the 1Panel appstore repository.
2. Clone the `dev` branch to your local machine.
3. Create a new branch such as `app/<app-name>`.
4. Create the app files. Each app needs:
   - a root folder named by the app key
   - `logo.png`, root `data.yml`, and `README.md`
   - one folder per version
   - inside each version: `data.yml`, `data/`, optional `scripts/`, and `docker-compose.yml`
5. Fill in the root `data.yml` with metadata such as key, name, tags, type, website, GitHub, and docs.
6. Fill in the version `data.yml` to define installation form fields, defaults, validation rules, and dependencies.
7. Write `docker-compose.yml` using the declared environment variables.
8. Optional scripts supported by 1Panel: `init.sh`, `upgrade.sh`, and `uninstall.sh`.
9. Test locally by uploading the app directory to `/opt/1panel/resource/apps/local`, then refresh the app list in 1Panel.
10. Commit, push, and open a Pull Request to `1Panel-dev/appstore`.
