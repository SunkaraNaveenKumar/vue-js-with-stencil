<script>
import { RouterLink, RouterView } from "vue-router";
import HelloWorld from "./components/HelloWorld.vue";
import Child1 from "./components/Child1.vue";
export default {
  name: "App",
  components: {
    "child-com": Child1,
  },
  data() {
    return {
      obj: { name: "naveen" },
      name: "vishnu",
    };
  },
  updated() {
    console.log("obj in parent ", this.obj);
  },
  methods: {
    handleClick(val) {
      console.log("clicked");
    },
    handleParentClick() {
      this.obj.name = "nav";
    },
  },
};
</script>

<template>
  <!-- <button>Click</button> -->
  <div class="main">
    <p>my Name at parent {{ name }}</p>
    <p>name at parent:{{ obj?.name }}</p>
    <child-com
      :obj="obj"
      :handleChildClick="handleParentClick"
      :my-Name="name"
    ></child-com>
  </div>
</template>

<style scoped>
header {
  line-height: 1.5;
  max-height: 100vh;
}
.main {
  display: flex;
  flex-direction: column;
  gap: 40px;
}
.logo {
  display: block;
  margin: 0 auto 2rem;
}

nav {
  width: 100%;
  font-size: 12px;
  text-align: center;
  margin-top: 2rem;
}

nav a.router-link-exact-active {
  color: var(--color-text);
}

nav a.router-link-exact-active:hover {
  background-color: transparent;
}

nav a {
  display: inline-block;
  padding: 0 1rem;
  border-left: 1px solid var(--color-border);
}

nav a:first-of-type {
  border: 0;
}

@media (min-width: 1024px) {
  header {
    display: flex;
    place-items: center;
    padding-right: calc(var(--section-gap) / 2);
  }

  .logo {
    margin: 0 2rem 0 0;
  }

  header .wrapper {
    display: flex;
    place-items: flex-start;
    flex-wrap: wrap;
  }

  nav {
    text-align: left;
    margin-left: -1rem;
    font-size: 1rem;

    padding: 1rem 0;
    margin-top: 1rem;
  }
}
</style>
