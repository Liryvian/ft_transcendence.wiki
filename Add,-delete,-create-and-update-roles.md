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

## Create roles
Within the folder roles we create a file RoleCreate.vue and add it to the router (import it as well):

{path: '/roles/create', component: RoleCreate},

In the file Roles.vue paste the same Add button button as in Users.vue and change it to roles:

  <div class="pt-3 pb-2 mb-3 border-bottom">
    <router-link to="/roles/create" class="btn btn-sm btn-outline-secondary">Add</router-link>
  </div>

In the RoleCreate file we add the following form:

    <template>
      <form @submit.prevent="submit">
        <div class="mb-3 mt-3 row">
          <label class="col-sm-2 col-form-label">Name</label>
          <div class="col-sm-10">
            <input v-model="formData.name" class="form-control" name="name">
          </div>
       </div>

        <div class="mb-3 row">
          <label class="col-sm-2 col-form-label">Permissions</label>
          <div class="col-sm-10">
            <div class="form-check form-check-inline col-3" v-for="permission in permissionList" :key="permission.id">
              <input class="form-check-input" type="checkbox" :value="permission.id"
                      @change="select(permission.id, $event.target.checked)">
              <label class="form-check-label">{{ permission.name }}</label>
            </div>
          </div>
        </div>

        <button class="btn btn-outline-secondary">Save</button>
      </form>
    </template>

And we add the following script:

    <script lang="ts">
    import {onMounted, reactive, ref} from 'vue';
    import axios from 'axios';
    import {useRouter} from "vue-router";

    export default {
      name: "RoleCreate",
      setup() {
        const {push} = useRouter();

        const formData = reactive({
          name: '',
          permissions: [] as number[]
        });
        const permissionList = ref([]);

        onMounted(async () => {
           const {data} = await axios.get('permissions');

          permissionList.value = data;
        });

        const select = (id: number, checked: boolean) => {
          if (checked) {
            formData.permissions = [...formData.permissions, id];
            return;
          }

          formData.permissions = formData.permissions.filter(p => p !== id);
        }

        const submit = async () => {
          await axios.post('roles', formData);

          await push('/roles');
        }

        return {
          formData,
          permissionList,
          select,
          submit
        }
      }
    }
    </script>

## Update roles
We duplicate the RoleCreate file and call it RoleEdit.vue and add it to the router (import it):

    {path: '/roles/:id/edit', component: RoleEdit},

<template>
  <form @submit.prevent="submit">
    <div class="mb-3 mt-3 row">
      <label class="col-sm-2 col-form-label">Name</label>
      <div class="col-sm-10">
        <input v-model="formData.name" class="form-control" name="name">
      </div>
    </div>

    <div class="mb-3 row">
      <label class="col-sm-2 col-form-label">Permissions</label>
      <div class="col-sm-10">
        <div class="form-check form-check-inline col-3" v-for="permission in permissionList" :key="permission.id">
          <input class="form-check-input" type="checkbox" :value="permission.id"
                 :checked="checked(permission.id)"
                 @change="select(permission.id, $event.target.checked)">
          <label class="form-check-label">{{ permission.name }}</label>
        </div>
      </div>
    </div>

    <button class="btn btn-outline-secondary">Save</button>
  </form>
</template>


In the script we get the current values by useRoute():

      const {params} = useRoute();

And in the onMounted we add:

      const response = await axios.get(`roles/${params.id}`);

      formData.name = response.data.name;
      formData.permissions = response.data.permissions.map((p: Permission) => p.id);

We create a checked functions to prefill the permissions (don't forget to return it):

      const checked = (id: number) => formData.permissions.some(p => p === id)

In the HTML template we add the following code to check the permissions:

    <input class="form-check-input" type="checkbox" :value="permission.id"
                 :checked="checked(permission.id)"
                 @change="select(permission.id, $event.target.checked)">
    <label class="form-check-label">{{ permission.name }}</label>

To make this work we create a model **permission.ts** (don't forget to import it).

    export class Permission {
        constructor(
            public id: number,
            public name: string
        ) {
        }
    }

And finally we change the submit to a put request:

    const submit = async () => {
      await axios.put(`roles/${params.id}`, formData);

      await push('/roles');
    }




