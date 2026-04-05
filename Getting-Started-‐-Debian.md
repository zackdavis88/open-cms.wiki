This guide will walk through all setup steps to get the application up and running locally on your Debian machine.

## Install Node Version Manager (NVM)

If you run into trouble with the following commands, the NVM documentation can be found [here](https://github.com/nvm-sh/nvm?tab=readme-ov-file#installing-and-updating).

```bash
# Install NVM
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.3/install.sh | bash

# Install NodeJS 25 w/ NVM
nvm install 25
```

## Install Postgres

You can download other versions of Postgres or troubleshoot problems with the following commands by referencing Postgres documentation [here](https://www.postgresql.org/download/).
```bash
# Install PSQL
apt install postgresql

# Connect to Postgres
sudo -u postgres psql
```

Once you are in the psql CLI, run these commands to setup a user and database.

```sql
# Run these commands in psql
CREATE USER opencmsadmin WITH ENCRYPTED PASSWORD 'SuperS3cret!';
CREATE DATABASE opencms OWNER opencmsadmin;
GRANT ALL PRIVILEGES ON DATABASE opencms TO opencmsadmin;
```

## Create Config File

Create a .env file at the root of the repository, you can use [.env.example](https://github.com/zackdavis88/open-cms/blob/dev/.env.example) as a base.

_Note: **Make sure that you use `DATABASE_` values that were used in the previous step**_

_Note: **`AUTH_SECRET` can be any string value that you want**_

###### open-cms/.env
```bash
AUTH_SECRET=loc4l@uthS3cret
AUTH_TOKEN_EXPIRATION=36000
BASE_API_URL=/api
BASE_STATIC_URL=/static
DATABASE_USERNAME=opencmsadmin
DATABASE_PASSWORD=SuperS3cret!
DATABASE_HOSTNAME=localhost
DATABASE_PORT=5432
DATABASE_NAME=opencms
DEFAULT_ITEMS_PER_PAGE=10
MAX_FILE_COUNT=5
MAX_FILE_SIZE=5242880
MAX_FILENAME_LENGTH=100
SALT_ROUNDS=10
SERVER_PORT=3000
```

## Install Node Modules

```bash
npm install
```

## Start

Running in development mode will come with nice features like automatic reloading when files change

```bash
npm run start:dev
```

Running in production mode will transpile typescript to javascript and then run the resulting build

```bash
npm run start:prod
```

When the app is successfully started you should see `Open CMS running on port 3000` in your terminal and you should be able to start sending HTTP requests to `http://localhost:3000`


## Configure HTTPS (Recommended)

Add a new entry to your `/etc/hosts` file

```
127.0.0.1 www.open-cms.com open-cms.com
```

Generate a self-signed certificate

```bash
openssl req -x509 -days 364 -out www.open-cms.com.crt -keyout www.open-cms.com.key \
-newkey rsa:2048 -nodes -sha256 \
-subj "/CN=www.open-cms.com" -extensions EXT -config <( \printf "[dn]
\nCN=www.open-cms.com\n[req]\ndistinguished_name = dn\n[EXT]
\nsubjectAltName=DNS:*.open-cms.com,DNS:open-cms.com
\nkeyUsage=digitalSignature\nextendedKeyUsage=serverAuth")
```

Install [Nginx](https://nginx.org/en/docs/install.html) and create a file `/etc/nginx/sites-available/open-cms.conf`

_Note: **`ssl_certificate` and `ssl_certificate_key` must be the correct path to the self-signed certificate you generated in the previous step**_

```
server {
    listen 80;
    server_name open-cms.com www.open-cms.com;

    location / {
        proxy_pass http://localhost:3000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    }

    listen 443 ssl;
    ssl_certificate /path/to/www.open-cms.com.crt;
    ssl_certificate_key /path/to/www.open-cms.com.key;
}
```

Restart nginx after creating the config file

```bash
sudo nginx -s reload
```

Now you should be able to start sending HTTP requests to `https://www.open-cms.com` or `https://open-cms.com`