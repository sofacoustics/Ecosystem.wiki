### Workflow for a release

1. Test your code on the dev server, commit the code to be released to the 'dev' branch.
2. Copy the 'live' database to 'staging' database.
3. On the staging server: 
  * Pull the code: pull origin dev
  * Migrate the database: laravel/artisan migrate
  * Check if ~/lib/SOFAtoolbox/SOFAtoolbox is the same on dev and staging server. 
  * Test the website. If problems repeat from step #1. Iterate until happy. 
4. Checkout 'live' branch, merge from 'dev' to 'live', 
5. In 'live' branch, tag that commit with 'vX.Y.Z' where X, Y, Z are the major, minor, and patch numbers, respectively.
6. Push code and tags.
7. On the staging server: pull and checkout that tags: git checkout vX.Y.Z
8. Sanity check of the website on the staging server.
9. On the live server: 
  * Pull the code: git pull
  * Checkout that tag: git checkout vX.Y.Z
  * laravel/artisan migrate
  * Check if ~/lib/SOFAtoolbox is the same on dev and live server. (Copy does not work! To be solved!!!!)
  * Check the live server if alive and working.

Done!