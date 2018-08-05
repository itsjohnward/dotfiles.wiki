* Download Windows updates
* Enable linux subsystem (https://www.pcworld.com/article/3106463/windows/how-to-get-bash-on-windows-10-with-the-anniversary-update.html)
* Install chocolatey (https://chocolatey.org/install). In an admin cmd.exe shell,

```sh
@"%SystemRoot%\System32\WindowsPowerShell\v1.0\powershell.exe" -NoProfile -InputFormat None -ExecutionPolicy Bypass -Command "iex ((New-Object System.Net.WebClient).DownloadString('https://chocolatey.org/install.ps1'))" && SET "PATH=%PATH%;%ALLUSERSPROFILE%\chocolatey\bin"
```

* Install choco programs

```sh
choco install -y googlechrome \
; choco install -y hyper \
; choco install -y git \
; choco install -y vscode \
; choco install -y docker \
; choco install -y docker-for-windows \
; choco install -y jre8 \
; choco install -y vlc \
; choco install -y audacity \
; choco install -y steam \
; choco install -y spotify
```

* Configure hyper (todo: version control `.hyper`)

```js
{
  cursorShape: 'BEAM',
  cursorBlink: true,
  shell: 'C:\\Windows\\System32\\bash.exe',
  shellArgs: ['--login', '-c', 'cd ~ && bash'],
  bell: false,
  quickEdit: false
}
```

* Disable terminal beeps (https://stackoverflow.com/questions/36724209/disable-beep-of-linux-bash-on-windows-10) 

```sh
echo "set bell-style visible" >> ~/.inputrc \
; echo "set visualbell" >> ~/.vimrc \
; echo "set t_vb=" >> ~/.vimrc
```

* Restart terminal
* Get rid of folder highlighting

```sh
echo "export LS_COLORS=\"ow=01;36;40\"" >> ~/.bashrc ; source ~/.bashrc
```

* `sudo apt update && sudo apt upgrade && sudo apt autoremove`
* Configure git:

```sh
git config --global user.name "John Ward" \
; git config --global user.email "john@itsjohnward.com" \
; mkdir ~/.ssh && cd ~/.ssh \
; ssh-keygen -t rsa -b 4096 -C "john@itsjohnward.com"

eval "$(ssh-agent -s)" \
; ssh-add ~/.ssh/github
```
* copy github.pub to https://github.com/settings/keys
* Install nvm (https://github.com/creationix/nvm#usage)
* Open a new terminal or `source ~/.bashrc`
* `nvm install node`
* `nvm alias default node`

todo:

 - Install catalyst drivers (https://support.amd.com/en-us/download)
 - Configure vscode
 - Install apt packages
 - Open Chrome and sign in
 - Virtualenv pyenv config
 - Docker config (including non-root)
 - Configure gcloud chain