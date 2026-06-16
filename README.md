# Pi-hole on Docker — Network-Level Ad Blocking on a Raspberry Pi 5

Everyone using the internet is fed up with ads everywhere. When I got my hands on a Raspberry Pi 5, the first thing that came to my mind was blocking ads across my entire home network — not just one browser, not just one device, but everything: phones, laptops, smart TVs, all of it.

This is how I did it using Docker on a Raspberry Pi 5.

---

## How it works

Before we go further — you need a little knowledge of computer networks to follow along. Not a lot, just the basics. If you don't have it, no problem, it just takes a bit more time.

The core idea is simple: **Pi-hole sits between your devices and the internet and acts as your DNS server.**

Normally when you visit a website, your device asks a DNS server "what's the IP address for this domain?" — like asking a phone book for a number. Pi-hole intercepts every one of those questions. If the domain being asked about is on a blocklist (ad networks, trackers, malware domains), Pi-hole returns a dead-end address (`0.0.0.0`) instead of the real one. The ad never loads because your device was told the domain doesn't exist.

That's it. No browser extension. No per-device setup. Every device on your network gets the benefit automatically.

> **Want to understand this more deeply?**
> The official Raspberry Pi tutorial explains the concept well: [Running Pi-hole on a Raspberry Pi](https://www.raspberrypi.com/tutorials/running-pi-hole-on-a-raspberry-pi/)
>
> I didn't follow that guide exactly — I used Docker instead of the traditional install — but the explanation of how Pi-hole works is solid.

---

## Why Docker

The official guide installs Pi-hole directly on the system. That works, but I love Docker — it keeps everything isolated, easy to update, easy to remove, and doesn't touch the rest of my system. My whole homelab runs on Docker, so this fits naturally.

---

## What you need

- Raspberry Pi (I'm using a Pi 5 with 16GB RAM and a 1TB NVMe SSD)
- Debian or Raspberry Pi OS installed
- Docker and Docker Compose installed
- A static IP address assigned to your Pi on your router

---

## Step 1 — Assign a static IP to your Pi

Your Pi needs a fixed IP address on your local network. If the IP changes, your devices lose their DNS server and nothing works.

Log into your router (usually `192.168.1.1` or `192.168.0.1` — check the label on your router if you're not sure). Find the DHCP reservation or static IP section and assign a fixed address to your Pi's MAC address.

I'm using a TP-Link router. Once you find the right section, you assign an address like `10.0.0.x` or `192.168.1.x` — just keep the host part (the last number) consistent. Anywhere from 2 to 254 works.

Confirm it on your Pi with:

```bash
ip addr
# or
ip route
```

You should see your assigned IP on the `wlan0` or `eth0` interface.

---

## Step 2 — Install Docker

Check if Docker is already installed:

```bash
docker --version
docker compose version
```

If not, follow the official install guide for Debian:
[https://docs.docker.com/engine/install/debian/](https://docs.docker.com/engine/install/debian/)

Once installed you should see something like:

```
Docker version 29.5.3, build d1c06ef
Docker Compose version v5.1.4
```

---

## Step 3 — Check your ports are free

Pi-hole needs ports 53 (DNS), 8080 (HTTP dashboard), and 8443 (HTTPS dashboard). Make sure nothing else is using them:

```bash
sudo ss -lntup | grep -E ':53|:8080|:8443'
```

If nothing comes back, you're clear. If something is already using port 53 (common on systems running `systemd-resolved`), you'll need to disable that first or remap the port in the compose file.

---

## Step 4 — Set up the project

Clone this repo or create the folder manually:

```bash
mkdir -p ~/projects/pihole
cd ~/projects/pihole
```

Copy the example env file and set your password:

```bash
cp .env.example .env
```

Edit `.env` and replace `your_password_here` with a real password:

```bash
# .env
PIHOLE_PASSWORD=your_password_here
```

> ⚠️ **Never put your password directly in `docker-compose.yml`.** The `.env` file is in `.gitignore` so it will never be committed. The compose file reads the password via `${PIHOLE_PASSWORD}` — that's why the variable exists.

---

## Step 5 — Run it

```bash
docker compose up -d
```

Check it's running:

```bash
docker ps
```

You should see Pi-hole listed with status `healthy`:

```
CONTAINER ID   IMAGE                  COMMAND      CREATED       STATUS
99fc3e066de0   pihole/pihole:latest   "start.sh"   4 weeks ago   Up 4 days (healthy)
```

---

## Step 6 — Access the dashboard

**From inside your home network:**

```
http://<YOUR_PI_IP>:8080/admin/login
https://<YOUR_PI_IP>:8443/admin/login
```

Replace `<YOUR_PI_IP>` with the static IP you assigned in Step 1.

![Pi-hole HTTP login page](screenshots/login-http.jpg)
![Pi-hole HTTPS login page](screenshots/login-https.jpg)

> The HTTPS login will show a "Not Secure" warning because Pi-hole uses a self-signed certificate by default. That's expected — you can click through or set up a proper cert later.

---

## Step 7 — Add blocklists

Once you're logged into the dashboard, go to **Settings → Lists** and add a blocklist URL.

I use the [Hagezi DNS Blocklists](https://github.com/hagezi/dns-blocklists) repo — it's excellent, well-maintained, and clearly documented. The README explains every list and what it covers.

I'm using **Multi PRO** (Extended protection):

```
https://cdn.jsdelivr.net/gh/hagezi/dns-blocklists@latest/adblock/pro.txt
```

Paste the URL, add a comment so you remember what it is, click **Add Blocklist**.

After adding lists, go to **Tools → Update Gravity** to pull in the domains.

With this setup I have over **2 million domains** on my blocklist and I block around 95% of all DNS queries on my network. I very rarely get a false positive.

![Pi-hole dashboard showing stats](screenshots/dashboard.png)

> **One limitation worth knowing:** Pi-hole blocks ads at the DNS level — it can't block in-app ads inside mobile apps, because those ads are often served from the same domain as the app itself. It works great for browsers and most smart TV apps though.

---

## Step 8 — Allow false positives

Sometimes Pi-hole blocks something it shouldn't. If a site or feature stops working, go to **Domains → Allowlist**, add the domain, and it'll go through. Pi-hole always prioritizes the allowlist over the blocklist.

---

## Step 9 — Ad blocking everywhere, not just at home

So far this only works when you're on your home network. What about when you're on mobile data or at a coffee shop?

The answer is **Tailscale**.

Tailscale is a VPN that creates a private network across all your devices, no matter where they are in the world. Your phone in a coffee shop, your laptop at work, your Pi at home — they all appear on the same private network as if they were plugged into the same router.

**How to set it up:**

1. Create a free account at [tailscale.com](https://tailscale.com)
2. Install the Tailscale client on your Pi and on every device you want ad blocking on
3. Add all of them to your Tailscale network (called a "tailnet")

Once they're all connected, every device gets a Tailscale IP in the `100.x.x.x` range. Your Pi will have something like `100.x.x.x`.

4. Go to the **DNS section** in the Tailscale admin panel
5. Add your Pi's Tailscale IP as a **Global Nameserver**
6. Enable **Override local DNS**

Now every device on your tailnet routes its DNS queries through your Pi-hole — from anywhere in the world.

**Accessing the dashboard remotely:**

Each device in your tailnet also gets a unique DNS name (a MagicDNS hostname). You can reach your Pi-hole dashboard from anywhere using:

```
http://<TAILSCALE_IP>:8080/admin
https://<TAILSCALE_IP>:8443/admin
```

Or using the MagicDNS name Tailscale assigns to your Pi (something like `yourpi.tail-xxxx.ts.net`):

```
http://yourpi.tail-xxxx.ts.net:8080/admin
```

This works whether you're home or halfway across the world.

> Tailscale is available on iOS, Android, Windows, macOS, and Linux. It's free for personal use up to 100 devices.

![Tailscale machines dashboard](screenshots/tailscale-machines.png)

---

## A note on the compose file

A few things worth understanding about the configuration:

```yaml
FTLCONF_dns_listeningMode: "all"
```
This tells Pi-hole to listen for DNS queries from all network interfaces, not just localhost. In Docker this is necessary — without it, Pi-hole only hears queries from inside its own container and ignores everything from your actual devices.

```yaml
FTLCONF_dns_upstreams: "208.67.222.222;208.67.220.220"
```
These are the OpenDNS servers. When Pi-hole decides a domain is *not* on the blocklist, it forwards the query to these upstream servers to get the real answer. You can swap these for Cloudflare (`1.1.1.1`), Google (`8.8.8.8`), or Quad9 (`9.9.9.9`) — whatever you prefer.

```yaml
networks:
  - proxy-net
```
I run multiple Docker services on this Pi. They all share a network called `proxy-net` so they can talk to each other. If you're only running Pi-hole, you can simplify this to use the default Docker network — but it doesn't hurt to leave it.

---

## Repo structure

```
pihole-docker/
├── docker-compose.yml   # The whole setup lives here
├── .env.example         # Template — copy to .env and fill in your password
├── .gitignore           # Keeps .env and runtime volumes out of git
└── screenshots/         # Dashboard and login screenshots
```

> The `etc-pihole/` and `etc-dnsmasq.d/` directories are created automatically when the container starts. They're in `.gitignore` — they're runtime state generated by Pi-hole, not config you wrote.

---

GitHub: [github.dilipepparapalli.com](https://github.dilipepparapalli.com)
