We don't want all the HTML in one page, therefore we are going to split it into components.
Create a folder **components** and a file called Nav.vue

Each vue component has a template, script and style.

To use a component we need to add is to the App.vue in a script (the @in the code means a reference to the src folder. We don't need the extension .vue because it automatically knows it's a view component):

    <script>
    import Nav from "@/components/Nav";

    export default {
      components: {Nav}
    }
    </script>

And a tag at the position in the HTML where we need it:

    <Nav />

In Vue 3 we don't have to wrap every component in a div (like in vue 2). It automatically does this.

**Menu component**
We do the same for the menu:

    <script>
    import Nav from "@/components/Nav";
    import Menu from "@/components/Menu";

    export default {
      components: {
        Nav,
        Menu
      },
    }
    </script>
