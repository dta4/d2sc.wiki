We love UI's. Because console is another UI, an *aliased* git [**hub** CLI][0] is used, here.

[0]: https://hub.github.com/

```bash
# install hub binary
curl -sL https://github.com/github/hub/releases/download/v2.12.8/hub-linux-amd64-2.12.8.tgz |\
 sudo tar -C /usr/local/bin -xvzf- --strip-components=2 hub-linux-amd64-2.12.8/bin/hub

# install bash completion
curl -sL https://github.com/github/hub/releases/download/v2.12.8/hub-linux-amd64-2.12.8.tgz |\
 sudo tar -C /etc/bash_completion.d -xvzf- --strip-components=2 hub-linux-amd64-2.12.8/etc/hub.bash_completion.sh

# alias hub
eval "$(hub alias -s)"
```

```bash
# HTTPS instead of git or SSH
git config --global hub.protocol https

export ORG=dta4
export REP=d2sc
# export USR=foobar
```

#### Maintainer creates a *none empty* new upstream on github.com:
```bash
mkdir $REP && cd $REP && touch .gitkeep
git init
git add . && git commit -m "It begins."
git branch stable master
# https://developer.github.com/v3/repos/#create
# git api /orgs/$ORG/repos -F name=$REP
# git remote add -f origin https://github.com/$ORG/$REP
# or instead:
git create $ORG/$REP
git push origin --all
cd .. && rm -Rf $REP
```

#### Developer creates fork on github.com:
```bash
# https://developer.github.com/v3/repos/forks/#create-a-fork
# git clone https://github.com/$ORG/$REP && cd $REP
# git api -X POST /repos/$ORG/$REP/forks
# git remote rename origin upstream
# git remote add -f origin https://github.com/$USR/$REP
# or instead:
git clone $ORG/$REP && cd $REP
git fork --remote-name=origin
git branch -u origin/master
git remote -v
git branch -a
```

#### Developer branches, publishes local commits to fork and contributes via PR:
```bash
git checkout -b branch
# ...
git commit -m '(Initial) commit.'
# IMPORTANT: Dangerous! Attempts to push to upstream instead of origin, with the defaults...
#                       ...needs further investigation.
### git pull-request -f -p -m 'Requesting a (first) pull...'
```

#### Developer keeps the fork in sync with the upstream:
```bash
# git status
# git fetch upstream
# git merge upstream/master master
# -or- rebase upstream/master
# git sync
# git push origin # --all
```
