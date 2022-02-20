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
git config --global user.name "ada" 
git config --global user.email ""
git config --global core.editor ""
git config --global -e # open global settings
git config --global core.autocrlf "" # windows - true, mac - input
```

##### Check settings
```
git --config --global --list  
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
 
- Add the code to staging area 
```
git add "filename.fileformat"    
```

- Check status 
```
git status    
```

- Store in repository   
```
git commit -m "comments"       
```  
 

