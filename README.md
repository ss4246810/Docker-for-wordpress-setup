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

## Export your local database for cPanel

Complete the local WordPress installer before exporting. With Docker running, use Bash, macOS Terminal, Git Bash, or WSL from the repository root:

```sh
docker compose up -d
mkdir -p backups
docker compose exec -T db sh -c \
  'MYSQL_PWD="$MYSQL_PASSWORD" mysqldump --single-transaction --no-tablespaces -u "$MYSQL_USER" "$MYSQL_DATABASE"' \
  > "backups/wordpress-$(date +%Y%m%d-%H%M%S).sql"
```

The command writes a timestamped SQL file under `backups/`. If the export prints an error, treat the output file as incomplete and retry after fixing the error. Git ignores SQL exports. Keep them private because they contain WordPress account records and site data.

1. In cPanel, create an empty database and assign a database user with privileges on it. In **phpMyAdmin**, select that database, open **Import**, choose the SQL file, and submit it. Use a fresh database to avoid replacing existing tables.
2. Configure hosted WordPress to use the destination database name, database user, password, and host. Check that `$table_prefix` in `wp-config.php` matches the imported tables, usually `wp_`.
3. Use a WordPress-aware migration tool to update URLs from your actual local address to your hosted HTTPS domain. Upload your plugin and theme separately and copy any files from `wp-content/uploads/`. The SQL export contains attachment records, while the media files live in the WordPress volume.
4. Check that you can reach the homepage, sign in to WordPress admin, and load any migrated images. Keep the SQL file outside the public web root.

See [cPanel phpMyAdmin](https://docs.cpanel.net/cpanel/databases/phpmyadmin/) and the [WordPress migration guide](https://developer.wordpress.org/advanced-administration/upgrade/migrating/).
