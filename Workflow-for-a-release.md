### Workflow for a release

1. Test your code on the dev server, commit the code to be released to the 'dev' branch.
2. Copy the 'live' database to 'staging' database (don't know how to do this, skipping).
3. On the staging server: 
  * Pull the code: pull origin dev
  * Migrate the database: laravel/artisan migrate
  * SOFA Toolbox update (if required): In ~/lib/SOFAtoolbox/SOFAtoolbox/ do git pull. 
  * Test the website. If problems repeat from step #1. Iterate until happy.
  * Ultimate tests: 
    * Bulk upload on https://sonicom-staging.amtoolbox.org/databases/4 as Admin
    * Bulk upload on https://sonicom-staging.amtoolbox.org/databases/4 als "Piotr NOT Admin"
4. Checkout 'live' branch, merge from 'dev' to 'live'.
5. In 'live' branch, tag that commit with 'vX.Y.Z' where X, Y, Z are the major, minor, and patch numbers, respectively.
6. Push code and tags.
7. On the staging server: switch to live, reset hard, pull and checkout that tags: git checkout vX.Y.Z
8. Sanity check of the website on the staging server: https://sonicom-staging.amtoolbox.org/about correct version?
9. On the live server: 
  * Pull the code: git pull
  * Checkout that tag: git checkout vX.Y.Z
  * laravel/artisan migrate
  * SOFA Toolbox update (if required): In ~/lib/SOFAtoolbox/SOFAtoolbox/ do git pull. 
  * Check the live server if alive and working:
    * https://ecosystem.sonicom.eu/about: correct version? 
    * Bulk upload on https://ecosystem.sonicom.eu/databases/28

Done!