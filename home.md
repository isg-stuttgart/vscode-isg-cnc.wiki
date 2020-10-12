# vscode-isg-cnc

[[_TOC_]]

## Getting started

### Installation

- Install Visual Studio Code first.
- Install Extension vscode-isg-cnc-VERSIONNUMBER.vsix (for example: vscode-isg-cnc-0.1.4.vsix)

Important: Doubleclick on vsix file didn't work! Install via **Visual Studio Code - Extensions - ... - Install from VSIX...**

### Configuration

<img src=http://gitlab.isg.lan/kernel/vscode-isg-cnc/-/raw/master/images/vscode-isg-cnc-settings.png width=800>

- Check the correct path to your documentaion.

<img src=http://gitlab.isg.lan/kernel/vscode-isg-cnc/-/raw/master/images/vscode-isg-cnc-settings-documentation.png width=800>

- Check the correct path to your browser.

<img src=http://gitlab.isg.lan/kernel/vscode-isg-cnc/-/raw/master/images/vscode-isg-cnc-settings-browser.png width=800>

- Choose your favorite color theme

<img src=http://gitlab.isg.lan/kernel/vscode-isg-cnc/-/raw/master/images/vscode-isg-cnc-change-color-theme.png width=800>

### Development

- For develop or genrating the plugin package local you need to install following software:
  - Install Visual Studio Code.
  - nodejs - To install nodejs you need the current setup file (v14.13.1) from nodejs.org website.
  - vsce - To install vsce offline you need a tar archiv of the vsce npm package (for example copy vsce-1.81.1.tgz at the moment from X:\User\AHafner\Visual Studio Code Stuff\npm packages), change to the directory of the archive and command `npm install -g vsce-1.81.1.tgz` in the terminal for installing vsce tool globally.
  - Clone vscode-isg-cnc project.
  - copy the node_modules (at the moment from X:\User\AHafner\Visual Studio Code Stuff\npm packages and extract) to the project directory. Important: node_modules contains all used npm packages so we dont need to download. Extract direct to Project directory (not node_modules/node_modules/... only one depth node_modules).

- Command to generate the package locally:
  `vsce package --baseContentUrl https://none --baseImagesUrl https://none`
