When creating the Register page we run into the situation where we don't need the menu component. So the menu component should be something that is optional. To do that we create a wrapper component.

We remove the fixed menu from the App.vue file and replace it with the <router-view />. 
After that we paste the menu into a new **Wrapper.vue** file and import the Nav and Menu component into the Wrapper. 
Finally we create an empty path in the **router/index.ts** file for the Wrapper component (don't forget to import the wrapper) and add children to it: the Dashboard and Users component.


Now we are ready to submit the register form.