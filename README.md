# UniFi OS Server SSL Import Script 

> [!IMPORTANT]
> **Update this script if you installed an earlier version.** Earlier versions replaced `unifi-core.crt`, which UniFi OS Server also uses for its internal connection to `127.0.0.1`. That can make updates from the web interface fail. The current version stores your certificate separately and fixes an affected server on its next run. That run restarts UniFi OS Server twice: first so UniFi can create a new internal certificate, then to import yours.

## Check or repair an existing server

Take a backup or VM snapshot first. UniFi OS Server restarts once during the repair, or twice if a certificate was already imported.

```bash
wget https://raw.githubusercontent.com/MiranoVerhoef/UniFi-OS-Server-SSL-Import/refs/heads/main/unifi-osserver-ssl-import -O /usr/local/bin/unifi-osserver-ssl-import.sh
chmod +x /usr/local/bin/unifi-osserver-ssl-import.sh

# Set your domain and provider again: downloading replaced your settings
nano -w /usr/local/bin/unifi-osserver-ssl-import.sh

/usr/local/bin/unifi-osserver-ssl-import.sh --check    # report only
/usr/local/bin/unifi-osserver-ssl-import.sh --repair   # only repair, without importing a certificate
```

The old files are saved in `/root/unifi-core-cert-backup`. If a repair or import fails, they are put back. After `--repair` alone, browsers may show a certificate warning until you import your certificate again. If an import fails, the script skips that certificate until it is renewed or you use `--force`.

---

A script to automatically import and update SSL certificates for your UniFi OS server (`uosserver`) from multiple certificate providers. The script supports both **Let's Encrypt via Certbot** and **acme.sh**, with DNS challenge support for all out-of-the-box DNS providers. The script stops UniFi OS Server, stores the certificate in `custom_certificates`, selects it in `local.yml` and starts the server again. It then checks that the web interface uses the new certificate and that the internal connection still works, and undoes the import if either check fails.

### Choosing which certificate is used

A certificate that is active in the UniFi console (Control Plane > Console > Certificates) takes priority. The script then imports nothing, also not with `--force`, and removes its own selection from `local.yml` if there is one.

| You want to use | What to do |
|---|---|
| The console certificate | Activate it in the console, then run the script |
| The certbot or acme.sh certificate | Deactivate the console certificate, then run the script |

After an earlier import, the switch only happens when the script runs. Run it once to switch immediately, or wait for the cron job. UniFi OS Server restarts once when the certificate changes. The script does not renew console certificates.

---

### Features

- **Multiple Certificate Providers**: Support for both Certbot and acme.sh
- **acme.sh RSA and ECC Support**: Automatically detects standard RSA and `_ecc` certificate directories
- **DNS Challenge Support**: Works with Cloudflare and all supported acme.sh DNS providers
- **Smart Updates**: Automatically detects if the certificate changed and updates only if needed
- **Command Line Options**: 
  - `--force` to reinstall certificate even if unchanged
  - `--verbose` for detailed logs and command output
  - `--provider=certbot|acme` to specify certificate provider
  - `--dns=cloudflare` to specify DNS provider (for acme.sh)
- **Safety Features**: Creates backups of existing key and cert files before updating
- **Comprehensive Logging**: Logs actions to `/var/log/unifi-ssl-import.log`
- **Graceful Operation**: Clean stop/start of the UniFi controller

---

### Prerequisites

Choose one of the following certificate providers:

#### Option 1: Certbot with Let's Encrypt

##### Install Certbot and DNS plugins

Make sure you run with root privileges:

```bash
apt update
apt install letsencrypt -y
# For Cloudflare
apt install python3-certbot-dns-cloudflare -y
```

##### Create a Cloudflare credentials file

```bash
mkdir -p /root/.secrets/
touch /root/.secrets/cloudflare.ini
nano /root/.secrets/cloudflare.ini
```

Add the following content (replace with your actual token):
**Make sure the Cloudflare token includes DNS Rights**

```
dns_cloudflare_api_token = your_token_here
```

Set proper permissions:

```bash
chmod 0700 /root/.secrets/
chmod 0400 /root/.secrets/cloudflare.ini
```

##### Request a certificate with Certbot

Replace `your.domain.com` with your actual domain:

```bash
certbot certonly --key-type rsa --rsa-key-size 4096 --dns-cloudflare --dns-cloudflare-credentials /root/.secrets/cloudflare.ini -d your.domain.com --preferred-challenges dns-01
```

#### Option 2: acme.sh with DNS Challenge

##### Install acme.sh

```bash
curl https://get.acme.sh | sh -s email=my@example.com
source ~/.bashrc
```

##### Configure DNS Provider

###### Example 1: Cloudflare:

```bash
export CF_Token="your_cloudflare_api_token"
export CF_Account_ID="your_account_id"
```

###### Example 2: Hetzner DNS:

```bash
export HETZNER_Token="your_hetzner_dns_api_token"
```

##### Request a certificate with acme.sh

Replace `your.domain.com` with your actual domain. Both RSA and ECC certificates are supported by the import script.

