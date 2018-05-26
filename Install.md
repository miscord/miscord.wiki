<a name="snap"></a>
## Snap install (Linux 32/64-bit only)

- Follow the instructions [here](https://snapcraft.io/miscord)
- Proceed to [configuration](../#configuration)

<a name="npm"></a>
## NPM global package (recommended)

- Install Node.js using instructions [here](install-node.js)
- Install Miscord using `npm install -g miscord`  
(On Mac or Linux, prefix `sudo` is needed if you are not root user, i.e. `sudo npm install -g miscord`)  
You can follow the guide [here](https://github.com/sindresorhus/guides/blob/master/npm-global-without-sudo.md) to install global packages without admin permissions
- Proceed to [configuration](../#configuration)

<a name="local"></a>
## Local install

- Clone Miscord using `git clone https://github.com/Bjornskjald/miscord.git` in command line
- Enter the directory with `cd miscord`
- Install dependencies with `npm install`
- Proceed to [configuration](../#configuration)

<a name="docker"></a>
## Docker install
```
docker run -d -e MESSENGER_LOGIN=facebook@username.or.email -e MESSENGER_PASSWORD=yourfacebookpass -e DISCORD_TOKEN=token bjornskjald/miscord
```