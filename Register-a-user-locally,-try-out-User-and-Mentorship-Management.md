## Registering a user, setting roles

(User management is currently on branch katja/usermanage-and-csv; you will need to run `composer install` and `php artisan migrate:fresh --seed` to install roles and permissions)

You can try the following to register a new user, and see different permissions in action. 

To mock email verification, you will need to set the MAIL_MAILER variable in _codehub-mentorships/.env_ to log.

In case you are still logged in as _test@example.com_, log out, and click 'Register' on the login page. Enter and submit your details. 

To retrieve the activation link, go to storage/logs and open laravel.log with _tail -f laravel.log_. The link will have the structure
http://localhost/email/verify/[id]/[token]. When you open this link in the browser your email will be verified and you should be redirected to the dashboard. From here you can create mentee and mentor profiles. -- If you see an error regarding permissions on the storage directory, change the owner or permissions recursively (on local you can do `chmod -R 777 storage`)

You can now log in as either superuser (with test@example.com and 'password' as the password), or your newly created user. When logged in as the superuser, you should see 'Manage users' and 'Manage mentorships' in the navigation of the dashboard page.

If you previously created mentor and/or mentor profile(s) for your new user, you should see the name on the profiles list on _http://localhost/admin_ and you could pair them with a mentee or mentor using the pair button at the bottom. When you switch to the summary view, you can unpair again. 

You should also see your new user on the User management page, _http://localhost/admin/users_. You can choose to assign a role to that user. For example, as a mentorship manager, when you log in as them again, they would be able to see the 'Manage mentorships' page and use its functionality, but they won't see 'Manage users'. 


 
