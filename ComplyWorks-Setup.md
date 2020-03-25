_This is a newer version of stuff to do in order for the local CW setup to run. It was written by Pierre. I suspect there are still things missing; I didn't test this from scratch_

**_Oh and I didn't bother to format this. Get over it_**

* Install Ubuntu - change from SATA to ADHP (or something)
* Install Sublime
* Install Sublime Merge
* Clone repo: http://gitlab.complyworks.staff/ariscu/cw.git
* Install Docker: https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-on-ubuntu-18-04
* Install SQL: sudo apt install mysql-client-core-5.7
* Get mysqldump: sudo apt install mariadb-clients
* mysqldump -u root -P 3307 -h 192.168.35.151 HSE ProjectPremobilizationPremobContractor | mysql -uroot -h 127.0.0.1 HSE
* mysqldump -u root -P 3307 -h 192.168.35.151 HSE ProjectUser | mysql -uroot -h 127.0.0.1 HSE
* mysqldump -u root -P 3307 -h 192.168.35.151 HSE MembershipType | mysql -uroot -h 127.0.0.1 HSE
mysqldump -u root -P 3307 -h 192.168.35.151 ACM TaskPriority | mysql -uroot -h 127.0.0.1 ACM
* php artisan db:seedfaker --seed=all --exclude=chaos --email=pierrej@complyworks.com\
* Run all the SQL:
	mysql -u root -h 127.0.0.1 AccessControl < AccessControl.sql
	mysql -u root -h 127.0.0.1 HSE < HSE.sql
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
* Install PHP: sudo apt install php7.2-cli
* Install Node:
	a) curl -sL https://deb.nodesource.com/setup_10.x | sudo -E bash -
	b) sudo apt-get install -y nodejs
* Install missing php libraries: sudo apt install php-curl php-gd php-imagick php-intl php-mysqli php-mbstring php-imap php-xml php-zip
* In CW dir: ./bin/docker init
* Initialize conntainers: sudo ./bin/docker init
* ./bin/build
* sudo ./bin/docker start
* In docker/Dockerfile remove hp7-pear-mail_mime \ (line 46)
* In docker/site.conf change from /data/app/public to /data/cw/public.
* In legacy/package/vendor/composer/ClassLoader.php change $search = $subPath . '\\'; to $search = $subPath.'\\';