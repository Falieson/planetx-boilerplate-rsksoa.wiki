Maintainence | PlanetX Boilerplate RSKSOA ("PX RSK")
======

Upstream & Author
------
This package is a fork of `falieson/react-starter-kit` which is the fork I use to PR with `kriasoft/react-starter-kit`.<br />
*Sometimes falieson and kriasoft versions of RSKSOA are out-of-sync.*<br />
*Relay Modern is not currently available in RSK, but comes from `koistya/react-starter-kit/relay`*<br />

## Upgrading PX RSKSOA from RSK official
### Update theirs (upstream)
```
$ cd official_rsk
$ git remote -v 
koistya	git@github.com:koistya/react-starter-kit.git (fetch)
koistya	git@github.com:koistya/react-starter-kit.git (push)
origin	git@github.com:Falieson/react-starter-kit.git (fetch)
origin	git@github.com:Falieson/react-starter-kit.git (push)
upstream	git@github.com:koistya/react-starter-kit.git (fetch)
upstream	git@github.com:koistya/react-starter-kit.git (push)

$ git co relay && git fetch -a upstream
$ git merge upstream/relay relay
$ git push
```

### Upgrade ours with theirs as a commit
```
$ cd px_rsksoa
$ git remote -v 
origin	git@github.com:Falieson/planetx-boilerplate-rsksoa.git (fetch)
origin	git@github.com:Falieson/planetx-boilerplate-rsksoa.git (push)
upstream	git@github.com:Falieson/react-starter-kit.git (fetch)
upstream	git@github.com:Falieson/react-starter-kit.git (push)

$ git flow feature start rsk_upgrade
$ git fetch -a upstream 
$ git merge upstream/relay rsk_upgrade
$ git rebase -i HEAD~10 #where 10 is the number of commits in the upgrade
``` 

Squash all the new commits (without a prefix `PX` or `RSK`) into a single commit called `RSK $DATE` like "RSK 201705011" referencing the day of the last included commit

## Continuous Integration of PX RSKSOA


## Publishing a new version of PX RSKSOA
