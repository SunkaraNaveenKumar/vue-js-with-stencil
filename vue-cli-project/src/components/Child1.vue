<template>
  <div>name at child{{ obj?.name }}</div>
  <!-- <p>{{ toggle }}</p>
  <p>{{ objChild.name }}</p> -->
  <p>my name inside child{{ myName }}</p>
  <button @click="handleChildClick">Click for reactivity</button>
  <button @click="changeState">Change State</button>
  <button @click="myName = 'Sunkara'">
    Change MyName directly in child comp
  </button>
</template>
<script>
export default {
  name: "child1",
  created() {
    console.log("created");
  },
  mounted() {
    console.log("mounted");
  },
  beforeCreate() {
    console.log("beforeCreate");
  },
  beforeMount() {
    console.log("beforeMount");
  },
  updated() {
    console.log("updated");
    console.log("myName in child", this.myName);
  },
  activated() {
    console.log("activated");
  },
  renderTriggered({ key, target, type }) {
    console.log("render triggered");
  },
  watch: {
    "obj.name"(newVal, oldVal) {
      console.log(newVal, oldVal);
    },
    deep: true,
  },
  data() {
    return {
      toggle: false,
      objChild: { name: "childNav" },
    };
  },
  props: ["obj", "handleChildClick", "myName"],
  methods: {
    changeState() {
      this.toggle = true;
      this.objChild.name = "navUSh";
    },
    // handleChildClick() {
    //   this.obj.name = "nav changed in only child";
    // },
  },
};
</script>
<style></style>
