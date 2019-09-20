# Setting Up Mac

## Admin Install

Go through the normal setup process to create your account. Turn off all privacy related features ("customize settings") such as locations services, siri, and reporting errors to Apple. 

Encrypt laptop in [[MacFileVault]]. Ensure password required immediately (security & privacy). Login window is just boxes not a list of names (login options).

Install dot files with Terminal:

```sh
# forces xcode install
git 
curl https://radia.run | bash -s home
```

# End-User Install

We have a common set of dot files to make certain things easier. They get [updated automatically](https://github.com/biviosoftware/home-env#auto-updating). You can [customize them](https://github.com/biviosoftware/home-env#customizing). For example, if you want color, you put this in `~/.pre_bivio_bashrc`:

```sh
export bivio_color=1
```

You probably want to install all of these tools, but it is not required:

- Chrome
- VirtualBox
- Vagrant
- iTerm (optional)
