What happens when you visit http://localhost:8000 in the browser? Check out the diagram in the browser.

1. The browser makes a request for the URL http://localhost:8000.
1. The request hits the Rails router in `config/routes.rb`. The router recognizes the URL and sends the request to the controller.
1. The controller receives the request and processes it.
1. The controller passes the request to the view.
1. The view renders the page as HTML.
1. The controller sends the HTML back to the browser for you to see.

---

Methods in Rails controllers are also referred to as controller actions, so here we added the home action to the Pages controller

---

Sending requests/using routes:

Let there be a controller called `PagesController`. In the pages controller file (`pages_controller.rb`) write a function `home`:
```
   def home
   end
```

Now, in `config/routes.rb` write `get 'welcome' => 'pages#home'`. Now, when a user visits `http://localhost:8000/welcome`, the router will will use `get 'welcome' => 'pages#home'` to tell rails send the request to the Pages controller's `home` action/function.

---

The view, found in `app/views/pages/home.html.erb` is the html that will actually be shown after the request to the browser is made. 

---

Putting it all together

NOTICE: 
- Controller name: PagesController | View name: pages
- Controller action name: `home` | pages view html name: `home.html.erb`

1. So, the browser makes the request to the app by `http://localhost:8000/welcome`
2. The router processes the request. The request is specified by the end of the url, `/welcome`. So, the router looks for a line starting with `get 'welcome'`. It finds 

`get 'welcome' => 'pages#home'`

3. Because the router has an option for the request `welcome`, it follows the action after `=>` which tells Rails to send the request to the Page's controller's `home` action/function. This function is attached to a `pages` view called `home.html.erb` that contains the html that will populate the browser page. 

<h1> MODEL </h1>

![image](https://user-images.githubusercontent.com/70911419/139542333-36b8d59e-8493-434a-be3b-0ba739f32ec0.png)


    A model represents a table in the database.
    A migration is a way to update the database with a new table, or changes to an existing table.
    Rails provides seven standard controller actions for doing common things such as display and create data
    Data can be displayed in the view using ERB web templating.
    Data can be saved into the database using a web form.

