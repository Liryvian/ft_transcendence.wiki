We create another folder Roles with a vue component Roles.vue. And add it to the router/index.ts with (and import the component):

{path: '/roles', component: Roles},

We also add it to the menu:

    <li class="nav-item">
      <router-link to="/roles" active-class="active" class="nav-link">
        Roles
      </router-link>
    </li>

In the file Roles.vue we add this code:

    <template>
      <div class="table-responsive">
        <table class="table table-striped table-sm">
          <thead>
          <tr>
            <th>#</th>
            <th>Name</th>
            <th>Action</th>
          </tr>
          </thead>
          <tbody>
          <tr v-for="role in roles" :key="role.id">
            <td>{{ role.id }}</td>
            <td>{{ role.name }}</td>
            <td>
              <div class="btn-group mr-2">
                <router-link :to="`/roles/${role.id}/edit`" class="btn btn-sm btn-outline-secondary">Edit</router-link>
                <a href="javascript:void(0)" class="btn btn-sm btn-outline-secondary" @click="del(role.id)">Delete</a>
              </div>
            </td>
          </tr>
          </tbody>
        </table>
      </div>
    </template>

    <script lang="ts">
    import {ref, onMounted} from 'vue';
    import axios from 'axios';
    import {Role} from "@/models/role";

    export default {
      name: "Roles",
      setup() {
        const roles = ref([]);

        onMounted(async () => {
          const {data} = await axios.get('roles');

          roles.value = data;
        });

        const del = async (id: number) => {
          if (confirm('Are you sure?')) {
            await axios.delete(`roles/${id}`);

            roles.value = roles.value.filter((r: Role) => r.id !== id);
          }
        }

        return {
          roles,
          del
        }
      }
    }
    </script>

In order to make this code work we have to add another file in the folder models: **role.ts**

    export class Role {
        constructor(
            public id: number = 0,
            public name: string = ''
        ) {
        }
    }

And change the file models/user.ts:

import {Role} from "@/models/role";

    export class User {
        constructor(
            public id: number = 0,
            public first_name: string = '',
            public last_name: string = '',
            public email: string = '',
            public role: Role = new Role()
        ) {
        }
    }

