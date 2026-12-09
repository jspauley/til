# Updating The Terminal Prompt

Since macOS Catalina, the default shell has been **zsh** instead of **bash**.

As a result, the prompt must now be edited in the **zsh** profile when using default settings. While it's possible to still use **bash** in Terminal, it hasn't been updated in many years.

The best place to modify your prompt is in the `.zshrc` file. You can edit this with **nano** using the following command:

```zsh
nano ~/.zshrc
```

If there is no `PROMPT` line, you can add one at the beginning of the file.

Using different prompt expansions, you can fully customize Terminal. The default prompt is:

```zsh
PROMPT="%n@%m %1~ %# "
```

New Terminal windows will use the updated prompt. To apply it to the current window, run the following command:

```zsh
source ~/.zshrc
```

The full list of prompt expansion options can be found [here](https://zsh.sourceforge.io/Doc/Release/Prompt-Expansion.html#Prompt-Expansion).

I've also found [this guide](https://scriptingosx.com/2019/06/moving-to-zsh-part-2-configuration-files/) to be particularly helpful.
