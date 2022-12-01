Create a folder products with a file Products.vue
Add it to the router (import it as well) with:{path: '/products', component: Products},
Add it to the menu:

        <li class="nav-item">
          <router-link to="/products" active-class="active" class="nav-link">
            Products
          </router-link>
        </li>

Copy the same table as in the Roles and adjust it:

    <div class="pt-3 pb-2 mb-3 border-bottom">
      <router-link to="/products/create" class="btn btn-sm btn-outline-secondary">Add</router-link>
    </div>

    <div class="table-responsive">
      <table class="table table-striped table-sm">
        <thead>
      <tr>
          <th>#</th>
          <th>Image</th>
          <th>Title</th>
          <th>Description</th>
          <th>Price</th>
          <th>Action</th>
        </tr>
        </thead>
        <tbody>
        <tr v-for="product in products" :key="product.id">
          <td>{{ product.id }}</td>
          <td><img :src="product.image" width="50"/></td>
          <td>{{ product.title }}</td>
          <td>{{ product.description }}</td>
          <td>{{ product.price }}</td>
          <td>
            <div class="btn-group mr-2">
              <router-link :to="`/products/${product.id}/edit`" class="btn btn-sm btn-outline-secondary">Edit
              </router-link>
              <a href="javascript:void(0)" class="btn btn-sm btn-outline-secondary" @click="del(product.id)">Delete</a>
            </div>
          </td>
        </tr>
        </tbody>
      </table>
    </div>

Add the following script to Products.vue:

    <script lang="ts">
    import {onMounted, ref} from 'vue';
    import axios from 'axios';
    import {Product} from "@/models/product";

    export default {
      name: "Products",
      setup() {
        const products = ref([]);
        const page = ref(1);
        const lastPage = ref(0);

        const load = async () => {
          const {data} = await axios.get(`products?page=${page.value}`);

          products.value = data.data;
          lastPage.value = data.meta.last_page;
        };

        onMounted(load);

        watch(page, load);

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

        const del = async (id: number) => {
          if (confirm('Are you sure?')) {
            await axios.delete(`products/${id}`);

            products.value = products.value.filter((p: any) => p.id !== id);
          }
        }

        return {
          products,
          del,
          next,
          prev
        }
      }
    }
    </script>

And finally we create a model **product.ts**

    export class Product {
        constructor(
            id: number,
            title: string,
            description: string,
            image: string,
            price: number
         ) {
        }
    }

## Paginator component
