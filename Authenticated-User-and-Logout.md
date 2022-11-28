We have to get the authenticated user in the Wrapper.vue because it connects all admin end points.
In this file we need to call axios, but we have to wait until the html is rendered. For this the function onMounted exists.

In the Nav.vue file we change the code to show the users name if he is logged in:

    <template>
       <nav class="navbar navbar-dark sticky-top bg-dark flex-md-nowrap p-0 shadow">
         <a class="navbar-brand col-md-3 col-lg-2 mr-0 px-3" href="#">Company name</a>

        <nav class="my-2 my-md-0 mr-md-3">
          <router-link to="/profile" class="p-2 text-white text-decoration-none">{{ name }}</router-link>
          <router-link to="/login" class="p-2 text-white text-decoration-none" href="#">Sign out</router-link>
        </nav>
      </nav>
    </template>

    <script lang = "ts">
    import {onMounted, ref} from "vue";
    import axios from "axios";

    export default {
      // eslint-disable-next-line vue/multi-word-component-names
      name: "Nav",
      setup() {
        const name = ref('');

        onMounted(async () => {
          const {data} = await axios.get('user');

          name.value = data.first_name + ' ' + data.last_name;
        });

        return {
           name
        }
      }
    }
    </script>

## Logout
In order to log out we create a router-link from the Sign out label on the Nav.vue: <br />
<router-link to="/login" class="p-2 text-white text-decoration-none" @click="logout">Sign out</router-link>

And we add a logout function to the setup:

    const logout = async () => {
      await axios.post('logout');
    }

    return {
      name,
      logout,
    }

We have to make some changes to the Wrapper.vue too (import useRouter) to be sure that the user is redirected to the login page if he tries to reach another page without being logged in.:

    setup() {
        const router = useRouter();

        onMounted(async() => {
          try {
            const {data} = await axios.get('user');

            console.log(data);
           } catch (e) {
             await router.push('/login')
          }
        });
