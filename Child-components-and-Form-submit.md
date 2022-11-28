When creating the Register page we run into the situation where we don't need the menu component. So the menu component should be something that is optional. To do that we create a wrapper component.

We remove the fixed menu from the App.vue file and replace it with the <router-view />. 
After that we paste the menu into a new **Wrapper.vue** file and import the Nav and Menu component into the Wrapper. 
Finally we create an empty path in the **router/index.ts** file for the Wrapper component (don't forget to import the wrapper) and add children to it: the Dashboard and Users component.

Note: in order to avoid an error message we add this rule to the .eslintrc.js file:<br />
`"@typescript-eslint/camelcase": "off"`

    const routes: Array<RouteRecordRaw> = [
      {path: '/register', component: Register},
      {
        path: '',
        component: Wrapper,
        children: [
          {path: '', component: Dashboard},
          {path: '/users', component: Users},
        ]
      }
    ]

## Submit the register form
Now we are ready to submit the register form. Therefore we change the code of the file **Register.vue**.
In the form tag we add the submit function. In every field the v-model to attach the value to. In the setup we create a submit function that writes the values of the field in the console. And finally we return all the values.

    <template>
      <main class="form-signin w-100 m-auto">
        <form @submit.prevent="submit">
          <h1 class="h3 mb-3 fw-normal">Please register</h1>
            <input v-model="firstName" class="form-control" placeholder="First name">
            <input v-model="lastName" class="form-control" placeholder="Last name">
            <input v-model="email" type="email" class="form-control" placeholder="name@example.com">
            <input v-model="password" type="password" class="form-control" placeholder="Password">
            <input v-model="passwordConfirm" type="password" class="form-control" placeholder="Password confirm">
          <button class="w-100 btn btn-lg btn-primary" type="submit">Submit</button>
        </form>
      </main>
    </template>

    <script lang = "ts">
    import {ref} from 'vue';

     export default {
       // eslint-disable-next-line vue/multi-word-component-names
      name: "Register",
      setup() {
        const firstName = ref('');
        const lastName = ref('');
        const email = ref('');
        const password = ref('');
        const passwordConfirm = ref('');

        const submit = () => {
          console.log({
            first_name: firstName.value,
            last_name: lastName.value,
            email: email.value,
            password: password.value,
            password_confirm: passwordConfirm.value
          })
        }

        return {
          firstName,
          lastName,
          email,
          password,
          passwordConfirm,
          submit
        }
      }
    }
    </script>

## Register the user on the server
Now we want to send this data to the server to register the user. Therefore we install another package:<br />
`npm i axios @types/axios`

We import it into the **Register.vue**: `import axios from 'axios';`

And we change the setup to post (with axios) the input to the server. Finally we console.log the data after the post is done.

    setup() {
        const firstName = ref('');
        const lastName = ref('');
        const email = ref('');
        const password = ref('');
        const passwordConfirm = ref('');

        const submit = async () => {
          const {data} = await axios.post('http://localhost:8000/api/register', {
            first_name: firstName.value,
            last_name: lastName.value,
            email: email.value,
            password: password.value,
            password_confirm: passwordConfirm.value
          });

          console.log(data);
        }

## Redirecting to login component
We create a new Login component (under pages) and add it to **router/index.ts**

We change the code in Register.vue to redirect to the login page:

    export default {
      // eslint-disable-next-line vue/multi-word-component-names
      name: "Register",
      setup() {
        const firstName = ref('');
        const lastName = ref('');
        const email = ref('');
        const password = ref('');
        const passwordConfirm = ref('');
        const router = useRouter();

        const submit = async () => {
          await axios.post('http://localhost:8000/api/register', {
            first_name: firstName.value,
            last_name: lastName.value,
            email: email.value,
            password: password.value,
            password_confirm: passwordConfirm.value
          });

          await router.push('./login');
       }

And we import the useRouter for this: <br />

`import {useRouter} from "vue-router";`

## Reactive, a way to group input of a form
In the file Login.vue we copy the fields 'email and password from Register.vue and also the style. 

In the setup of the export, instead of attaching each input value separate we can use reactive to group the data. in order to do so we have to import reactive: <br />

`import {reactive} from 'vue';`

    export default {
      // eslint-disable-next-line vue/multi-word-component-names
      name: "Login",
      setup() {
        const form = reactive({
          email: '',
          password: ''
        });

        const submit = () => {
          console.log({
            email: form.email,
            password: form.password
          })
        }

        return {
          form,
          submit
        }
      }

And we change the v-model in the field: <input v-model="form.email" type="email" class="form-control" placeholder="name@example.com">
 
## Login
In order to login we need to post the data (email and password) to the api of the login on the backend.
We change the code in Login.vue:

    setup() {
       const form = reactive({
         email: '',
         password: ''
       });
       const router = useRouter();

       const submit = async () => {
         await axios.post('login', {
           email: form.email,
           password: form.password
         });

         await router.push('/')
       }

       return {
         form,
         submit
       }

Don't forget to import axios and the router:<br />
`import axios from "axios";`<br />
`import {useRouter} from "vue-router";`

To know if a user has access to most pages, after login a cookie is set and this is checked. Therefore in the main.ts the withCredentials is set to true (don't forget to import axios):

axios.defaults.withCredentials = true;

Also a baseURL is set to keep the redirection links short in all other files:

axios.defaults.baseURL = 'http://localhost:8000/api';


