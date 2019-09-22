# Welcome to the set-your-terminal for macOS!

1. Please install the following App and framework on your Mac ;)
 
   * [iTerms2](https://www.iterm2.com/downloads.html)
   * [oh-my-zsh](https://github.com/robbyrussell/oh-my-zsh)

2. Follow the installation of each of them

3. Start using oh-my-zsh

   * Config the plugins

    ```bash
    $ vim ~/.zshrc
    ```
    
    Ctrl+F plugins and add some plugins you're interested in
    ```bash
    plugins=(git zsh-syntax-hightlighting osx brew)
    ```

   * Change the theme (optional)
   In ~/.zshrc file
   ```bash
   ZSH_THEME="agnoster"
   ```
   Follow the [compatibility step](https://github.com/agnoster/agnoster-zsh-theme#compatibility)
   1. Install powerline fontshttps://github.com/powerline/fonts
   2. If certain icons cannot show correctly, it might be due to fonts supported by Powerline is not selected
   iTerm2->Preferences->Profiles->Change Font-> XXX for Powerline

4. Only show username and hide computer name

```bash
   prompt_context() {
   if [[ "$USER" != "$DEFAULT_USER" || -n "$SSH_CLIENT" ]]; then
     prompt_segment black default "%(!.%{%F{yellow}%}.)$USER"
   fi
 }
```

