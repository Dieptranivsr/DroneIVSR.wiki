## Configuring Git in WSL
### Requirements
> My two assumptions for this are that you have Windows 10/11 and WSL already installed.
> The terminal commands used are based off of Ubuntu/Debian based Linux distributions.

```shell
$ git config --global credential.helper store
$ git init -b main
or $ git init && git symbolic-ref HEAD refs/heads/main
$ git add *
$ git commit -m "any comments"
```

```shell
$ git remote add origin URL eg: https://github.com/Dieptranivsr/commonapi_someip_example.git
$ git remote -v
$ git push origin main
```

This is an example of what the .gitignore file could look like:

```shell
# Ignore Mac system files
.DS_store

# Ignore node_modules folder
node_modules

# Ignore all text files
*.txt

# Ignore files related to API keys
.env

# Ignore SASS config files
.sass-cache
```