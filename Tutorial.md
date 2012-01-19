# Devise + CanCan + rolify Tutorial

This Tutorial shows you how to setup a [Rails 3.1](https://github.com/rails/rails/tree/3-1-stable) application with a strong and flexible authentication/authorization stack using [Devise](https://github.com/plataformatec/devise), [CanCan](https://github.com/ryanb/cancan) and [rolify](https://github.com/EppO/rolify)

# Installation

1. First, create a bare new rails app. If you have already an existing app with Devise and Cancan already set up and you just want to add rolify, just add rolify in your Gemfile, run `bundle install` and skip to step 6
  * `# rails new rolify_tutorial`
  * edit the `Gemfile` and add Devise, CanCan and rolify gems:

            gem 'devise'
            gem 'cancan'
            gem 'rolify'

2. run `bundle install` to install all required gems

3. Run Devise generator
  * `# rails generate devise:install`

4. Create the User model from Devise
  * `# rails generate devise User`

5. Create the Ability class from CanCan
  * `# rails generate cancan:ability`

6. Create the Role class from rolify
  * `# rails generate rolify:role`

# Configuration

1. Configure Devise as your needs. Follow [Devise README](https://github.com/plataformatec/devise/blob/master/README.rdoc) for any details

2. Edit the Ability model class, add these lines in the initialize method:

         if user.has_role? "admin"
           can :manage, :all
         else
           can :read, :all
         end


# Usage

1. Create a User using `rails console`

        > user = User.new
        > user.email = "anyemail@ddress.com"
        > user.password = "test1234"
        > user.save

2. Add a role to the new User

        > user.has_role "admin"

3. Check if the user has admin rights

        > ability = Ability.new(user)
        > ability.can? :manage, :all
         => true

