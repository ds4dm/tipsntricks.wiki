
# Git completion in bash

In a terminal, you can use the `Tab` key to trigger completion.
We can add completions for the the `git` command , subcommands (`git add`, `git log`, `git status` _etc_.), as well as tracked files in your current project (so you can have completion for files that changed name, were deleted _etc._).

The file can be found [here](https://github.com/git/git/blob/master/contrib/completion/git-completion.bash) and has more information detailed. To use it, it's very simple.

First, download the file:
```bash
curl https://raw.githubusercontent.com/git/git/master/contrib/completion/git-completion.bash > ~/.bash_git_completion
```
Then, add these lines to your ".bashrc" or ".bash_profile"
```bash
if [ -f ~/.bash_git_completion ]; then
    . ~/.bash_git_completion
fi
```
For instance you can run this command to add the lines:
```bash
cat >> ~/.bashrc <<- EOF
if [ -f ~/.bash_git_completion ]; then
    . ~/.bash_git_completion
fi
EOF
```
