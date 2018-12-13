## :checkered_flag: Windows

Download the .exe from [here](https://github.com/miscord/miscord/releases/latest)

## :penguin: Linux

Install Miscord using [NPM global package](NPM)

## :apple: macOS

Install Miscord using [Homebrew](https://brew.sh/):
```bash
/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
brew tap miscord/homebrew
brew cask install miscord
```

## :whale: Docker

*Create a folder with your config.json + connections.yml*
```
docker run -d -v your_folder:/config miscord/miscord
```