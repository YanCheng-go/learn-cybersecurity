# Lab setup

Set this up once, before the core course or the crash plan. Only attack systems you own or labs made for it, and keep vulnerable apps off any network other people can reach.

## What to install

| Tool | Used for |
|---|---|
| [Docker](https://docs.docker.com/get-started/get-docker/) | Vulnerable web apps, fuzzing |
| [Wireshark](https://www.wireshark.org/download.html) | Network traffic, TLS |
| [Semgrep](https://docs.semgrep.dev/getting-started/quickstart) | Static analysis |
| [SEED lab VM](https://seedsecuritylabs.org/labsetup.html) | Network labs. Do this before core week 8 or crash plan session 14. |

You also need free accounts on [pwn.college](https://pwn.college) and [PortSwigger](https://portswigger.net/web-security).

## Start the practice apps

- **Juice Shop:** run the command below, then open <http://localhost:3000>.

  ```sh
  docker run --rm -p 127.0.0.1:3000:3000 bkimminich/juice-shop
  ```

- **DVWA:** clone [the repo](https://github.com/digininja/DVWA), run `docker compose up -d` inside it, then open <http://localhost:4280>.
- **AFL++:** this opens a shell with the fuzzer installed and your current folder at `/src`.

  ```sh
  docker run --rm -it -v "$PWD":/src aflplusplus/aflplusplus
  ```

## On an Apple Silicon Mac

Most memory-bug labs are written for x86 processors. An Apple Silicon Mac has an ARM processor, so some labs need another route:

| Lab | Works? | Do this |
|---|---|---|
| Juice Shop, DVWA, AFL++ | Yes | Their Docker images have ARM versions |
| OverTheWire, pwn.college | Yes | They run on remote machines, through SSH or your browser |
| RPISEC/MBE | Slides only | Its VM is 32-bit x86. Read the slides, and practise on [pwn.college Program Security](https://pwn.college/program-security/program-security/). |
| how2heap | Partly | Use the "Debug Technique In Browser" links in [its README](https://github.com/shellphish/how2heap) |
| SEED network labs | Yes | Follow the [Apple Silicon guide](https://github.com/seed-labs/seed-labs/blob/master/lab-setup/apple-arm/seedvm-fusion.md) and pick the `Labsetup-arm.zip` download where a lab has one. If the BGP lab fails to build, run `export DOCKER_BUILDKIT=0` first. |
