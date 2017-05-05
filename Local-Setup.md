When we are putting prod database to dev env, then follow these steps after db import.

* Disable following module and rule
`drush dis stage_file_proxy && drush sqlq "update rules_config set status = 0 where name like '%force_user%'"`

If above doesn't work then disable simplesamlphp_auth module.

* Now use `drupal uli` to get login url