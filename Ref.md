With the ref variable you can update values based on the input of the user.

We create a new file Register.vue in the folder pages with the following code:

    <template>
    <h1>{{ count }}</h1>
      <input type = "number" v-model ="count">
    </template>

    <script>
    import {ref} from 'vue';
     export default {
      name: "Register",
      setup() {
        const count = ref(0);

        return {
          count
        }
      }
    }
    </script>

{{ variable-value }} is called like this
The ref variable will listen to the changes and updates automatically the variable value.