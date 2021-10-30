Three main components of a static rails application: a controller, route, and a view. 

1. Router takes the browser request (what comes after the site, ie: `http://localhost:8000/welcome` is making the request `welcome`) and directs it to a controller and the desired action/function in that controller. Example:

--> Browser makes request `http://localhost:8000/welcome` to the application <br>
--> the router, found in `config/routes.rb`, takes the request `welcome` and matches it to a specific route:
```
get 'welcome' => 'pages#home'
```
This route in the router says that if there is a request for `welcome` from the browser, redirect to the `PagesController`'s action/function called `home`
<br>

2. The controller (in this example the `PagesController`) then calls the action/function specified by the router, which in our example is `home`.
3. The matching view, called `home.html.erb` and found in `app/views/pages/home.html.erb` is then displayed on the page

IMPORTANT NOTE:
<br> This creates a STATIC Rails page, that is, one that has html that cannot be updated with variables like a javascript file