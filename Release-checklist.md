Publishing a new release

1. Change log (on GitHub)
2. Create local clone of qminer/qminer: `git clone git@github.com:qminer/qminer.git qminer_master`
3. Update version:
  - `cd qminer_master; npm install; npm version major -m "New release: %s"`
  - `cd qminer_master; npm install; npm version minor -m "New release: %s"`
  - `cd qminer_master; npm install; npm version patch -m "New release: %s"`
4. Update documentation: `cd tools; ./genNodeDoc.sh; cd ..`
4. Check for potential new doc files: `git status` and commit new docs: `git commit -a -m "Documentation update"`
5. Push local clone to qminer/qminer
6. Create new release on GitHub
7. Update CI branch (instructions below)
7. Update os-x branch (instructions below)
8. Build and publish ARMv7 (manual)
9. Wait for 20 minutes so binaries for new version are created
10. Publish to NPM: `npm publish` (check that pre-gyp finished: `aws s3 ls node-qminer-binary`)
11. Send email to qminer mailing list


Publish all linux and windows binaries:

1. `git config --global merge.ours.driver true`
2. Create local clone of qminer/qminer: `git clone git@github.com:qminer/qminer.git qminer_ci`
3. Update: `cd qminer_ci; git checkout -b ci_matrix origin/ci_matrix`
4. `git merge master -m "[publish binary]"`
5. `git push origin ci_matrix:ci_matrix`


Publish osx-binaries:

1. `git config --global merge.ours.driver true`
2. Create local clone of qminer/qminer: `git clone git@github.com:qminer/qminer.git qminer_osx`
3. Update: `cd qminer_osx; git checkout -b osx-binaries origin/osx-binaries`
4. `git merge master -m "[publish binary]"`
5. `git push origin osx-binaries:osx-binaries`

The osx-binaries branch should never be edited (except for .travis.yml if necessary) and one should never merge from osx-binaries to master. Only merge changes from master to osx-binaries so that the osx binaries are built by travis and published to amazon s3. Two files are always ignored (see .gitattributes): .travis.yml and appveyor.yml.

The same goes for the ci_matrix branch - never edit, except for .travis.yml and appveyor if necessary.