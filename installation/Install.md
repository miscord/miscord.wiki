## Installation

### Standard

<details><summary>:checkered_flag: Windows</summary><p>

Download the .exe [here](https://download.miscord.net/win.zip)
(32-bit version [here](https://download.miscord.net/win32.zip))

</p></details>

<details><summary>:penguin: Linux</summary><p>

Download the executable [here](https://download.miscord.net/linux.zip)
(32-bit version [here](https://download.miscord.net/linux32.zip))

</p></details>

<details><summary>:apple: macOS</summary><p>

Install Miscord using [Homebrew](https://brew.sh/):
```bash
/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
brew tap miscord/miscord
brew cask install miscord
```
or download the app directly [here](https://download.miscord.net/macapp.zip)

</p></details>

### Advanced

<details><summary>:whale: Docker</summary><p>

Run command:
```
docker run -d -v /home/bjorn/Documents/miscord:/config miscord/miscord
```
Example docker-compose.yml:  
(*when replacing the path, keep* ":/config" *at the end of it*)
```
version: '3'
services:
  miscord:
    image: miscord/miscord:latest
    volumes:
      - /home/bjorn/Documents/miscord:/config
```

</p></details>

<details><summary>NPM (all platforms)</summary><p>

- Install Node.js using instructions [here](node.js)
- Install Miscord using `npm install -g miscord`

(On Mac or Linux, prefix `sudo` is needed if you are not root user, i.e. `sudo npm install -g miscord`)  
You can follow the guide [here](https://github.com/sindresorhus/guides/blob/master/npm-global-without-sudo.md) to install global packages without admin permissions

</p></details>

## :wrench: After installation:

- Create a Discord bot (see [here](Creating-a-Discord-bot))
- Create a dedicated Facebook account
    * make it look believable
    * try to come up or generate a fake name (you can set the nickname for it in the chat)
    * you can use a profile picture from https://thispersondoesnotexist.com/
    * log into it on a phone (Messenger app)
- Generate config [here](https://miscord.net/config-generator.html) - config options explained [here](Configuration)
- Build your connections (see [here](Connections.yml), you have to do it by hand for now)
