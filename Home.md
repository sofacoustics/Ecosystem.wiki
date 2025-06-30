Welcome to the Ecosystem wiki!

### Workflow for a release

* test your code on the dev server, commit the code to be released to the 'dev' branch.
* in 'dev', tag that commit with 'vX.Y.Z' where X, Y, Z are the major, minor, and patch numbers, respectively.
* push code and tags
* checkout 'live', merge from 'dev' to 'live', push.
* on the live server: pull and checkout that tag: git checkout vX.Y.Z
* check the live server if alive and working.