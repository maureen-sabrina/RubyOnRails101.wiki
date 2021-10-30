So far we’ve built a Rails app containing a static page. To do this, we used a controller, a route, and a view. The request/response cycle summarizes how these three parts work together.

However, a Rails app with static pages looks the same for all users. How can we create apps that save information? We do this with a database. Here’s how a database fits into the request-response cycle. Check out the diagram in the browser

![image](https://user-images.githubusercontent.com/70911419/139541867-58030d90-30ce-4321-9edd-4cd1da2f40a2.png)

1. When you type `http://localhost:8000/welcome`, the browser makes a request for the URL /welcome.
1. The request hits the Rails router.
1. The router maps the URL to a controller action to handle the request.
1. The controller action recieves the request, and asks the model to fetch data from the database.
1. The model returns data to the controller action.
1. The controller action passes the data on to the view.
1. The view renders the page as HTML.
1. The controller sends the HTML back to the browser.
