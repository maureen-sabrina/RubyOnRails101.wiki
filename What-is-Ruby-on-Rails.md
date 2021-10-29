Ruby is the language, Rails is a web framework for Ruby

(Heroku is part of Ruby?)

Rails uses the MVC (Model View Controller) model.

<h3> Request-Response Cycle </h3> 

Source: [code academy](https://www.codecademy.com/articles/request-response-cycle-static)

![image](https://user-images.githubusercontent.com/70911419/139473411-71e3f9b2-8e3b-4217-a7fc-b640f19933bf.png)


1. A user opens his browser, types in a URL, and presses Enter.
2. When a user presses Enter, the browser makes a request for that URL.
3. The request hits the Rails router (config/routes.rb). The router maps the URL to the correct controller and action to handle the request.
4. The action receives the request and passes it on to the view.
5. The view renders the page as HTML.
6. The controller sends the HTML back to the browser. The page loads and the user sees it.
