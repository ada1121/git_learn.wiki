 ## Install Git
- Download [Git - Downloads ](http://git-scm.com/downloads)

## Basic

- Benefit of version control systems
  - track history
  - work together with teammates

- Types
  - centralized (subversion, team foundation server )
  - distributed (git, mercurial)

- Advantages of git
  - free
  - open source
  - super fast
  - scalable
  - cheap branching and merging
 

##### Basic settings

```bash
git config --global user.name "xyh"s
git config --global user.email ""
git config --global core.editor ""
git config --global -e # open global settings
git config --global core.autocrlf "" # windows - true, mac - input
```


##### help messages

```bash
git config --help # details
git config -h # brief
``` 

## Creating snapshots

- Initialization  
``` 
mkdir CRSJuptyer
cd CRSJuptyer
git init # initialized empty Git repository
```
