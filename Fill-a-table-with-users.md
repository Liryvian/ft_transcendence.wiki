Because we are going to add a lot of functionality with regard to users we create a separate folder **users** in the folder pages, and place our Users.vue file in there. Don't forget to change to location of the import of Users in the router/index.ts.

We are going to get the users from the database by using an axios.get. Change the code in Users.vue to:

    <script lang="ts">
    import {onMounted, ref} from 'vue';
    import axios from 'axios';

    export default {
      name: "Users",
      setup() {
        const users = ref([]);
        };
        onMounted(async () => {
          const {data} = await axios.get('users');
          users.value = data.data;
          }
        }
        return {
          users,
        }
      }
    }
    </script>

And change the HTML in the template:

    <div class="table-responsive">
      <table class="table table-striped table-sm">
        <thead>
        <tr>
          <th>#</th>
          <th>Name</th>
          <th>Email</th>
          <th>Role</th>
          <th>Action</th>
        </tr>
        </thead>
        <tbody>
        <tr v-for="user in users" :key="user.id">
          <td>{{ user.id }}</td>
          <td>{{ user.first_name }} {{ user.last_name }}</td>
          <td>{{ user.email }}</td>
          <td>{{ user.role.name }}</td>
          <td></td>
        </tr>
        </tbody>
      </table>
    </div>

## Pagination
To add pagination to the table we add 2 buttons to the HTML

    <nav>
      <ul class="pagination">
        <li class="page-item">
          <a class="page-link" href="javascript:void(0)" @click="prev">Previous</a>
        </li>
        <li class="page-item">
          <a class="page-link" href="javascript:void(0)" @click="next">Next</a>
        </li>
      </ul>
    </nav>

In the script we add:

    export default {
      name: "Users",
      setup() {
        const users = ref([]);
        const page = ref(1);
        const lastPage = ref(0);

        const load = async (page = 1) => {
          const {data} = await axios.get(`users?page=${page.value}`);

          users.value = data.data;
          lastPage.value = data.meta.last_page;
        };

        onMounted(load);

        const next = async () => {
          if (page.value < lastPage.value) {
            page.value++;
            await load();
          }
        }

        const prev = async () => {
          if (page.value > 1) {
            page.value--;
            await load();
          }
         }
        return {
          next,
          prev
        }
      }
    }
    </script>

## Watch functionality
To avoid having to call the load function every time the page is changing you can use the watch functionality. You can watch for a certain change (in this case page) and automatically call a function when that happens.

Therefore import watch from vue and add the following code:

    watch(page, load);

Now we can remove the load function from next and prev:

    const next = () => {
      if (page.value < props.lastPage) {
        page.value++;
      }
    }

    const prev = () => {
      if (page.value > 1) {
        page.value--;
      }
    }

## Deleting users
In order to be able to delete users we add a delete button to the html

    <div class="btn-group mr-2">
       <router-link :to="`/users/${user.id}/edit`" class="btn btn-sm btn-outline-secondary">Edit</router-link>
       <a href="javascript:void(0)" class="btn btn-sm btn-outline-secondary" @click="del(user.id)">Delete</a>
    </div>

Then we create a function that we call del (not delete because that is a keyword):

    const del = async (id: number) => {
      if (confirm('Are you sure?')) {
        await axios.delete(`users/${id}`);

        users.value = users.value.filter((u: User) => u.id !== id);
      }
    }

Note: in the last line we filter from the original array the users that have not the deleted id.
And we return the del function as well.

To let this all work we have create a folder **models** with a file user.ts. In it we export the class User:

    export class User {
        constructor(
            public id: number,
            public first_name: string,
            public last_name: string,
            public email: string
        ) {
        }
    }

Don't forget to import it in the Users.vue