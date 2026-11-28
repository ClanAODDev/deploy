# AOD Project Manager

Handles in-situ deployment, package updates of PHP, Node.js projects, and restarting managed processes. 

### Setup

Example `config.json`:

```json
{
    "projects": {
        "tracker-dev": {
            "deploying_user": "username",
            "path": "/path/to/project1",
            "branch": "develop",
            "container": "php-fpm-container1",
            "supervisor_process": "supervisord-process-name",
            "block_npm_updates": true
        },
        "discord-bot-dev": {
            "deploying_user": "username",
            "path": "/path/to/project2",
            "branch": "develop",
            "systemd_service": "service-name"
        }
    }
}
```

| Project Key        | Value                                                                                                   |
|--------------------|---------------------------------------------------------------------------------------------------------|
| cron_user          | User the app runs as inside the container. Used for `tracker:member-sync` and the post-deploy `optimize:clear` / `optimize` / `queue:restart`, which must write to the app's cache. Defaults to the deploying user |
| deploying_user     | User account configured to pull changes from GitHub, perform deployment tasks, etc                      |
| path               | Absolute path to the project                                                                            |
| branch             | Git branch to lock the project to. Deployments will only use this branch.                               |
| supervisor_process | If a supervisor process exists for the project, the process name (Depends on Docker)                    |
| container          | If the project runs inside a Docker container, the container name (PHP projects currently require this) |
| block_npm_updates  | Useful if the project has a `package.json` but shouldn't have a `node_modules` folder built             |
| systemd_service    | If the project runs in a systemd service, the service name to enable restarts                           |

### Usage

```
manage.py [-h] project_key {
    deploy,               # Pull the latest changes from the designated branch
    update-php,           # Run a `composer update --no-dev`
    update-node,          # Run a `npm update`
    restart-supervisor,   # Restart the designated supervisord process
    restart-service,      # Restart the designated systemd service
    revert-deployment,    # Reverts a deployment to the previous commit (defined in LAST_REVISION)
    toggle-maintenance    # Laravel-specific - toggles maintenance mode up or down
    tracker-sync          # Should only be run on the production Tracker project, syncs forum data with tracker data
}
```

### Laravel migrations

Projects with a `database/` folder run `php artisan migrate --force` inside the container as the project's `cron_user` (the user the app runs as), falling back to the `deploying_user`, so migrations can write to the app's logs and storage. If a migration fails, the deploy still refreshes the caches and restarts the queue for the checked-out code, then ends with `DEPLOY FAILED` and a non-zero exit code instead of reporting success.

### Laravel caches

After a Laravel deploy or `revert-deployment`, the script clears the cached config, routes, views and events, caches them again with `php artisan optimize`, and restarts the queue workers. If caching fails, it clears the partial cache and the app runs uncached.

Because the config is cached, edits to a project's `.env` only take effect after the next deploy, or after running `php artisan optimize` inside the container as the `cron_user`.

