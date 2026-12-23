### Workflow for a release

1. Commit the code from your local repo to be released to the 'dev' branch, then test it on the dev server (`git pull ecosystem dev`).
2. Copy the 'live' database to 'staging' database.
3. On the staging server (ubuntu-vm-3): 
  * Checkout 'dev': `git checkout dev`
  * Pull the code: `git pull origin dev`
  * Delete old logs: `rm laravel/storage/logs/*.log`
  * Start static seeders: `laravel/artisan db:seed --class StaticSeeder`
  * If required: Update the SOFA Toolbox: `git -C ~/lib/SOFAtoolbox/ pull`.  
  * Test the website. If problems repeat from step #1. Iterate until happy.
  * Ultimate tests: 
    * Bulk upload on https://sonicom-staging.amtoolbox.org/databases/28 as Admin
    * Bulk upload on https://sonicom-staging.amtoolbox.org/databases/28 as "Piotr NOT Admin"
    * Wait until https://sonicom-staging.amtoolbox.org/admin/services shows an empty Jobs table
    * In the meantime, test in Incognito mode if accessible:
      * https://sonicom-staging.amtoolbox.org/datafiles/49926
      * https://sonicom-staging.amtoolbox.org/datasets/25640
      * https://sonicom-staging.amtoolbox.org/databases/79/showdatasets?
      * https://sonicom-staging.amtoolbox.org/databases/59
    * and if not accessible: 
      * https://sonicom-staging.amtoolbox.org/databases/90
      * https://sonicom-staging.amtoolbox.org/databases/90/showdatasets?
      * https://sonicom-staging.amtoolbox.org/datasets/26193
      * https://sonicom-staging.amtoolbox.org/datafiles/51794
    * Check if https://sonicom-staging.amtoolbox.org/admin/services shows an empty Service Logs table
4. On your computer: 
  * Checkout 'live' branch (`git checkout live`), merge from 'dev' to 'live' (`git merge dev`).
  * In 'live' branch, tag that commit with 'vX.Y.Z' where X, Y, Z are the major, minor, and patch numbers, respectively (`git tag vX.Y.Z`).
  * Push code and tags.
  * Checkout 'dev' branch (`git checkout dev`) and merge from 'live' to 'dev' (`git merge live`).
7. On the staging server:
  * reset hard (`git reset --hard`)
  * switch to live (`git checkout live`)
  * pull the code, fetch all tags and checkout that tag: `git pull origin live && git fetch --tags --force && git checkout vX.Y.Z`
  * Sanity check of the website on the staging server: https://sonicom-staging.amtoolbox.org/about: correct version?
8. On the live server (ubuntu-vm-2): 
  * Set the page to maintenance mode: `laravel/artisan down`
  * Prepare git: `git pull origin live && git fetch --tags --force`
  * Checkout that release: `git checkout vX.Y.Z`
  * If required, update the SOFA Toolbox: `git -C ~/lib/SOFAtoolbox/ pull`. 
  * Start static seeders: `laravel/artisan db:seed --class StaticSeeder`
  * Switch on the page: `laravel/artisan up`
  * Check the live server if alive and working:
    * https://ecosystem.sonicom.eu/about: correct version? 
    * Bulk upload on https://ecosystem.sonicom.eu/databases/28 as "Piotr NOT Admin".
    * Wait until https://ecosystem.sonicom.eu/admin/services shows an empty Jobs table
    * Check if https://ecosystem.sonicom.eu/admin/services shows an empty Service Logs table

Done!