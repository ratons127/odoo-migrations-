# Odoo Server Migration Notes

This repository documents the Linux commands used to migrate an Odoo server from:

- Source: `103.149.105.108`
- Target: `103.149.105.160`
- Domain: `career.betopiagroup.com`
- Stack: Odoo 19.0, PostgreSQL 16, nginx, certbot

Credentials are intentionally not stored here.

## 1. Source Server Inventory

Run on the old server to identify Odoo, PostgreSQL, config, and nginx:

```bash
hostname
whoami
cat /etc/os-release
systemctl list-units --type=service --all | grep -Ei 'odoo|postgres|nginx'
ps -ef | grep -Ei '[o]doo|[p]ostgres|[n]ginx'
sed -n '1,220p' /etc/odoo/odoo.conf
systemctl cat odoo.service
ls -la /opt/odoo
/opt/odoo/venv/bin/python3 /opt/odoo/odoo/odoo-bin --version
sudo -u postgres psql -Atqc "select datname from pg_database where datistemplate = false order by datname;"
sudo -u postgres psql -Atqc "select datname||E'\t'||pg_size_pretty(pg_database_size(datname)) from pg_database where datname='abcd';"
find /opt/odoo/.local/share/Odoo -maxdepth 3 -type d | sed -n '1,100p'
sed -n '1,220p' /etc/nginx/sites-available/odoo
certbot certificates
```

## 2. Create Backup on Source Server

Run on `103.149.105.108`:

```bash
STAMP=$(date +%Y%m%d-%H%M%S)
BACKUP_DIR=/tmp/odoo-migration-$STAMP
mkdir -p "$BACKUP_DIR"
chown postgres:postgres "$BACKUP_DIR"

sudo -u postgres pg_dump -Fc -d abcd -f "$BACKUP_DIR/abcd.dump"
chown root:root "$BACKUP_DIR/abcd.dump"

tar -C / -czf "$BACKUP_DIR/opt-odoo.tar.gz" opt/odoo

mkdir -p "$BACKUP_DIR/etc-snapshot"
cp -a /etc/odoo "$BACKUP_DIR/etc-snapshot/"
cp -a /etc/systemd/system/odoo.service "$BACKUP_DIR/etc-snapshot/"
cp -a /etc/nginx/sites-available/odoo "$BACKUP_DIR/etc-snapshot/nginx-odoo-site"
cp -a /etc/nginx/sites-enabled/odoo "$BACKUP_DIR/etc-snapshot/nginx-odoo-site-enabled"
cp -a /etc/letsencrypt "$BACKUP_DIR/etc-snapshot/letsencrypt"
tar -C "$BACKUP_DIR" -czf "$BACKUP_DIR/etc-snapshot.tar.gz" etc-snapshot
rm -rf "$BACKUP_DIR/etc-snapshot"

ls -lh "$BACKUP_DIR"
```

## 3. Prepare the Target Server

Run on `103.149.105.160`:

```bash
sudo apt-get update
sudo DEBIAN_FRONTEND=noninteractive apt-get install -y \
  postgresql postgresql-client nginx certbot python3-certbot-nginx

psql --version
nginx -v
certbot --version
df -h /
free -h
```

## 4. Transfer Migration Files

Files transferred from source to target:

- `abcd.dump`
- `opt-odoo.tar.gz`
- `etc-snapshot.tar.gz`

On the target server, the files were staged in:

```bash
mkdir -p /home/erp/migration
ls -lh /home/erp/migration
```

## 5. Restore Odoo Stack on Target

Run on `103.149.105.160`:

```bash
sudo groupadd --system odoo || true
sudo useradd --system --gid odoo --home-dir /opt/odoo --shell /usr/sbin/nologin odoo || true

sudo mkdir -p /opt /etc/odoo /var/log/odoo
sudo tar -xzf /home/erp/migration/opt-odoo.tar.gz -C /
sudo tar -xzf /home/erp/migration/etc-snapshot.tar.gz -C /tmp

sudo cp -a /tmp/etc-snapshot/odoo/. /etc/odoo/
sudo cp -a /tmp/etc-snapshot/odoo.service /etc/systemd/system/odoo.service
sudo cp -a /tmp/etc-snapshot/nginx-odoo-site /etc/nginx/sites-available/odoo
sudo ln -sfn /etc/nginx/sites-available/odoo /etc/nginx/sites-enabled/odoo
sudo cp -a /tmp/etc-snapshot/letsencrypt/. /etc/letsencrypt/
sudo rm -f /etc/nginx/sites-enabled/default

sudo chown -R odoo:odoo /opt/odoo /etc/odoo /var/log/odoo
```

## 6. Restore PostgreSQL Database

Run on `103.149.105.160`:

```bash
sudo -u postgres psql -tc "SELECT 1 FROM pg_roles WHERE rolname='odoo'" | grep -q 1 || \
sudo -u postgres psql -c "CREATE ROLE odoo LOGIN CREATEDB PASSWORD 'YOUR_DB_PASSWORD';"

sudo cp /home/erp/migration/abcd.dump /tmp/abcd.dump
sudo chmod 644 /tmp/abcd.dump

sudo -u postgres dropdb --if-exists abcd
sudo -u postgres createdb -O odoo -E UTF8 --locale=C.UTF-8 -T template0 abcd
sudo -u postgres pg_restore --no-owner --role=odoo -d abcd /tmp/abcd.dump
```

