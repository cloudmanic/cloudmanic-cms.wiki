Most of the configuration for Cloudmanic CMS is done via the Config table. However there are a few configs that must be made before loading the database. Typically these are just database related configurations.

If you marry your CMS with a [framework](https://github.com/cloudmanic/cloudmanic-cms/wiki/Frameworks) you really do not need to configure anything extra. If you do not marry with a framework or you want to override the framework settings you can pass in a configuration file. 

Here are instructions on how to build your own config file.

1) Somewhere out of the document root create a file and name it as you wish. For this example we will call it cms.php. In that file add the following. 

```php
<?php
return array(
	// Database
	'db_host' => 'localhost',
	'db_database' => 'cms',
	'db_username' => 'root',
	'db_password' => '',

	// CMS Configs
	'table_base' => 'CMS_'
);  
```

You can also add just the settings you want to override. Also, if you want to override the other settings that live in the database you can do that here as well.

The key is make sure you have your database settings somewhere. Either via a framework or here.

2) Make your index.php file look like the following.

```php
require '../../vendor/autoload.php';

CMS::config_file('../../cms.php');
CMS::framework('laravel3', '../../application');
require CMS::boostrap('../../vendor');
```

So this will set an external config file called cms.php. It will also connect with the laravel3 framework. The system will look at laravel3 for configuration information. Then it will look at the config file (notice the order you call these things does not matter). The external file you include will override any settings from laravel3.

Please note you do not need to include a framework. You can just include the config file. Just need to include one or the other (or both).

