# create-zsh-plugin

Generate a Zsh plugin interactively. Run these commands in Zsh from a workspace where both directory names are unused. The generator overwrites an existing plugin file.

```zsh
git clone https://github.com/zpm-zsh/create-zsh-plugin.git
repo=$PWD/create-zsh-plugin
source "$repo/create-zsh-plugin.plugin.zsh"
fpath=("$repo/functions" $fpath)
autoload -Uz create-zsh-plugin
create-zsh-plugin demo-plugin
```

Enter `1` for Yes or `2` for No at each prompt. The generator writes
`demo-plugin/demo-plugin.plugin.zsh` and can add a `functions/` directory,
a `bin/` directory and a Hello World example. If zpm-link is loaded, you
can also link the plugin locally.
