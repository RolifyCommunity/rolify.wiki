## Using rolify's generator

1. Generate Role Model
    First, create your Role model and migration file using this generator:
    
        rails g rolify:role Role User

    Role and User classes are the default. You can specify any Role class name you want. This is completly a new file so any name can do the job. For the User class name, you would probably use the one provided by your authentication solution. rolify just adds some class methods in an existing User class.

    You can also enable dynamic shortcut methods usage by adding ``--dynamic-shortcuts`` like this: 

        rails g rolify:role Role User --dynamic_shortcuts

    **Starting from rolify v2, dynamic shortcuts are disabled by default.**

2. Run the migration

    Let’s migrate !

        rake db:migrate

Previous: [Installation](https://github.com/EppO/rolify/wiki/Installation) | Next: [Usage](https://github.com/EppO/rolify/wiki/Usage)