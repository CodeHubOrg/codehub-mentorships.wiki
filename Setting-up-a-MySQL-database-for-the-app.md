# Create a database with initial tables and a first user

(This is again written on the basis that we use Laradock, but should be easy to transfer to other environments)           
         
## Set up the database
                  
### 1. Set environment variables for Laradock and the app
Below are the configurations for the two _.env_ files. It does not matter what you choose for names (database, user and password), as long as they are the same for both files. 
                       
_codehub-mentorships/.env_:                    

```
DB_CONNECTION=mysql
DB_HOST=mysql
DB_PORT=3306
DB_DATABASE=mentoring
DB_USERNAME=mentor
DB_PASSWORD=bristol
```
                   
_laradock/.env_:                    
           
Make sure to set the version to 5.7 as otherwise it is easy to run into compatibility issues             
```        
### MYSQL #################################################
MYSQL_VERSION=5.7
MYSQL_DATABASE=mentoring
MYSQL_USER=mentor
MYSQL_PASSWORD=bristol
MYSQL_PORT=3306
MYSQL_ROOT_PASSWORD=root
MYSQL_ENTRYPOINT_INITDB=./mysql/docker-entrypoint-initdb.d
```

### 2. Start docker containers with the new configuration 
Inside the laradock directory, run `docker-compose up -d nginx mysql`


### 3. Create database
Inside laradock, run `docker-compose exec mysql mysql -u root -p`, then enter your db root password.
This should take you onto the mysql commandline inside the _mysql_ docker container.      

Now you can create the database:         
```
mysql>  CREATE DATABASE mentoring;
```
This is all we need to do in this container; _\q_ will take you out of mysql and the container.      

### 4. Create initial tables from inside the workspace container, using the php artisan tool      
Enter the _workspace_ container with `docker-compose exec workspace bash`.        
Inside the container, you should be in the `/var/www` directory
Then type ```php artisan migrate```            
This will create a _migrations_ table, and run the migrations that can be found in the app's _database/migrations_ directory_. They serve to set up _users, password_resets_ and _failed_jobs_ tables.



## 3. Create initial tables from inside the workspace container, and a first user

Enter the _workspace_ container with `docker-compose exec workspace bash`.        
Inside the container, you should be in the `/var/www` directory

Please note, if you have set up the project previously, you might have to run `composer dump-autoload` to make the class for the user seeder available. 

Then you can run:
```
php artisan migrate:fresh --seed
```
This will create the database tables for the application and create a User that you can use to authenticate in the application.

The login credentials for this test user are:

email: test@example.com password: password

After rebuilding the frontend of the app with `npm run dev` or `yarn dev`
you should be able to use these credentials to log in at _localhost/login_
 




