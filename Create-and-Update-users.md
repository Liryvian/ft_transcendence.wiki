In order to be able to create users we add a button on the top of the users overview:

    <div class="pt-3 pb-2 mb-3 border-bottom">
      <router-link to="/users/create" class="btn btn-sm btn-outline-secondary">Add</router-link>
    </div>

We create a new page in de folder users: UserCreate.vue and we add the path to the children of the Wrapper in the router/index.ts (don't forget to also import it):

    {path: '/users/create', component: UserCreate},

Now we create a form in the UserCreate file:

    <template>
      <form @submit.prevent="submit">
        <div class="mb-3">
          <label>First Name</label>
          <input v-model="data.first_name" class="form-control" name="first_name">
        </div>
        <div class="mb-3">
          <label>Last Name</label>
          <input v-model="data.last_name" class="form-control" name="last_name">
        </div>
        <div class="mb-3">
          <label>Email</label>
          <input v-model="data.email" class="form-control" name="email">
        </div>
        <div class="mb-3">
          <label>Role</label>
          <select v-model="data.role_id" name="role_id" class="form-control">
            <option v-for="role of roles" :key="role.id" :value="role.id">
              {{ role.name }}
            </option>
          </select>
        </div>

        <button class="btn btn-outline-secondary">Save</button>
      </form>
    </template>

And we make this form work. The roles have to be imported in order to be shown as options (see onMounted). The ref is used in this case because the roles are not related to the user:

    <script lang="ts">
    import {reactive, ref, onMounted} from "vue";
    import axios from 'axios';
    import {useRouter} from "vue-router";

    export default {
      name: "UserCreate",
      setup() {
        const data = reactive({
          first_name: '',
          last_name: '',
          email: '',
          role_id: ''
        });
        const roles = ref([]);
        const router = useRouter();

        onMounted(async () => {
          const {data} = await axios.get('roles');

         roles.value = data;
        });

        const submit = async () => {
          await axios.post('users', data);

          await router.push('/users');
        }

        return {
          data,
          roles,
          submit
        }
      }
    }
    </script>

After submitting the form we want to return to the users overview. We can do that by using the router and a redirection:

    const router = useRouter();

    await router.push('/users');

## Update users
Updating users is almost the same as creating users. Copy the UserCreate.vue and rename it to UserEdit.vue and we add the path to the children of the Wrapper in the router/index.ts (don't forget to also import it):

    {path: '/users/:id/edit', component: UserEdit},

In Users.vue add an edit button next to the delete button:

    <div class="btn-group mr-2">
       <router-link :to="`/users/${user.id}/edit`" class="btn btn-sm btn-outline-secondary">Edit</router-link>
       <a href="javascript:void(0)" class="btn btn-sm btn-outline-secondary" @click="del(user.id)">Delete</a>
    </div>

In the UserEdit.vue we need to get the query params to edit it. Therefore we add the route. The code will be:

    <script lang="ts">
    import {reactive, ref, onMounted} from "vue";
    import axios from 'axios';
    import {useRoute, useRouter} from "vue-router";

    export default {
      name: "UserEdit",
      setup() {
        const data = reactive({
          first_name: '',
          last_name: '',
          email: '',
          role_id: ''
        });
        const roles = ref([]);
        const router = useRouter();
        const route = useRoute();

        onMounted(async () => {
          const rolesResponse = await axios.get('roles');
  
          roles.value = rolesResponse.data;

          const response = await axios.get(`users/${route.params.id}`);

          data.first_name = response.data.first_name;
          data.last_name = response.data.last_name;
          data.email = response.data.email;
          data.role_id = response.data.role.id;
        });

        const submit = async () => {
          await axios.put(`users/${route.params.id}`, data);

          await router.push('/users');
        }

        return {
          data,
          roles,
          submit
        }
      }
    }
    </script>
