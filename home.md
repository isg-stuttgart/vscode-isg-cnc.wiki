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

- For genrating the plugin package local you need to install following software:
  - nodejs - To install nodejs you need a setup file from nodejs website
  - vsce - To install vsce you need a internet connection and the command `npm install -g vsce` in terminal

- Command to generate package:
  `vsce package --baseContentUrl https://none --baseImagesUrl https://none`
