This is a setup written by me in the old Ariscu wiki. It's probably outdated but might give hints here and there

# Overview
This page documents the setup required for a local ComplyWorks setup. You might need this with the upcoming integration with CW and Ariscu. If you need a local Ariscu setup, please refer to [this page](https://github.com/greengain/digilex/wiki/Ariscu-Setup).

# Getting Started
1. You need to get the ComplyWorks repo. As they are hosting it themselves, you'd need VPN access, or you need to ask another GG dev who might have the repo already. At the time of writing, you can ask Pierre or Niel. Make sure the repo is up to date, if possible.
2. All necessary resource are located in [our resources dump repo](https://github.com/greengain/resources). If this article refers to a script and does not link to it directly, chances are it's in [this folder](https://github.com/greengain/resources/blob/master/complyworks-setup). I recommend that you also clone this repo so that you have easy access to all the resources it contains, and also any updates that are made.
3. There is a readme in the resources repo that was written by Jason from ComplyWorks. If anything in this writeup is unclear, you can [refer to the readme](https://github.com/greengain/resources/blob/master/complyworks-setup/README.md).
4. You will need MySQL installed. Use whichever method you prefer, but this article will assume you have access via cli. I installed through Homebrew on Mac.
    * A good way to check is just to type `mysql` into your terminal.
    * `which mysql` will give you an idea of which service was/is used to manage mysql.
    * Make sure that the actual MySQL service is not started or running. We are going to use Docker for this later.
5. You will need Docker installed and available through cli.
    * You can download [from here](https://store.docker.com/editions/community/docker-ce-desktop-mac)
6. You will need PHP installed. I installed with Homebrew on Mac.
    * Once again, you don't need the actual services running, as the PHP Docker container will be used to run the services. Installing this is just so that it's a little easier accessible through cli.

# Steps
1. Edit the `PROJECT_DIR` variable in `start.sh` (in the resources repo referred to in Step 2 of Getting Started of this guide). Change the value to point to your local repo that you cloned in Step 1.
1. Build the containers. You need to run the script with the Dockerfile in the same folder. Note that this is in the resources repo spoken about in Step 2.
    ```
    ./start.sh build
    ```
2. Start the containers
    ```
    ./start.sh start
    ```
3. If you run `docker ps`, you should see 3 new containers running: PHP, mariadb and nginx.

    ![](https://github.com/greengain/resources/blob/master/guide-images/cw-docker-containers.png)
4. Change your directory to `[ComplyWorks code repo]/database/schema`. This is where all the necessary DBs are defined.
5. You need to use `db.sql`:
    ```
    mysql -u root -h 127.0.0.1 < db.sql
    ```
    *It's important to note here that you should be connecting to the running Docker container for mysql. The port is set to expose to 3306, which is also the default MySQL port. Make sure that you're hitting the docker instance, and not the system default one. See the screenshot below for expected output. Note the server version.*

    ![](https://github.com/greengain/resources/blob/master/guide-images/cw-database-output.png)

    *If you're on Mac, and you're seeing anything about Homebrew, you are hitting the wrong MySQL. Make sure you stop any system default mysql services.*
6. Run the following to populate the databases with tables:
    ```
    mysql -u root -h 127.0.0.1 AccessControl < AccessControl.sql
    mysql -u root -h 127.0.0.1 HSE < HSE.sql (Read the note in Step 14 first before running this one)
    mysql -u root -h 127.0.0.1 AssetLists < AssetLists.sql
    mysql -u root -h 127.0.0.1 HSEarchive < HSEarchive.sql
    mysql -u root -h 127.0.0.1 HSE_Deletions < HSE_Deletions.sql
    mysql -u root -h 127.0.0.1 LiveSupport < LiveSupport.sql
    mysql -u root -h 127.0.0.1 Message < Message.sql
    mysql -u root -h 127.0.0.1 MLD < MLD.sql
    mysql -u root -h 127.0.0.1 Notifications < Notifications.sql
    mysql -u root -h 127.0.0.1 OpenCart < OpenCart.sql
    mysql -u root -h 127.0.0.1 ProjectManagement < ProjectManagement.sql
    mysql -u root -h 127.0.0.1 Tags < Tags.sql
    mysql -u root -h 127.0.0.1 TrackWorks2 < TrackWorks2.sql
    mysql -u root -h 127.0.0.1 Videos < Videos.sql
    ```
   **Note** This file order is important, because some of the SQL files depend on each other.
7. Change your directory to `[ComplyWorks code repo]`
8. Create an env file, if you don't have one already:
    ```
    cp .env.example .env
    ```
9. Run a `composer install`. This step can potentially give a few problems with missing PHP extensions. Try to run `composer install --ignore-platform-reqs`, or install the PHP extensions individually that are requested in the output.
    * If you are having problems with the Imagick extension, I followed the instructions in [this answer](https://github.com/Homebrew/homebrew-core/issues/26408#issuecomment-381417328), but the entire thread may be of use to you.
    * If you are getting errors from `php artisan` about encrypters, ciphers, or keys that are invalid, make sure that you have copied the .env file, and that the following key and value are present: `APP_KEY=base64:CMYCFlynIuLZFbQ73cUc0RzRZZIL7qWw7scsm4ZlV1M=`
    * Run `php artisan key:generate`
10. Run the following commands in order:
    * `php artisan i18n:cache-translations`
    * `php artisan route:cache`
    * `php artisan build:generate-css-colors`
    * `npm install`
    * `npm run prod`
11. Create a new folder in the project root called "sessions": `mkdir sessions`
12. Give write permissions for the "storage" folder: `chmod -R 777 storage/`
13. Run the seeds (Read the note below first): 

    ```
    php artisan db:seedfaker --seed=all --exclude=chaos --email=yourmail@domain.com
    ``` 
    Note: The seeds may not be important if you have a full dump of `HSE.sql` (which I recommend you get). Also 
    note that HSE.sql must be skipped in step 7.