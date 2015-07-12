Drupal connect provide an easy way to set up application with token. But for now it's provide a simple SSO between Drupal sites. You'll also need [oAuth](https://www.drupal.org/project/oauth).

## Create an app
You need to have the modules between two sites. The site that will provide the user info, also known as the father site, will need to have Drupal connect and Drupal apps.

After enabling it `admin/apps`. Then you need to create an app. Populate the name, check the user entity, then check Get. In the tab oAuth information check the option `Connect with` and provide the site address which this app need to provide the information to. This will also determine where the user should redirect to when he commit the `login with` operation.

## SSO in other sites.
Now that we have our application we need to enable the SSO in the children sites. In the child site enable the `Drupal connect reader` module(dc_reader). This is the module that will read the information from the Drupal publisher module in the father site.

Go to `admin/config/services/reader-settings` and fill in the details. The site address will the base address of the father site, the public/secret key are listed in the app settings from the father site. For an easy set up select link as the button style and provide a nice title address.

That's it! You have a SSO between sites.

