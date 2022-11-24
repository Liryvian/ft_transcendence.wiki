Install VueJS with the following command:

`npm install -g @vue/cli`

Create the vue project with

`vue create vue-admin`

* Choose `manually select features`
* Check the following features: Babel, Typescript, Router, Vuex, Linter
* Choose version 3 of Vue
* Class style component syntax - No
* Use Babel - Yes
* History mode - Yes
* Linter - Basic
* Additional Lint features - Lint on save
* Placing config Babel - dedicated config file
* Preset - No

Now you can enter the vue-admin folder (cd vue-admin) and start the server with:

`npm run serve`

The localhost will run on port 8080:

App running at:
  - Local:   http://localhost:8080/ 
  - Network: http://10.10.3.24:8080/

## Template
Copy the css link from getbootstrap.com: 

<link href="https://cdn.jsdelivr.net/npm/bootstrap@5.2.3/dist/css/bootstrap.min.css" rel="stylesheet" integrity="sha384-rbsA2VBKQhggwzxH7pPCaAqO46MgnOM80zW1RWuH61DGLwZJEdK2Kadq2F9CUG65" crossorigin="anonymous">
<script src="https://cdn.jsdelivr.net/npm/bootstrap@5.2.3/dist/js/bootstrap.bundle.min.js" integrity="sha384-kenU1KFdBIe4zVF0s0G1M5b4hcpxyD9F7jL+jjXkk+Q2h455rYXK/7HAuoJl+0I4" crossorigin="anonymous"></script>

And paste it in the file vue-admin/public/index.html under the <title>.

Then go to the examples and select the Dashboard, go the the source code via the link View Page Source (right mouse click on the page). And copy the code from the header in the App.vue file between the tags template (remove what's in there now). Als remove the style items.

In the vue files remove the following folders: views, components, assets (because he creates everything from scratch). Remove the path code in the router/index.ts

In the App.vue, we remove alle the table rows except the first, we delete the div with buttons under the main tag, we delete the second ul (list), and every list item except the first one from the first list.

To add the css we go to the Dashboard example and click on the dashboard.css link. Copy all the code and paste it between the style tags in App.vue.







