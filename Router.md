We create a new folder 'pages' with the files Dashboard.vue and Users.vue.

To access the Dashboard dynamically via the url we use the router. Therefore we don't put the component itself in the App.vue but the tag <router-view /> The router-view tag will render each component based on the url.

In the file router/index.ts we add some paths.

    const routes: Array<RouteRecordRaw> = [
      {path: '', component: Dashboard},
      {path: '/users', component: Users},
    ]

In the Menu.vue we add a new menu-item 'Users'. We change the <a link> to <router-link>, because a normal link will refresh the page, which we don't want.

    <li class="nav-item">
      <router-link to="/users" active-class="active" class="nav-link" href="#">
         <span data-feather="home" class="align-text-bottom"></span>
          Users
      </router-link>
    </li>

We add a new class to the link: active-class to enable the menu to show which page is active.