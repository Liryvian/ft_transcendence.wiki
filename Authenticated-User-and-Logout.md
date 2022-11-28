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

