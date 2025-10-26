<template>
  <div class="container">
  <h2 class="text-center mt-5">To Do App</h2>

  <!--Input-->
  <div class="d-flex">
    <input  v-model="task" type="text" placeholder="Enter task" class="form-control">
    <button @click="submitTask" class="btn btn-warning rounded-0">SUBMIT</button>
  </div>
  <!-- Tabrlfor task-->
   <table class="table table-bordered mt-5">
  <thead>
    <tr>
      <th scope="col">Task</th>
      <th scope="col">Status</th>
      <th scope="col" class="text-center">assign</th>
      <th scope="col" class="text-center">delete</th>
    </tr>
  </thead>
  <tbody>
    <tr v-for="(tasks, index) in tasks" :key="index"> <!--v-for is to use for loop-->
      <td>
       <span :class="{'finished': tasks.status === 'finished'}">{{ tasks.name }}</span> 
      </td>
      <td style="width: 120px;">
        <span  @click="changeStatus(index)" class="pointer"
          :class="{'text-danger': tasks.status === 'to-do', 
            'text-warning': tasks.status === 'in-progress',
            'text-sucess': tasks.status === 'finished'
          }"
        >
          {{ firstCharUpper(tasks.status)}}
        </span>
      </td>
      <td>
        <div class="text-center" @click="editTask(index)">
          <span class="fa fa-pen"></span>
        </div>
      </td>
      <td>
        <div class="text-center" @click="deleteTask(index)">
          <span class="fa fa-trash"></span>
        </div>
      </td>
    </tr>
    
  </tbody>
  </table>
   </div>
</template>

<script>
export default {
  name: 'HelloWorld',
  props: {
    msg: String,
  },
  data(){
    return{
      task:'',
      editedTask: null,
      availableStatuses: ['to-do', 'in-progress', 'finished'],



     tasks: [

       {
        name: 'buy banana from the store.',
        status: 'to-do'
       },

       {
        name: 'go to the gym in the morning.',
        status: 'in-progress'
       }
     ]
    }
  },

  mounted() {
      if(typeof window !== 'undefined' && localStorage.tasks){
        this.tasks = JSON.parse(localStorage.tasks);
      }
  },

  watch: {
    tasks: {
      handler(newTasks){
              if(typeof window !== 'undefined'){
                localStorage.tasks = JSON.stringify(newTasks);
              }
      },
      deep: true
    }
  },
  
 
 
  methods: {
    submitTask(){
      if(this.task.length === 0) return;

      if(this.editedTask === null){
      this.tasks.push({
        name: this.task,
        status: 'to-do'
      })
    }else{
      this.tasks[this.editedTask].name = this.task;
      this.editedTask = null;
    }

      this.task = '';
    },

    deleteTask(index){
      this.tasks.splice(index, 1);
    },

    editTask(index){
      this.task = this.tasks[index].name;
      this.editedTask = index;
    },

    changeStatus(index){
       let newIndex = this.availableStatuses.indexOf(this.tasks[index].status);
       if(++newIndex > 2) newIndex= 0;
       this.tasks[index].status = this.availableStatuses[newIndex];
    },

    firstCharUpper(str){
      return str.charAt(0).toUpperCase() + str.slice(1);
    }
  }
};
</script>

<style scoped>
.pointer {
  cursor: pointer;
}
.finished {
  text-decoration: line-through;
}

</style>