## 7. Start Services on Target

Run on `103.149.105.160`:

```bash
sudo systemctl daemon-reload
sudo systemctl enable postgresql nginx odoo
sudo systemctl restart postgresql
sudo systemctl restart odoo
sudo nginx -t
sudo systemctl restart nginx
sudo systemctl is-active odoo nginx postgresql
```

## 8. Final Cutover Sync

After DNS work and before final switchover, stop writes on the old server and take a final snapshot.

Run on `103.149.105.108`:

```bash
systemctl stop odoo
systemctl is-active odoo || true

STAMP=$(date +%Y%m%d-%H%M%S)
CUTOVER_DIR=/tmp/odoo-cutover-$STAMP
mkdir -p "$CUTOVER_DIR"
chown postgres:postgres "$CUTOVER_DIR"

sudo -u postgres pg_dump -Fc -d abcd -f "$CUTOVER_DIR/abcd-final.dump"
chown root:root "$CUTOVER_DIR/abcd-final.dump"

tar -C /opt/odoo/.local -czf "$CUTOVER_DIR/odoo-local-final.tar.gz" share/Odoo
ls -lh "$CUTOVER_DIR"
```

Transfer these to the target:

- `abcd-final.dump`
- `odoo-local-final.tar.gz`

Then restore on `103.149.105.160`:

```bash
sudo systemctl stop odoo

sudo cp /home/erp/migration/abcd-final.dump /tmp/abcd-final.dump
sudo chmod 644 /tmp/abcd-final.dump

sudo -u postgres dropdb --if-exists abcd
sudo -u postgres createdb -O odoo -E UTF8 --locale=C.UTF-8 -T template0 abcd
sudo -u postgres pg_restore --no-owner --role=odoo -d abcd /tmp/abcd-final.dump

sudo rm -rf /opt/odoo/.local/share/Odoo
sudo mkdir -p /opt/odoo/.local
sudo tar -xzf /home/erp/migration/odoo-local-final.tar.gz -C /opt/odoo/.local

sudo chown -R odoo:odoo /opt/odoo/.local /opt/odoo /etc/odoo /var/log/odoo

sudo systemctl start postgresql
sudo systemctl start odoo
sudo nginx -t
sudo systemctl reload nginx
```

## 9. SSL and DNS Validation

Run on the target:

```bash
curl -I -s http://127.0.0.1:8069
curl -I -s -H 'Host: career.betopiagroup.com' http://127.0.0.1
curl -k -I -s -H 'Host: career.betopiagroup.com' https://127.0.0.1
sudo certbot certificates
sudo certbot renew --dry-run
```

Check public DNS:

```bash
nslookup career.betopiagroup.com
```

## 10. Temporary Proxy on Old Server During DNS Propagation

When authoritative DNS still pointed to the old server, old nginx was kept alive as a proxy to the new server.

Example old-server nginx shape:

```nginx
server {
  listen 80;
  server_name career.betopiagroup.com;

  location /.well-known/acme-challenge/ {
    proxy_pass http://103.149.105.160;
    proxy_set_header Host $host;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;
  }

  location / {
    return 301 https://$host$request_uri;
  }
}

server {
  listen 443 ssl;
  server_name career.betopiagroup.com;

  ssl_certificate /etc/letsencrypt/live/career.betopiagroup.com/fullchain.pem;
  ssl_certificate_key /etc/letsencrypt/live/career.betopiagroup.com/privkey.pem;
  include /etc/letsencrypt/options-ssl-nginx.conf;
  ssl_dhparam /etc/letsencrypt/ssl-dhparams.pem;

  location /.well-known/acme-challenge/ {
    proxy_pass http://103.149.105.160;
    proxy_set_header Host $host;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto https;
  }

  location / {
    proxy_pass http://103.149.105.160:8069;
    proxy_set_header Host $host;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto https;
  }
}
```

## 11. Post-Migration Fixes Applied on Target

### Raise nginx upload size

```nginx
client_max_body_size 32m;
```

### Restart nginx

```bash
sudo nginx -t
sudo systemctl reload nginx
```

### Restart Odoo after Python code changes

```bash
sudo systemctl restart odoo
```

## 12. Final Verification Commands

Run on `103.149.105.160`:

```bash
systemctl is-active odoo nginx postgresql
df -h /
free -h
ss -tulpn | grep -E ':22 |:80 |:443 |:8069 |:5432 '
curl -I https://career.betopiagroup.com
curl -I https://career.betopiagroup.com/candidate/jobs/44
sudo journalctl -u odoo -n 50 --no-pager
sudo tail -n 50 /var/log/nginx/error.log
sudo tail -n 50 /var/log/postgresql/postgresql-16-main.log
```

## Notes

- The database locale had to be restored with `template0` and `C.UTF-8`.
- The Odoo filestore and sessions are under `/opt/odoo/.local/share/Odoo`.
- Migration included code, PostgreSQL data, filestore, nginx config, systemd unit, and Let’s Encrypt files.
