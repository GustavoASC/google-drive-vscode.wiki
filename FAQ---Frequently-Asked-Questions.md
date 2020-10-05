Welcome to the Google Drive™ for VSCode wiki!

This page presents some frequently asked questions which might be helpful for you. Before opening issues, please check whether your question has already been answered here.

### The name org.freedesktop.secrets was not provided by any .service files
When you configure the credentials on the extension, the credentials are stored on the OS key vault.
Windows, Mac and Ubuntu have different built-in key vaults, but some Linux distros do not come with any built-in key vaults.

On Arch Linux you may try to run _sudo pacman -S gnome-keyring libsecret_ to install the key vault.

For some other Linux distros you may try to run: _sudo apt-get install -y gnome-keyring_.