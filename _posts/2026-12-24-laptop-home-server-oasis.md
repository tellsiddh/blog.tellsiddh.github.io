---
layout: post
title: "I Turned a Laptop into a Home Server and Named It Oasis"
date: 2026-12-24
categories: [homelab]
tags: [docker, tailscale, wireguard, jellyfin, self-hosting]
toc: true
image: /assets/images/oasis/dashboard.jpg
---

There is a laptop in my house that nobody types on. It runs Ubuntu Server, it is called `oasis`, and it streams my movies, finds its own subtitles, watches its own temperature, and tells me when its VPN is lying. This is the tour, including the part where I locked myself out.

<!--more-->

Last year I wrote about [running Jellyfin on a Raspberry Pi](/homelab/jellyfin-tailscale-rpi-setup/). That was one app on one small board. Oasis is what happens when you keep going: ten containers, two VPNs, and one dashboard to rule them.

<figure class="diagram">
  <img src="/assets/images/oasis/dashboard.jpg" width="1800" height="1120" alt="The Oasis dashboard: smoky glass cards for Jellyfin, Radarr, Sonarr, Bazarr, qBittorrent, Mullvad, Glances and Tailscale over a dusk mountain landscape.">
  <figcaption>The Oasis dashboard, redrawn from my real config and wallpaper. The numbers are samples.</figcaption>
</figure>

## Why a laptop?

A laptop makes a surprisingly good server:

- **It has a built-in UPS.** Most people call it a battery.
- **It has a video chip.** The Intel graphics inside can convert video without making the CPU sweat.
- **It has a keyboard and a screen**, for the day the network breaks and you need to walk over and apologize to it.

The catch is storage. Everything shares one 256 GB drive: the operating system, the apps, and every movie. Remember that number, because it shapes a decision later.

## The tour

I think of the server as a house. Each app is a container, which is a sealed room with its own stuff. If one room catches fire, I rebuild that room and leave the house alone.

<figure class="diagram">
  <img src="/assets/images/oasis/house-map.svg" width="640" height="650" alt="Oasis drawn as a house. My devices arrive through Tailscale at Homepage. Inside are Jellyfin, Glances, the Radarr, Sonarr and Bazarr group, and a separate Mullvad room whose traffic leaves through the VPN.">
  <figcaption>Every app is its own Docker container, and one Compose file describes the whole house.</figcaption>
</figure>

