### Workflow for a release

* test your code on the dev server, commit the code to be released to the 'dev' branch.
* on the staging server, pull origin dev, test the website, if problems repeat the previous step and iterate until happy. 
* checkout 'live', merge from 'dev' to 'live', 
* in 'live', tag that commit with 'vX.Y.Z' where X, Y, Z are the major, minor, and patch numbers, respectively.
* push code and tags
* on the staging server: pull and checkout that git checkout vX.Y.Z
* test the website on the staging server.
* on the live server: pull and checkout that tag: git checkout vX.Y.Z
* check the live server if alive and working.
