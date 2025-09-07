The release workflow uses googles [release-please](https://github.com/googleapis/release-please) tool so from that we use these in our development cycle: 

* [semver](https://semver.org/)
* [conventional commits](https://www.conventionalcommits.org/)

## Create a branch

The name of the branch is not that critical, the `CI pipeline` will run on any non-main branch and on pull requests to `main` itself. 

Just take a branch off `main` `HEAD` revision (this example I'm working issue number 34, something about fault detection)
```shell
git checkout main
git pull
git checkout -b feat/34-fault-detection
```

## Develop your code

Whatever it is just develop and commit to your branch as normal (we `squash` merge into `main`), just make sure you are writing [conventional](https://www.conventionalcommits.org/) commit messages!

## Push and PR

Usual push to GitHub, create pull request on `main` and get it merged.  

```shell
git add .
git commit -m 'feat: adds fault detection'
git push
```

## Release Please (main branch pipeline)

**When merging the PR to `main` you must ensure the squashed commit message is a [conventional](https://www.conventionalcommits.org/) commit!**

Once `main` is updated, [release-please](https://github.com/googleapis/release-please) will create a `GitHub` release and update the app version in `Cargo.toml` etc. 

## Publish to `crates.io` (Owner only activity)

This is a manually triggered workflow when a version is suitable for publishing on the public [create library](https://crates.io/) at the minute due to `GitHub` restrictions.
