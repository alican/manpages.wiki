# Zsh

`brew install zsh`

## Oh My Zsh

`sh -c "$(curl -fsSL https://raw.githubusercontent.com/robbyrussell/oh-my-zsh/master/tools/install.sh)"`

The installation script should set zsh to your default shell, but if it doesn't you can do it manually:

`chsh -s $(which zsh)`

## Troubleshooting

This commands solves the `Insecure completion-dependent directories detected:` message on terminal startup.

`chmod 755 /usr/local/share/zsh`

`chmod 755 /usr/local/share/zsh/site-functions`


