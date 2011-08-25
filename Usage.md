## Add a role to a user

1. To define a global role:

        user = User.find(1)
        user.has_role "admin"

2. To define a role scoped to a resource

        user = User.find(2)
        user.has_role "moderator", Forum.first

## Check roles

1. To check if a user has a global role:

        user = User.find(1)
        user.has_role "admin" # sets a global role
        user.has_role? "admin"
        => true

2. To check if a user has a role scoped to a resource:

        user = User.find(2)
        user.has_role "moderator", Forum.first # sets a role scoped to a resource
        user.has_role? "moderator", Forum.first
        => true
        user.has_role? "moderator", Forum.last
        => false

3. A global role has an implicit role for all resources:

        user = User.find(3)
        user.has_role "moderator" # sets a global role
        user.has_role? "moderator", Forum.first
        => true
        user.has_role? "moderator", Forum.last
        => true

4. Using dynamic shortcuts

        user = User.find(1)
        user.has_role "admin" # sets a global role
        user.is_admin?
        => true
        user.has_role "moderator", Forum.first
        user.is_moderator_of? Forum.last
        => false

5. Some people may have some incompatibility issue with dynamic shortcuts (that use dynamic_method under the hood) with some gems like omniauth, you can disable dynamic_methods by changing the setting in the initializer file:

        Rolify.dynamic_shortcuts = false

## Multiple roles checking

1. Check if the user has ALL specified roles

        user = User.find(1)
        user.has_role "admin" # sets a global role
        user.has_role "moderator", Forum.first # sets a role scoped to a resource
        user.has_all_roles? "admin", { :name => "moderator", :resource => Forum.first }
        => true
        user.has_all_roles? "admin", { :name => "moderator", :resource => Forum.last }
        => false

2. Check if the user has ANY of specified role

        user = User.find(1)
        user.has_role "admin" # sets a global role
        user.has_role "moderator", Forum.first # sets a role scoped to a resource
        user.has_any_role? "admin", { :name => "moderator", :resource => Forum.first }
        => true
        user.has_any_role? "admin", { :name => "moderator", :resource => Forum.last }
        => true

## Remove a role from a user

1. Remove a global role

        user = User.find(1)
        user.has_no_role "admin"
        => true # if user got a admin role

2. Remove a role scoped to a resource

        user = User.find(2)
        user.has_no_role "moderator", Forum.first
        => true # if user got a moderator role on Forum.first

**Please note that**:

* Trying to remove a global role whereas the user a role with the same name on a resource will remove that scoped role
* Trying to remove a role scoped to a resource whereas the user has a global role won't remove it


Previous: [Configuration](https://github.com/EppO/rolify/wiki/Configuration)