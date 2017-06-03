Project is structured so that **MVC( model-view-controller)** architectural pattern. Here is the description of the directories and their contents
* **lib** - Contains all the core functions for the app
* **models** - contains database schema (used by mongoose)
* **views** - contains the views that can be rendered by a template engine      
        1.**templates** - sub-directory in views. Contains all the partials that are included in views like header, footer etc., 
* **controllers** - Contains the files that update the views and when model changes and vice versa
* **dist** - contains files from other sources like bootstrap, jquery etc .,
* **public** - contains all the static filed like images, stylesheets, javascript files
* **routes** - contains the express routes. All routes must be defined here.