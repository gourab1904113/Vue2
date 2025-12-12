<template>
  <div >
      <jokes></jokes>
  </div>
   
</template>

<script>

 import Jokes from './components/Jokes.vue';
export default {
  data () {
    return {
      msg: 'Welcome to Your Vue.js App'
    }
  },
  components:{
       'jokes': Jokes
  }
}
</script>

<style>

</style>
