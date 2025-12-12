<template>
  <div>
    <p>Hello I am jokes</p>
    <button v-on:click="addJoke">Add New Joke</button>
    <h1>Jokes</h1>

    <table>
      <thead>
        <tr>
          <th>Set up</th>

          <th>Punch Line</th>

          <th>Actions</th>
        </tr>
      </thead>

      <tbody>
        <tr v-for="(joke,index) in jokes">
          <td>
                <p v-if="!editing">{{joke.setup}}</p>
                <input v-if="editing" v-model="setupi" value=""/> 
          </td>

          <td>
             <p>{{joke.punchline}}</p>
              <input v-if="editing" v-model="punchlinei" value=""/>
          </td>

          <td>
            <button v-if="!editing" v-on:click="editJoke(index)">Edit</button>

            <button v-if="editing" v-on:click="saveJoke(index)">Save</button>
             <button v-if="editing" v-on:click="cancelJoke(index)">Cancel</button>
            <button v-on:click="deleteJoke(index)">Delete</button>
          </td>
        </tr>
      </tbody>
    </table>
  </div>
</template>

<script>
export default {
  data() {
    return {
      msg: "Welcome to Your Vue.js App",
      jokes: [],
      editing: false,
      setupi:'',
      punchlinei:'',
      
    };
  },
  components: {},
  methods: {
    addJoke() {
      this.$http
        .get("https://official-joke-api.appspot.com/random_joke")
        .then(function (data) {
          this.jokes.push(data.body);
        });
    },
    editJoke(index) {
      this.editing=true;
    },
    saveJoke(index){  
       this.editing=false;
       this.jokes[index].punchline=punchlinei;
       this.jokes[index].setup= setupi;
     
    }
  },
};
</script>

<style></style>
