Create a folder **products** with a file **Products.vue**
Add it to the router (import it as well) with: {path: '/products', component: Products},
Add it to the menu:

        <li class="nav-item">
          <router-link to="/products" active-class="active" class="nav-link">
            Products
          </router-link>
        </li>

Copy the same table as in the Roles and adjust it:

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

Add the following script to **Products.vue**:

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
Now we have the issue that we copy the same code for pagination in every overview. It would be more efficient to create a Paginator component. For this we create **components/Paginator.vue** Inside this component we add the HTML for the navigation:

    <template>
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
    </template>

And cut it from all overview pages.

And we add the previous and next functions, which we also cut from the overview pages. We add emits to check if the page is changed. Then we add context to the setup to emit events, which we eventually do in the watch function.

    <script lang="ts">
    import {ref, watch, SetupContext} from "vue";

    export default {
      name: "Paginator",
      emits: ['page-changed'],
      props: {
        lastPage: Number
      },
      setup(props: { lastPage: number }, context: SetupContext) {
        const page = ref(1);

        watch(page, () => {
          context.emit('page-changed', page.value);
        });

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
        return {
          next,
          prev
        }
      }
    }
    </script>

We also change some code in the Products.vue:

    import Paginator from "@/components/Paginator.vue";

    export default {
      name: "Products",
      components: {Paginator},
      setup() {
        const products = ref<Product[]>([]);
        const lastPage = ref(0);

        const load = async (page = 1) => {
          const {data} = await axios.get(`products?page=${page}`);

          products.value = data.data;
          lastPage.value = data.meta.last_page;
        };

We remove the next and prev from the return and add the lastPage and load. And in the HTML we add the paginator:

    <Paginator :last-page="lastPage" @page-changed="load($event)"/>

We can now do the same for the users.

## Create products
We create the file **products/ProductCreate.vue** And we add it to the router (and import it):

    {path: '/products/create', component: ProductCreate},

We add the Add button on top of the HTML of Products.vue:

    <div class="pt-3 pb-2 mb-3 border-bottom">
      <router-link to="/products/create" class="btn btn-sm btn-outline-secondary">Add</router-link>
    </div>

We add this form to ProductCreate.vue:

    <template>
      <form @submit.prevent="submit">
        <div class="mb-3">
          <label>Title</label>
          <input v-model="data.title" class="form-control" name="title">
        </div>
        <div class="mb-3">
          <label>Description</label>
          <textarea v-model="data.description" class="form-control" name="description"></textarea>
        </div>
        <div class="mb-3">
          <label>Image</label>
          <div class="input-group">
            <input v-model="data.image" class="form-control" name="image">
          </div>
        </div>
        <div class="mb-3">
          <label>Price</label>
          <input v-model="data.price" type="number" class="form-control" name="price">
        </div>
        <button class="btn btn-outline-secondary">Save</button>
      </form>
    </template>

And we add the following script:

    <script lang="ts">
    import {reactive} from 'vue';
    import axios from 'axios';
    import {useRouter} from "vue-router";

    export default {
      name: "ProductCreate",
      setup() {
        const router = useRouter();

        const data = reactive({
          title: '',
          description: '',
          image: '',
          price: ''
        });

        const submit = async () => {
          await axios.post('products', data);

          await router.push('/products');
        }

        return {
          data,
          submit
        }
      }
    }
    </script>

## Uploading images
In the previous version we had to paste a url to add an image. But we actually want to be able to upload it.

In the HTML of the ProductCreate.vue we change the image part into this and we add the component to the script part and import it there. In the ImageUpload part we add the url by the event that is returned from the ImageUpload component:

    <label>Image</label>
      <div class="input-group">
        <input v-model="data.image" class="form-control" name="image">
        <ImageUpload @uploaded="data.image = $event"/>
    </div>

We also create a new component **ImageUpload.vue**
In the HTML of this fill we put this:

    <template>
      <label class="btn btn-primary">
        Upload <input type="file" hidden @change="upload($event.target.files)">
      </label>
    </template>

In the script we add the following code:

    <script lang="ts">
    import axios from 'axios';
    import {SetupContext} from 'vue';

    export default {
      name: "ImageUpload",
      emits: ['uploaded'],
      setup(props: any, context: SetupContext) {
        const upload = async (files: FileList | null) => {
          if (files === null) return;

          const formData = new FormData();
          formData.append('image', files[0]);

          const {data} = await axios.post('upload', formData);

          context.emit('uploaded', data.url);
        }

        return {
          upload
        }
      }
    }
    </script>

We can't send an image like we send a string so we use formData for this, and with append we connect the image data to it.
Also we have be able to emit an event when a file is uploaded so we add that.

## Update products
Duplicate the file **ProductCreate.vue** and rename it to **ProductEdit.vue** and add it to the router (import it):

    {path: '/products/:id/edit', component: ProductEdit},

We need to prefill the data and therefore we change the script to this:

    <script lang="ts">
    import {reactive, onMounted} from 'vue';
    import axios from 'axios';
    import {useRoute, useRouter} from "vue-router";
    import ImageUpload from "@/components/ImageUpload.vue";

    export default {
      name: "ProductEdit",
      components: {ImageUpload},
      setup() {
        const router = useRouter();
        const route = useRoute();

        const data = reactive({
          title: '',
          description: '',
          image: '',
          price: ''
        });

        onMounted(async () => {
          const response = await axios.get(`products/${route.params.id}`);

          data.title = response.data.title;
          data.description = response.data.description;
          data.image = response.data.image;
          data.price = response.data.price;
        });

        const submit = async () => {
          await axios.put(`products/${route.params.id}`, data);

          await router.push('/products');
        }

        return {
          data,
          submit
        }
      }
    }
    </script>


