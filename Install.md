# Install Node.js - the engine required to run Miscord

**Required for _NPM global_ and _local install_**

The latest `LTS` version of Node.js is recommended. 

If none or low version of Node.js is installed, you need install the latest version of Node.js according to the following instructions:

1. **For Windows**: please visit [https://nodejs.org/](https://nodejs.org/) to download the latest `LTS` version of Node.js and then, install it using the default options.
2. **For Mac**: the same as Windows.
3. **For Linux**: using package manager to install is recommended, because in this way, you don't need to configure the `path`.  If you fail, you can also use the binary version of Node.js directly.

    - **using package manager**: follow the instructions [here](https://nodejs.org/en/download/package-manager/)
	- **using binary version**: visit [official Node.js website](https://nodejs.org/en/download/) to download the latest *Linux Binaries* (or using command `wget` to download), unzip (`tar -xzvf node-xxx.tar.gz`), add the absolute path of bin directory to system `PATH` after extracting.
	- **with source package**: visit [official Node.js website](https://nodejs.org/en/download/) to download the latest version of *Source Code* (or using `wget` in shell), unzip (`tar -xzvf node-xxx.tar.gz`), switch to the root directory (`cd node-xxx`), execute `./configure`, `./make` and `./make install` in order.

You can execute `node -v` in shell to check if the expected version of Node.js is installed successfully:

	$ node -v
	v8.9.4

# Install Miscord

<a name="snap"></a>
## Snap install (Linux 32/64-bit only)
**Snap builds are outdated until I find what's wrong with them... use NPM or binaries instead**

- Follow the instructions [here](https://snapcraft.io/miscord)
- Proceed to [configuration](../#configuration)

<a name="npm"></a>
## NPM global package (recommended)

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