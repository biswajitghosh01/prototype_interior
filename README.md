# Studio Habitat

A small, responsive, static interior-design portfolio demo built with plain
HTML and CSS. It does not require a build step, package manager, or application
server. The portfolio images are loaded from Unsplash and require an internet
connection.

## Run locally

From the project directory:

```sh
python3 -m http.server 8000
```

On Windows, use `py -m http.server 8000`. Open <http://localhost:8000>.

## Deploy with Docker

Install Docker Engine or Docker Desktop, then run these commands from the
project directory:

```sh
docker build -t studio-habitat .
docker run -d --name studio-habitat --restart unless-stopped -p 8080:80 studio-habitat
```

Open <http://localhost:8080> (or `http://SERVER_ADDRESS:8080` on a remote
server). Allow inbound TCP port 8080 in the server firewall or cloud network
rules if you use this port directly. For a public production site, use a
reverse proxy with HTTPS and expose only the required web ports.

To update the site after changing its files, rebuild and replace the container:

```sh
docker build -t studio-habitat .
docker stop studio-habitat
docker rm studio-habitat
docker run -d --name studio-habitat --restart unless-stopped -p 8080:80 studio-habitat
```

## Deploy to Ubuntu Server with Nginx

1. Connect to the server over SSH. Install Nginx:

   ```sh
   sudo apt update
   sudo apt install -y nginx
   ```

2. Copy the site files to the web root (run this from the project directory):

   ```sh
   sudo mkdir -p /var/www/studio-habitat
   sudo cp index.html styles.css /var/www/studio-habitat/
   sudo chown -R www-data:www-data /var/www/studio-habitat
   ```

3. Create an Nginx site configuration. Replace `example.com` with your
   domain, or use the server's IP address:

   ```sh
   sudo tee /etc/nginx/sites-available/studio-habitat >/dev/null <<'EOF'
   server {
       listen 80;
       listen [::]:80;
       server_name example.com;
       root /var/www/studio-habitat;
       index index.html;

       location / {
           try_files $uri $uri/ =404;
       }
   }
   EOF
   ```

4. Enable and validate the site, then reload Nginx:

   ```sh
   sudo ln -s /etc/nginx/sites-available/studio-habitat /etc/nginx/sites-enabled/studio-habitat
   sudo nginx -t
   sudo systemctl reload nginx
   ```

   If the default Nginx site claims the same host/IP, disable it with
   `sudo rm /etc/nginx/sites-enabled/default`, then run `sudo nginx -t` and
   reload Nginx again. If UFW is enabled, allow web traffic with
   `sudo ufw allow 'Nginx Full'`.

5. Point your domain's DNS at the server and configure HTTPS before using the
   site publicly. For example, Certbot can configure a Let's Encrypt
   certificate for Nginx.

To publish changes later, copy the updated `index.html` and `styles.css` into
`/var/www/studio-habitat`; a web-server reload is not normally required for
static-file changes.

## Deploy to Windows Server with IIS

1. In **Server Manager**, choose **Add roles and features** and install the
   **Web Server (IIS)** role with **Static Content** enabled. Alternatively,
   from an elevated PowerShell prompt:

   ```powershell
   Install-WindowsFeature Web-Server, Web-Static-Content -IncludeManagementTools
   ```

2. Create a folder such as `C:\inetpub\studio-habitat` and copy `index.html`
   and `styles.css` into it. Keep both files in the same folder.

3. Open **Internet Information Services (IIS) Manager**. Right-click
   **Sites** → **Add Website**. Set:
   - **Site name:** `Studio Habitat`
   - **Physical path:** `C:\inetpub\studio-habitat`
   - **Binding type:** `http`
   - **IP address:** the server address or **All Unassigned**
   - **Port:** `80` (use a different port if another site already uses it)
   - **Host name:** your domain, if configured

4. Ensure the Windows Firewall and any cloud firewall allow inbound TCP traffic
   on the chosen port. Browse to `http://SERVER_ADDRESS/` or the configured
   domain. If IIS does not select `index.html` automatically, open the site's
   **Default Document** feature and add `index.html`.

5. For public use, bind a valid TLS certificate to the site in IIS (**Bindings**
   → **Add** → `https`) and point the domain's DNS to the server.

To publish changes, replace the two files in the site's physical path. Configure
an HTTPS binding before collecting any real customer information.

## Before publishing

- Replace the fictional studio name, placeholder contact details, service
  descriptions, and illustrative portfolio text with accurate content.
- Use only images that the site owner has permission to publish.
- The enquiry form is a demo only: it displays a notice and does not send or
  store enquiries. Connect it to a secure backend or a trusted form provider
  before collecting customer data.
