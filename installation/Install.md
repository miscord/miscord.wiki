<a name="snap"></a>
## Snap install (Linux 64-bit only)

- Can be installed using package manager
- Works out of the box on newer versions of Ubuntu
- Does **not** need Node.js

- Follow the instructions [here](https://snapcraft.io/miscord)
- Proceed to [configuration](../#configuration)

<a name="npm"></a>
## NPM global package (recommended)

- Easily installable if you already have Node.js
- Works on almost every platform, including Android and Raspberry Pi

- Install Node.js using instructions [here](node.js)
- Install Miscord using `npm install -g miscord`  
(On Mac or Linux, prefix `sudo` is needed if you are not root user, i.e. `sudo npm install -g miscord`)  
You can follow the guide [here](https://github.com/sindresorhus/guides/blob/master/npm-global-without-sudo.md) to install global packages without admin permissions
- Proceed to [configuration](../#configuration)

<a name="docker"></a>
## Docker install

- For more advanced users

*Create a folder with your config.json*
```
docker run -d --name miscord -v your_folder:/config bjornskjald/miscord
```