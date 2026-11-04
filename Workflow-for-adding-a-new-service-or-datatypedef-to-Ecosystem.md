Here we provide the workflow required with adding a something to the MySQL tables in the Ecosystem. Example for a use case: add the Widget "CSV Viewer" for the Datatype "Other". 

## Adding a new service

If you want to add a new service, then you must add it to the `laravel/database/seeders/Static/ServiceSeeder.php` file. Add a new entry to the `services` array in the `run()` function. E.g.:

      [
        'key' => 'my-new-service', # this must be unique to all services
        'name' => 'My New Service',
        'description' => 'Does something really funky!',
        'exe' => 'sudo -u sonicom /opt/scripts/my-service-start-script.sh',
        'parameters' => 'doSomething',
        'timeout' => '900',
      ],

Then run the static seeders (see below).

## Adding a new datafiletype

If you want to add a new datafiletype, then add a new entry to the `datafiletypes` array in the `run()` function in the file `laravel/database/seeders/Static/DatafiletypeSeeder.php`. The entry would look something like this:

    [ 
      'key' => 'test-datafiletype', # the string used instead of an ID to define relationships. This prevents ID drift between servers from breaking relationships
      'name' => 'Test Datafiletype: (CSV)', # the string displayed in the Datafiletyp dropdown box
      'default_widget' => Widget::where('key', 'properties')->first()->id, # the default widget
      'extension' => '.csv',
      'mimetypes' => 'text/csv',
      'description' => 'Test data file type using static seeders'
    ],


## Adding a new widget

You can add a new widget by adding a new entry to `widgets` array in the `run()` function in the  file `laravel/database/seeders/Static/WidgetSeeder.php`. The entry would look something like this:

      [
        'key' => 'test-csv-table', # a string unique to all widgets. This is used instead of the ID so that ID drift between servers won't break relationships.
        'name' => 'A test CSV Table', # the name of the widget to appear in the widget dropdown.
        'description' => 'A test widget to display CSV data as a table', # the description displayed underneath the widget dropdown
        'view' => 'csv-table', # the name of the view to display for this widget
        'service_id' => Service::where('key', 'your-service-key')->first()->id, # Add this line if you want to connect the widget to a service
      ],

## Connecting the datafiletype to the widget

Now that we have the new datafiletype and widget, we need to link the two together. Since one datafiletype can be displayed with more than  one widget, and a widget can be used by more than one datafiletype, this needs to be done in an additional table. Add a new entry to the `run()` function in the file `laravel/database/seeders/Static/DatafiletypeWidgetSeeder.php`. The entry should look something like this:

    $datafiletype = Datafiletype::where('key', 'test-datafiletype')->first(); # Get the new datafiletype using its key
    $datafiletype->widgets()->sync([ # add linking entries for the following widgets
      Widget::where('key', 'properties')->first()->id => ['is_active' => 1], # Specify that the 'properties' widget can be used with the 'test-datafiletype' widget
      Widget::where('key', 'csv-table')->first()->id => ['is_active' => 1], # Specify that the 'csv-table' widget can be used with the 'test-datafiletype' widget
      Widget::where('key', 'test-csv-table')->first()->id => ['is_active' => 1], # Specify that the 'test-csv-table' widget can be used with the 'test-datafiletype' widget
    ]);

## Running the static seeders

Copy files to server, or check them out. Then log on to server via Terminal (e.g. Windows PowerShell), using your personal user name, and your private key file:

    ssh -i "C:\Users\[user name]\.ssh\private_key_openssh" -p 22 sonicom@ubuntu-vm-1.kfs.oeaw.ac.at

Now you can then run the static seeders manually as follows:

    cd isf-sonicom-laravel/laravel/
    php artisan db:seed --force --class StaticSeeder

Alternatively, if the code was checked in  from elsewhere. you can check out the code, which will run the static seeders automatically.