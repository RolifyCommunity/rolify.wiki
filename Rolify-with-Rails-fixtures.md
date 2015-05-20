The following solutions works for Rails 4.2 and assumes roles are attached to a `User` model. To get rolify working with Rails fixtures:

##### Create a `UsersRole` model in `models/users_role.rb`

```
# pretty much exclusively created for our fixtures to work
class UsersRole < ActiveRecord::Base
  belongs_to :user
  belongs_to :role
end
```

##### Create fixtures like so:

```
# users.yml
some_user:

# roles.yml - key here is to NOT include "resource" 
admin_role:
  name: :admin

# users_roles.yml
users_roles1:
  user: some_user
  role: admin
```

##### Add the fixtures to your tests

```
# in some test file
fixtures :users, :roles, :users_roles

users(:some_user).has_role? :admin # => true
```

Explaining Rails fixtures is outside the scope of this wiki. For more information please see [rails fixture documentation](http://guides.rubyonrails.org/testing.html#the-low-down-on-fixtures).