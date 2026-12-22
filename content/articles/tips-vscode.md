---
title: "Tips: VSCode/VSCodium"
date: 2026-11-11
modified: 2026-12-22T17:22:08
categories: productivity
tags: vscode, vim, editor, tips
type: docs
draft: true
---

From time to time albeit infrequently, I look into whether there are significant changes that I might want to make to my personal setup/tools/workflow for coding/productivity.
For several years now, [VSCode][1][^vscodium] seems to have been the overwhelmingly dominant editor/IDE in the modern tech industry, so it seems like I should see what all the fuss is about.
Even if I eventually decide that I don't want to switch from my vim/neovim world to VSCode, I will consider the time well spent because I will get some familiarity with the experiences of other developers/colleagues, which can only benefit our communication and mutual understanding.

[1]: https://code.visualstudio.com/
[2]: https://vscodium.com/
[^vscodium]: I am using [VSCodium][2] instead of the MSFT build of this software. It's built from the same source without the MSFT branding/telemetry/licensing. As far as I can tell, its functionality, extensibility, etc. are the same and it's just an alternate distribution of the same thing. For the remainder of this writing, I will refer to "VSCode", unless I discuss that there is a good reason to make the distinction explicit.

## Extensions

* The [OpenVSX Registry](https://open-vsx.org/) is a vendor-neutral service providing extensions for VSCode/VSCodium.
* If you download individual extension files (`.vsix`), you can install them with `code --install-extension <path-to-your-file>.vsix`

### Language Support

* Markdown: [vscode-pandoc][6] for [pandoc][7] support.
* Golang: [vscode-go][8] from the golang team.
* K8s: [vscode-kubernetes-tools][9]
* [OpenTofu/Terraform][10]
* shell, etc: [vs-shell-format][11]
* YAML: [vscode-yaml][12]

<!-- TODO: Consider Extension Packs from https://open-vsx.org/namespace/EdwinKofler -->

### Containers

* [vscode-containers][5] provides containerization support.
* [colima-vscode][3]: I use [colima][4] as an alternative to manage container runtimes.

[3]: https://github.com/song-chaoyang/colima-vscode/
[4]: https://colima.run/
[5]: https://github.com/microsoft/vscode-containers
[6]: https://github.com/chrischinchilla/vscode-pandoc
[7]: https://pandoc.org/
[8]: https://github.com/golang/vscode-go
[9]: https://github.com/vscode-kubernetes-tools/vscode-kubernetes-tools
[10]: https://github.com/opentofu/vscode-opentofu
[11]: https://github.com/foxundermoon/vs-shell-format
[12]: https://github.com/redhat-developer/vscode-yaml

#### Colima


#### Remote container engine (DOCKER_HOST=)

* The [Visual Studio Code Remote Development Extension Pack][13] which includes [remote-SSH][14] is required to allow VSCode to use a container/Docker engine on a remote host, via SSH.

[13]: https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.vscode-remote-extensionpack
[14]: https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-ssh

* Add configuration[^config]:

	```json
	"containers.environment": { "DOCKER_HOST": "<somewhere>" }
	```


### Other

* The user-specific configuration[^config] file can be accessed from the Command Palette (command-shift-P on mac) "Preferences: Open User Settings (JSON)".
* On macos in the File Open dialog, use `cmd+shift+.` to get it show hidden/dotfiles.

[^config]: on macos, user-specific configuration is taken from `~/Library/Application Support/VSCodium/Users/settings.json`

#### Making it vim-like

* https://github.com/simonsj/VSCodeVim

	```
	defaults write com.microsoft.VSCode ApplePressAndHoldEnabled -bool false              # For VS Code
	defaults write com.microsoft.VSCodeInsiders ApplePressAndHoldEnabled -bool false      # For VS Code Insider
	defaults write com.vscodium ApplePressAndHoldEnabled -bool false                      # For VS Codium
	defaults write com.microsoft.VSCodeExploration ApplePressAndHoldEnabled -bool false   # For VS Codium Exploration users
	defaults write com.exafunction.windsurf ApplePressAndHoldEnabled -bool false          # For Windsurf
	defaults delete -g ApplePressAndHoldEnabled                                           # If necessary, reset global default
	```
* https://github.com/vscode-neovim/vscode-neovim
* https://github.com/mihaicaragheorghe/vscodevim-enhanced
