Create a folder **orders** with a file **Orders.vue**, add it to the router (and import it):

    {path: '/orders', component: Orders},

And add it to the menu:

    <li class="nav-item">
      <router-link to="/orders" active-class="active" class="nav-link">
        Orders
      </router-link>
    </li>

We copy the table from the products and adjust it in **Orders.vue**. In this situation, because we want to be able to see not only the order details but also the order items, we need a second row with a second table. We can do this by inserting a second template after the header. We can put the second table in this template and repeat it for every order. We also add a button to the first row with which we can make the second row visible:

    <div class="table-responsive">
        <table class="table table-sm">
          <thead>
          <tr>
            <th>#</th>
            <th>Name</th>
            <th>Email</th>
            <th>Total</th>
            <th>Action</th>
          </tr>
          </thead>
          <tbody>
          <template v-for="order in orders" :key="order.id">
            <tr>
              <td>{{ order.id }}</td>
              <td>{{ order.name }}</td>
              <td>{{ order.email }}</td>
              <td>{{ order.total }}</td>
              <td>
                <div class="btn-group mr-2">
                  <a href="javascript:void(0)" class="btn btn-sm btn-outline-secondary"
                     @click="select(order.id)"
                  >View</a>
                </div>
              </td>
            </tr>
            <tr>
              <td colspan="5">
                <div class="overflow-hidden" :class="selected === order.id ? 'show' : 'hide'">
                  <table class="table table-sm">
                    <thead>
                    <tr>
                      <th>#</th>
                      <th>Product Title</th>
                      <th>Quantity</th>
                      <th>Price</th>
                    </tr>
                    </thead>
                    <tbody>
                    <tr v-for="item in order.order_items" :key="item.id">
                      <td>{{ item.id }}</td>
                      <td>{{ item.product_title }}</td>
                      <td>{{ item.quantity }}</td>
                      <td>{{ item.price }}</td>
                    </tr>
                    </tbody>
                  </table>
                </div>
              </td>
            </tr>
           </template>
          </tbody>
        </table>
      </div>

      <Paginator :last-page="lastPage" @page-changed="load($event)"/>
    </template>

We add the setup function in the script part:

    <script lang="ts">
    import {ref, onMounted} from 'vue';
    import axios from 'axios';
    import Paginator from "@/components/Paginator.vue";

    export default {
      name: "Orders",
      components: {Paginator},
      setup() {
        const orders = ref([]);
        const lastPage = ref(0);
        const selected = ref(0);

        const load = async (page = 1) => {
          const {data} = await axios.get(`orders?page=${page}`);

          orders.value = data.data;
          lastPage.value = data.meta.last_page;
        };

        onMounted(load);

        const select = (id: number) => selected.value = selected.value !== id ? id : 0;

        const exportCSV = async () => {
          const {data} = await axios.post('export', {}, {responseType: 'blob'});
          const blob = new Blob([data], {type: 'text/csv'});
          const link = document.createElement('a');
          link.href = window.URL.createObjectURL(data);
          link.download = 'orders.csv';
          link.click();
        }

        return {
          orders,
          lastPage,
          selected,
          load,
          select,
          exportCSV
        }
      }
    }
    </script>

In order to add animation when the user clicks the view button to see the order items we add a custom css part:

    <style scoped>
    .show {
      max-height: 150px;
      transition: max-height 1000ms ease-in;
    }

    .hide {
      max-height: 0;
      transition: max-height 1000ms ease-out;
    }
    </style>

