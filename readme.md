# Local Development

Prototype locally with Python (zero install):

```bash
cd ~/InTune/ai-meta-repo/personal-website
python3 -m http.server 8080
```

Then open http://localhost:8080

# Redeploy to Production

After pushing changes to GitHub, SSH into the droplet and run the deploy script:

```bash
ssh root@137.184.214.204
cd /tmp/website-setup
git pull
sudo bash deploy/deploy.sh
```

This pulls the latest code from GitHub, copies updated files to the web root, and reloads Nginx (~30 seconds).


# Two domains, one web root

- `bazzanotech.com` is the consultancy: `index.html`, `services.html`, `work.html`, `about.html`, `contact.html`.
- `joshbazzano.com` is the personal site: it serves `josh.html` at `/`, plus `projects.html`.
- Each links to the other. The routing is in `deploy/nginx.conf`.

`deploy/deploy.sh` copies site files only. After changing `deploy/nginx.conf`, also install it on the droplet:

```bash
sudo cp /etc/nginx/sites-available/bazzanotech.com /root/bazzanotech.com.nginx.bak
sudo cp deploy/nginx.conf /etc/nginx/sites-available/bazzanotech.com
sudo nginx -t && sudo systemctl reload nginx
```
