In the terminal, write
```
>$ rails new <app_name>
...
>$ bundle install
...
>$ rails server
...
```
---

<h3> 'rails new' Command </h3>

 `rails new <app_name>` creates a new Rails app by generating "a number of files and folders that we will use to build the app" (codeacademy: Ruby on Rails). These folders include `app`, `bin`, `config`, `public`, `test`, etc. It also creates files `README.rdoc`, `Rakefile`, and `config.ru`. This is the starting point of EVERY Rails project and automates the creation of folders and files you will need.

---

<h3> 'bundle install` Command </h3>

`bundle install` installs "ll the software packages needed by the new Rails app. These software packages are called gems and they are listed in the file Gemfile" (codeacademy: Ruby on Rails)

---

<h3> 'rails server' Command </h3>

`rails server` starts "the Rails development server so that we [can] preview the app in the browser" (codeacademy: Ruby on Rails). 

<h3> Other Commands </h3>

`rails generate controller <NAME> [action action] [options]` => This creates a controller (+ optional actions)

`rails s -p 4001` => this command starts a Rails server listening on port 4001. After running this, *then* you can see your app in the browser because it will start taking requests.

`rails generate model <NAME>` => <br>
The rails generate model command created a new model named Message. In doing so, Rails created two files:

    a model file in app/models/message.rb. The model represents a table in the database.
    a migration file in db/migrate/. Migrations are a way to update the database.


---
