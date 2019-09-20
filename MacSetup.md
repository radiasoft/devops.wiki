# Setting Up Mac

## Follow initial setup

Go through the normal setup process to create your account. Then encrypt laptop:

- [ ] [[MacFileVault]]

Then install 
- [ ] setup home and vagrant

The initialize dot files:

```sh
curl https://radia.run | bash -s home
```
# End-User Install

We have a common set of dot files to make certain things easier. They get [updated automatically](https://github.com/biviosoftware/home-env#auto-updating). You can [customize them](https://github.com/biviosoftware/home-env#customizing). For example, if you want color, you put this in `~/.pre_bivio_bashrc`:

```sh
export bivio_color=1
```

You probably want to install all of these tools, but it is not required:

- [ ] Chrome
- [ ] VirtualBox
- [ ] Vagrant
- [ ] iTerm (optional)
