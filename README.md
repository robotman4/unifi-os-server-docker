# UniFi OS Server in Docker

UniFi OS Server **6.0.19** + UniFi Network **11.0.99** as a Docker image, behind Traefik.

Image: [`robotman4/unifi-os-server`](https://hub.docker.com/r/robotman4/unifi-os-server)

## Setup

Needs: x86_64 Linux, Docker, and Traefik on an external network `proxy_internal` (entrypoint `https`,
`insecureSkipVerify=true`, since UOS serves a self-signed cert).

1. Get `compose.yml` and `.env.example` from this repo:

   ```sh
   mkdir uos && cd uos
   curl -LO https://raw.githubusercontent.com/robotman4/unifi-os-server-docker/master/compose.yml
   curl -L -o .env https://raw.githubusercontent.com/robotman4/unifi-os-server-docker/master/.env.example
   ```

2. Edit `.env`:
   - `DOMAIN`: the hostname Traefik serves the UI on
   - `UOS_SYSTEM_IP`: the IP devices use to reach the controller

3. Edit `compose.yml`:
   - `hostname:` set it to the name devices should inform to (e.g. your `DOMAIN`)
   - `ports:` uncomment `8080` (inform) and `3478/udp` (STUN) when you want to adopt devices
   - `TZ` and the Traefik labels to fit your setup

4. Start it. The first boot takes a few minutes.

   ```sh
   docker compose up -d
   ```

Open `https://$DOMAIN` and run the setup wizard.

Data lives in named volumes, so `docker compose down` / `up -d` keeps your config.

## Moving from an old controller

Restore a backup with the same Network version as the old controller, then switch. If the old controller
runs 10.6.109, use the `6.0.19-10.6.109` image tag (other versions: build it, see below). Point the inform DNS name at this host, stop the old
controller, and the devices reconnect.

## Build it yourself

No Ubiquiti files are in this repo. Download them yourself:

```sh
# UOS installer (linux-x64 6.0.19) from https://ui.com/download/releases/unifi-os-server
cp ~/Downloads/*-linux-x64-6.0.19-*-x64 installer.bin
./fetch-debs.py 11.0.99    # Network debs from Ubiquiti's update API, checksum-verified
docker compose up -d --build
```

Other Network version: `./fetch-debs.py <version>` and
`docker compose build --build-arg NETWORK_VERSION=<version>` (the build refuses a deb that doesn't match).
Betas: `./fetch-debs.py --beta`, see `./fetch-debs.py --help`.

## Updates

Update by pulling or building a new image, not from the UI: UniFi OS updates don't work in Docker.
Turn off automatic application updates in the UI's update settings.

## How it works

- The installer is an ELF with a zip appended. The Dockerfile unzips `image.tar` and flattens it into a rootfs.
- Network is upgraded from the bundled 10.6.106 with debs from Ubiquiti's update API (there's no
  standalone 11.x deb).
- Two fixes for the missing host-side "UOS Server Manager":
  - the setup wizard's legacy-Network check is patched to answer "no" (otherwise: blank page)
  - apps installed from the UI are restored from `/persistent/dpkg` when the container is recreated

## Credits

Built on [unihosted/unifi-os-server-docker](https://github.com/unihosted/unifi-os-server-docker) by UniHosted.
`uos-entrypoint.sh`, the layer-extraction logic in the `Dockerfile` and the compose layout come from there. Thank you!

UniFi and UniFi OS are trademarks of Ubiquiti Inc. This project is not affiliated with or endorsed by
Ubiquiti. Official software: [ui.com/download](https://ui.com/download).
