Publishing a new release

1. Change log (on GitHub)
2. Create local clone of qminer/qminer: `git clone git@github.com:qminer/qminer.git qminer_master`
3. Update documentation: `npm install`, `cd tools; ./genNodeDoc.sh` and commit new docs.
4. Update version: `npm version [major|minor|patch] -m "New release: %s"`
5. Push local clone to qminer/qminer
6. Create new release on GitHub
7. Update os-x branch (instructions below)
8. Build and publish ARMv7 (manual)
9. Wait for 20 minutes so binaries for new version are created
10. Publish to NPM: `npm publish`
11. Send email to qminer mailing list

Update documentation:

1. `npm install`
2. get old version of node_modules/jsdoc-baseline
3. `cd tools; ./genNodeDoc.sh`

Publish osx-binaries:

1. `git config --global merge.ours.driver true`
2. Create local clone of qminer/qminer: `git clone git@github.com:qminer/qminer.git qminer_osx`
3. CD to `qminer_osx` and `git checkout -b osx-binaries origin/osx-binaries`
4. `git merge master -m "[publish binary]"`
5. `git push origin osx-binaries:osx-binaries`

Publish all linux and windows binaries:

1. `git config --global merge.ours.driver true`
2. Create local clone of qminer/qminer: `git clone git@github.com:qminer/qminer.git qminer_ci`
3. CD to `qminer_ci` and `git checkout -b ci_matrix origin/ci_matrix`
4. `git merge master -m "[publish binary]"`
5. `git push origin ci_matrix:ci_matrix`

The osx-binaries branch should never be edited (except for .travis.yml if necessary) and one should never merge from osx-binaries to master. Only merge changes from master to osx-binaries so that the osx binaries are built by travis and published to amazon s3. Two files are always ignored (see .gitattributes): .travis.yml and appveyor.yml.

The same goes for the ci_matrix branch - never edit, except for .travis.yml and appveyor if necessary.