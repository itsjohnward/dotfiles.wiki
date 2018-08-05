1. Enable linux subsystem (https://www.pcworld.com/article/3106463/windows/how-to-get-bash-on-windows-10-with-the-anniversary-update.html)
2. Install chocolatey (https://chocolatey.org/install)
3. Install vscode (`choco install vscode`)
4. Install terminus (https://github.com/Eugeny/terminus/releases/tag/v1.0.0-alpha.47) NOTE: Make a chocolatey package for this
5. Configure terminus
    * Shell: wsl bash on windows
    * Colorscheme 'chalkboard'
    * Skinny cursor
6. Disable terminal beeps (https://stackoverflow.com/questions/36724209/disable-beep-of-linux-bash-on-windows-10) by doing `echo "set bell-style visible" >> ~/.inputrc` and restarting terminal
7. Get rid of folder highlighting (add `export LS_COLORS="ow=01;36;40"` to ~/.bashrc and run `source ~/.bashrc`)
8. `sudo apt update && sudo apt upgrade && sudo apt autoremove`
9. Install nvm (https://github.com/creationix/nvm#usage)
10. Open a new terminal or `source ~/.bashrc`
11. `nvm install node`
12. `nvm alias default node`

todo:
 - Version control vscode config + plugins
 - Merge bash_profiles with OS conditionals, OR generate from template
 - Figure out list of packages to apt install all at once
 - Figure out list of packages to choco install all at once (chrome, blender, unity, vscode, audacity(+ffmpeg), vlc, inkscape, battle.net, minecraft, steam, obs)
 - Virtualenv python config
 - pip packages
 - Docker config (including non-root)
 - Any npm global packages?
 - Configure gcloud chain
 - Make chocolatey wrapper for terminus
 - Version control terminus config
 - Ansible-ify this process + script to install python and initialize the ansible process