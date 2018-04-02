# Installation

<a name="npm"></a>
## NPM global package

- Install Git - download [here](https://git-scm.com/download/win), make sure to add Git to PATH
- Install Node.js - download [here](https://nodejs.org/en/download/) (**version 8.x.x at least**)
- Download Miscord using `npm install -g miscord` as administrator/root (or follow the guide [here](https://github.com/sindresorhus/guides/blob/master/npm-global-without-sudo.md) to install global packages without admin permissions)
- Proceed to [configuration](../#configuration)

<a name="local"></a>
## Local install

- Install Git - download [here](https://git-scm.com/download/win), make sure to add Git to PATH
- Install Node.js - download [here](https://nodejs.org/en/download/) (**version 8.x.x at least**)
- Clone Miscord using `git clone https://github.com/Bjornskjald/miscord.git` in command line
- Enter the directory with `cd miscord`
- Install dependencies with `npm install`
- Proceed to [configuration](../#configuration)

<a name="docker"></a>
## Docker install
```
docker run -d -e MESSENGER_LOGIN=facebook@username.or.email -e MESSENGER_PASSWORD=yourfacebookpass -e DISCORD_TOKEN=token Bjornskjald/miscord
```