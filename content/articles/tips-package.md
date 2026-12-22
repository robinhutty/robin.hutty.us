---
title: "Tips: Package Management"
date: 2026-11-23
modified: 2026-11-29T14:27:51
type: docs
categories: systems
tags: tips, systems, packaging
draft: true
---

It seems that package management has been slowly becoming (over decades!) more conventional, both conceptually and practically - the package management systems are mostly more similar to each other and the commands/usage are also more similar.
But there are still many differences.

1. Which package owns a particular [installed] binary/file?

	- Debian/Ubuntu: `dpkg -S <path_to_binary>`
	- If `apt-file` is installed: `apt-file search <path_to_file>` which also covers packages/files that are available but not installed.
	- Homebrew: `ls -l $(command -v <binary>)` or something like `find ${HOMEBREW_CELLAR} -type f -name $(basename <path_to_file>`

2. What is depended on by `<package>`?

	- Homebrew: `brew deps [--installed] [--tree]`

3. What depends on `<package>`?

	- Homebrew: `brew uses [--installed] [--recursive]`
	- Homebrew: `brew uses [formula|cask]`

4. Requested or Dependency?

	- Homebrew: `brew leaves [--installed-on-request] [--installed-as-dependency]`
