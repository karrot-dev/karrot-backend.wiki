# git pull request workflow

At the moment you will have the `yunity/*` repos cloned on your computer. To move to the pull request workflow you need to fork the repo you want to contribute to and update your git remotes as follows:

## Before

```
$ git remote -v
origin	git@github.com:yunity/yunity-webapp-common.git (fetch)
origin	git@github.com:yunity/yunity-webapp-common.git (push)
```

## Commands to run

```
git remote set-url origin git@github.com:YOUR_USERNAME/yunity-webapp-common.git
git remote add upstream git@github.com:yunity/yunity-webapp-common.git
```

## After

```
$ git remote -v
origin	git@github.com:YOUR_USERNAME/yunity-webapp-common.git (fetch)
origin	git@github.com:YOUR_USERNAME/yunity-webapp-common.git (push)
upstream	git@github.com:yunity/yunity-webapp-common.git (fetch)
upstream	git@github.com:yunity/yunity-webapp-common.git (push)
```

## Process

...