###### RSA with Cloudflare:
```bash
acme.sh --issue --server letsencrypt --dns dns_cf -d your.domain.com --keylength 4096
```

###### ECC with Cloudflare:
```bash
acme.sh --issue --server letsencrypt --dns dns_cf -d your.domain.com --keylength ec-256
```

###### RSA with Hetzner DNS:
```bash
acme.sh --issue --server letsencrypt --dns dns_hetzner -d your.domain.com --keylength 4096
```

###### ECC with Hetzner DNS:
```bash
acme.sh --issue --server letsencrypt --dns dns_hetzner -d your.domain.com --keylength ec-256
```

acme.sh stores RSA certificates in `${ACME_HOME}/your.domain.com` and ECC certificates in `${ACME_HOME}/your.domain.com_ecc`. If both are present, the import script prefers the RSA certificate directory and falls back to ECC when no RSA directory exists.

**Important**: To get a full certificate chain we use Let's Encrypt instead of the acme.sh default ZeroSSL server by specifying `--server letsencrypt` when issuing the certificate.

---

## Install the Import Script

Download the script:

```bash
wget https://raw.githubusercontent.com/MiranoVerhoef/UniFi-OS-Server-SSL-Import/refs/heads/main/unifi-osserver-ssl-import -O /usr/local/bin/unifi-osserver-ssl-import.sh
```

Make it executable:

```bash
chmod +x /usr/local/bin/unifi-osserver-ssl-import.sh
```

Set your UniFi domain name in the script:

```bash
nano -w /usr/local/bin/unifi-osserver-ssl-import.sh
```

Look for and modify the following configuration variables:

```bash
# Domain Name:
UNIFI_HOSTNAME="unifi.example.com"

# Certificate Provider: "certbot" or "acme"
CERT_PROVIDER="certbot"

# DNS Provider (for acme.sh): "cloudflare", "hetzner", etc.
DNS_PROVIDER="cloudflare"
```

---

### Running the Script

#### Basic Usage

Run the script manually (uses configuration from script file):

```bash
/usr/local/bin/unifi-osserver-ssl-import.sh
```

#### Command Line Options

You can override the configuration using command line arguments:

```bash
# Use certbot with Cloudflare (default)
/usr/local/bin/unifi-osserver-ssl-import.sh --provider=certbot

# Use acme.sh with Hetzner DNS
/usr/local/bin/unifi-osserver-ssl-import.sh --provider=acme --dns=hetzner

# Use acme.sh with Cloudflare DNS
/usr/local/bin/unifi-osserver-ssl-import.sh --provider=acme --dns=cloudflare
# Force certificate reinstallation
/usr/local/bin/unifi-osserver-ssl-import.sh --force

# Verbose output for troubleshooting
/usr/local/bin/unifi-osserver-ssl-import.sh --verbose

# Combine multiple options
/usr/local/bin/unifi-osserver-ssl-import.sh --provider=acme --dns=hetzner --verbose --force
```

### Available Options:
- `--check` – Report whether the internal certificate is broken (changes nothing)
- `--repair` – Repair the internal certificate
- `--provider=certbot|acme` – Specify certificate provider
- `--dns=cloudflare|hetzner` – Specify DNS provider (for acme.sh only)
- `--verbose` – Show detailed output of what the script is doing
- `--force` – Force reimport of certificate even if it hasn't changed, or if it failed before

### Update check

On a normal run and with `--check`, the script looks on GitHub for a newer version of itself and prints a message if there is one. It never installs anything. If GitHub cannot be reached, the script continues as usual. Set `UPDATE_CHECK=false` at the top of the script to turn this off.

---


## To check logging:
```
tail -f /home/uosserver/.local/share/containers/storage/volumes/uosserver_data/_data/unifi-core/logs/http.log
```

## Example Crontab for Automation

Open crontab:

```bash
nano -w /etc/crontab
```

### For Certbot users:

Add the following lines to renew your certificate and update the UniFi server automatically twice a day:

```cron
0 */12 * * * root letsencrypt renew >> /home/renew_log.txt 2>&1
5 */12 * * * root /usr/local/bin/unifi-osserver-ssl-import.sh --provider=certbot >> /home/import_log.txt 2>&1
```

### For acme.sh users:

acme.sh automatically installs its own cron job for renewal. You only need to add the import script:

```cron
# Check for certificate updates twice a day
5 */12 * * * root /usr/local/bin/unifi-osserver-ssl-import.sh --provider=acme --dns=hetzner >> /home/import_log.txt 2>&1
```

### Provider-agnostic approach:

You can also set the provider in the script configuration and use:

```cron
5 */12 * * * root /usr/local/bin/unifi-osserver-ssl-import.sh >> /home/import_log.txt 2>&1
```

---

## License

[MIT](LICENSE)

---

## Author

[Mirano Verhoef](https://github.com/MiranoVerhoef)

## Contributor

[Martin Seener](https://github.com/martinseener)
[Jammin84](https://github.com/jammin84)
[Cookie Monster Coder](https://github.com/Cookie-Monster-Coder)
[Daniel Hauptmann](https://github.com/daniel-hauptmann)
