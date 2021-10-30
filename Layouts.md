Set up the layout file (app/views/layouts/application.html.erb):

The layout file lets you build a base view that contains all the common elements of your site, such as CSS files, the header, and the footer. The <%= yield %&> defines the portion of the layout that child templates (like home.html.erb and about.html.erb) can fill in.