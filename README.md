# WordPress Docker Starter

Run WordPress locally with PHP 8.3 and MySQL 8.4. The starter includes a custom plugin, a basic theme, and a repository skill for AI coding agents.

## 1. Get your own copy

If you are on the GitHub template page, select **Use this template → Create a new repository**. Clone the repository you created under your account and open it in your editor.

```sh
git clone YOUR_REPOSITORY_URL
cd YOUR_REPOSITORY_NAME
git remote -v
```

Confirm that `origin` points to your repository. Replace the uppercase placeholders with your repository URL and folder name.

## 2. Start WordPress

Install Git and Docker with Compose. Docker Desktop includes Compose. On Linux you can also use Docker Engine with the Compose plugin. Run these commands in the repository root.

```sh
docker version
docker compose version
cp -n .env.example .env
```

On PowerShell, use `Copy-Item .env.example .env` for the first setup. Open `.env` and fill in `DB_PASSWORD` and `DB_ROOT_PASSWORD` with two distinct local passwords. Random hexadecimal strings work well and avoid quoting issues. Keep these settings for this local database.

```sh
docker compose config --quiet
docker compose up -d
docker compose ps
```

The first run downloads images. Open [http://127.0.0.1:8080](http://127.0.0.1:8080), finish the WordPress installer, and create your WordPress administrator account. If port 8080 is in use, change `WORDPRESS_PORT` in `.env` before your first install and use that port in the browser.

## 3. Make and share your first change

1. In **Appearance → Themes**, activate **Starter Theme**. In **Plugins**, activate **Starter Plugin**.
2. Open `wp-content/themes/starter-theme/index.php`, change “Hello from the starter theme!”, then refresh your homepage. The source is mounted directly from your repository.
3. Commit and push the change to your repository.

```sh
git add wp-content/themes/starter-theme/index.php
git commit -m "Update the starter theme greeting"
git push
```

The plugin is the place to add site behavior. The theme controls what visitors see. If you work with an AI agent, see the [WordPress development skill](.agents/skills/wordpress-development/SKILL.md).

## How the pieces fit

Your browser talks to WordPress on the port in `.env`. WordPress connects to the MySQL service at `db:3306` on Docker's private network. MySQL stores posts, users, and settings in the `db_data` volume. WordPress core and uploads live in `wordpress_data`. Each developer's database and uploads are local to their machine.

Use `docker compose down` to stop the stack and preserve those volumes. `docker compose up -d` brings it back. The `down -v` option deletes both volumes.

If startup fails, look at `docker compose ps -a` and `docker compose logs --tail=50 db wordpress`. PHP debug messages are available in `wp-content/debug.log` inside the WordPress container after the first message is logged.

This Compose setup is for local development. For WordPress hosting, use the host's WordPress installation and deploy your custom plugin and theme there.
