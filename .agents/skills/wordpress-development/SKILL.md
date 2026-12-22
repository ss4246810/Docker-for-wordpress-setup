---
name: wordpress-development
description: Develop and verify changes to the custom WordPress plugin or theme in this Docker Compose starter.
---

# WordPress development

- Put features that should survive a theme switch in the plugin. Put templates and asset loading in the theme. Edit the source under wp-content on the host because the container mounts those source directories read-only.
- Use WordPress hooks and APIs. Validate and sanitize incoming values, escape rendered values at output, and pair nonce verification with capability checks for privileged form actions. Set a permission callback on any REST route and use prepared queries if custom SQL is needed.
- Run `docker compose exec -T wordpress php -l <path>` for each changed PHP file. Paths start at the WordPress root in the container. Activate the relevant component in the local dashboard when verification requires it, then exercise the changed page or action.
- When troubleshooting startup, check `docker compose ps` and service logs. MySQL initialization credentials are applied to an empty data volume. Preserve existing volumes when restarting services.