I get in through [Tailscale](https://tailscale.com), which puts my phone, my laptop and the server on one private network, wherever they are. Nothing is port-forwarded from my router, so there is no public door to knock on.

Here is what happens when I add something to the library:

<figure class="diagram">
  <img src="/assets/images/oasis/pipeline.svg" width="640" height="186" alt="Five steps: ask with Radarr or Sonarr, fetch with qBittorrent inside the VPN, shelve with a hardlink, caption with Bazarr, watch in Jellyfin.">
  <figcaption>I do the first step and the last one. The house does the middle.</figcaption>
</figure>

These tools don't know or care what you feed them, so stick to media you have the rights to.

That's the happy version. Now for the parts that fought back.

## The day I locked myself out

I wanted downloads to go through [Mullvad](https://mullvad.net), a VPN. The obvious move was to turn it on for the server:

```bash
mullvad connect
```

It connected, and my SSH session dropped.

I was using one VPN (Tailscale) to reach the machine, and I had just told a second VPN to take charge of all its traffic. I was sitting on the branch, holding the saw.

The fix was to stop thinking about the server and start thinking about the room. Only the download app needs the VPN, so only the download app gets it:

<figure class="diagram">
  <img src="/assets/images/oasis/two-vpns.svg" width="640" height="440" alt="Left: the VPN wraps the whole server and SSH drops. Right: the VPN wraps only the downloads container and SSH keeps working.">
  <figcaption>Same VPN, much smaller blast radius.</figcaption>
</figure>

In Docker, that takes one line. The download container has no network of its own and borrows the VPN container's:

```yaml
services:
  mullvad:
    image: lscr.io/linuxserver/wireguard:latest
    cap_add: [NET_ADMIN, SYS_MODULE]
    volumes:
      - ./mullvad:/config/wg_confs:ro
    ports:
      - "8080:8080"   # qBittorrent's web page

  qbittorrent:
    image: lscr.io/linuxserver/qbittorrent:latest
    network_mode: "service:mullvad"
    depends_on: [mullvad]
```

One side effect to know about: qBittorrent no longer has an address. The other apps have to look for it at `mullvad:8080`, because it is living in Mullvad's room.

## Then I broke the VPN on purpose

A VPN that works is nice. What I wanted to know was what happens when it stops working.

So I started a transfer, reached into the container, and tore the tunnel down.

<figure class="diagram">
  <img src="/assets/images/oasis/kill-switch.svg" width="640" height="376" alt="With the tunnel up, qBittorrent and curl both leave through wg0. With the tunnel removed, qBittorrent stalls at zero bytes per second, but curl leaves through eth0 on the home connection.">
  <figcaption><code>wg0</code> is the VPN tunnel. <code>eth0</code> is the container's ordinary network connection.</figcaption>
</figure>

qBittorrent stopped dead at 0 B/s, exactly as I hoped. Then I ran a plain `curl` from the same container, and it went straight out over my home internet.

So the room was not sealed. qBittorrent was safe only because I had set its network interface to `wg0`, which tells it to use that door or no door at all. Every other program in there was free to use the other one.

That is a kill switch for one app, not for the whole room. If I had only tested the happy path, I would have believed I had the stronger one. A proper firewall rule for the entire room is next on my list.

## A green light that means something

Most dashboards tell you a container is running. A VPN container can be running perfectly while the tunnel inside it is dead. That's a smoke alarm that only reports whether it is attached to the ceiling.

So I wrote a tiny Python service that sits in the same room as the downloads and asks the outside world one question: *do I look like I'm on the VPN?* The core of it is this:

```python
with urllib.request.urlopen("https://am.i.mullvad.net/json", timeout=5) as r:
    data = json.load(r)

output = {
    "protected": data.get("mullvad_exit_ip", False),
    "city": data.get("city", "unknown"),
}
```

If the request fails, it answers with an error and `"protected": false`. The dashboard shows whatever it says. It uses only the standard library, so there is nothing to install, and it tests the thing I care about instead of something nearby.

The disk widget taught me the same lesson. Glances runs in a container too, so at first it was measuring its own little filesystem instead of the real drive. Giving it a read-only view of the media folder fixed that.

## One movie, two places, zero extra space

Back to that 256 GB drive. The download app wants a file to stay in `downloads`. Jellyfin wants it neatly filed under `tv/Show/Season 1`. Copying it means paying for it twice.

A **hardlink** solves this. It is a second name for the same file, like one person with two contacts in your phone.

<figure class="diagram">
  <img src="/assets/images/oasis/hardlink.svg" width="640" height="386" alt="The downloads folder and the TV folder both point to one file on disk. For an example 4 GB file, a copy uses 8 GB and a hardlink uses 4 GB.">
  <figcaption>Delete one name and the other still works. The data goes away only when the last name does.</figcaption>
</figure>

You can prove it with `stat`, which prints the file's ID number and how many names it has:

```console
$ stat -c '%i %h %n' downloads/episode.mkv "tv/Show/Season 1/episode.mkv"
112 2 downloads/episode.mkv
112 2 tv/Show/Season 1/episode.mkv
```

Same ID, two names, one file.

The trick is that every app has to see the same folder at the same path. I originally gave the download app `/downloads` and everyone else `/media`. To Docker those are two separate places, and hardlinks can't cross between them. Now they all get one line:

```yaml
volumes:
  - ~/media:/media
```

Jellyfin gets the same folder with `:ro` on the end, for read-only. Its job is to play movies, so it has no business deleting them.

## Letting the video chip do the work

Sometimes a device can't play a file as it is, or the connection is too slow, and Jellyfin has to convert the video on the fly. On a laptop CPU that is a great way to heat a room.

Intel chips have dedicated video hardware called Quick Sync. Handing it to the container takes two lines:

```yaml
devices:
  - /dev/dri:/dev/dri
```

Ticking the box in Jellyfin's settings is not proof, though. I forced a conversion by lowering the playback quality, then went looking in the logs:

```text
-codec:v:0 h264_qsv
```

`qsv` is Quick Sync. The chip is doing the work.

## Small lessons worth stealing

**`127.0.0.1` means "me", and "me" depends on who's asking.** Inside a container it is that container, not the server. Containers should call each other by name, like `http://radarr:7878`.

**Restart is not recreate.** I changed a folder mapping, ran `docker compose restart`, and nothing changed. Restart wakes up the same container with the same old settings. `docker compose up -d` builds a new one from the updated file.

**Shortcuts have neighbors.** I first ran Jellyfin directly on the server's network because it was easy. Then Bazarr couldn't reach it and timed out. Moving Jellyfin onto the shared Docker network fixed it.

**Write it down while it hurts.** Oasis has a manual with 86 sections: what each piece does, how to check it, and how to recover it. Its main reader is me, six months from now, with no memory of any of this.

## What this project actually exercised

It looks like a movie box. Under the hood, it is a small version of the same problems I like working on anywhere:

| Skill | Where it shows up |
| --- | --- |
| Networking | Two VPNs on one machine, shared network namespaces, container DNS |
| Containers | Ten services in one Compose file, back on their own after a reboot |
| Security | Private access only, read-only mounts, keys kept out of the dashboard config |
| Failure testing | Pulling the tunnel mid-transfer and writing down what really happened |
| Observability | A health check that tests the outcome, plus heat, disk and battery |
| Linux | Hardlinks, file permissions, GPU passthrough |
| Design | A custom glass theme, because I look at it every day |

## What's next

- A real firewall kill switch for the whole VPN room
- Backups that run on a schedule, with settings and media handled separately
- A bigger drive, because 256 GB is a lifestyle choice

If you have an unused laptop in a drawer, you already own most of a home server. Start with one container. Break it on purpose. Write down what happened.

**– Siddharth**
