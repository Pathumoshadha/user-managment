<template>
  <div class="user-form">                                 
      <div class="form-overlay" @click="()=> toggleForm()"></div>
      <form class="form" @submit.prevent="(userId == false) ? AddNewUser() : UpdateUser();">
        
        <h2>User Form</h2>
        
        <div class="form-group">
          <label for="name">Name</label>
          <input type="text" name="name" id="name" class="form-control" v-model="user.name" />
        </div>
        
        <div class="form-group">
          <label for="email">Email</label>
          <input type="email" name="email" id="email" class="form-control" v-model="user.email"/>
        </div>
        
        <div class="form-group">
          <label for="password">Password</label>
          <input type="password" name="password" id="password" class="form-control" v-model="user.password"/>
        </div>
        
        <input type="submit" :value="(userId != false)? 'Update': 'Add' " class="button" />
        
      </form>
      
   </div>
 </template>

<script>
import { ref } from 'vue';
import APIController from '@/controllers/api'


export default {
   props:["toggleForm", "fetchUsers", "userId"],
   setup (props) {
     const user = ref({});

     const GetUser = async ()=>{
        user.value= await APIController.FetchUsers(props.userId);
     }

    const AddNewUser = async ()=>{
       console.log("Addnewuser");
        let tempUser = await APIController.CreateUser(user.value.name, user.value.email, user.value.password);
        if(tempUser){
            props.fetchUsers();
            props.toggleForm();
        }
    }

    const UpdateUser = async ()=>{
    
 console.log("Addnewuser");
        let tempUser = await APIController.UpdateUser(user.value.name, user.value.email,props.userId);
        if(tempUser){
            props.fetchUsers();
            props.toggleForm();
        }
    }

     return{
        user,
        GetUser,
        AddNewUser,
        UpdateUser
     }
   },
   mounted() {
    if (this.userId != false){
    }
    this.GetUser();
}
}
</script>

<style scoped>
/* --- 1. Container & Overlay Styles --- */
.user-form-overlay {
  /* Positioning the form in the center of the screen */
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background-color: rgba(0, 0, 0, 0.5); /* Semi-transparent dark background */
  display: flex;
  justify-content: center;
  align-items: center;
  z-index: 1000; /* Ensure it's above other elements */
}

.user-form {
  background-color: white;
  padding: 60px;
  border-radius: 8px;
  box-shadow: 0 4px 15px rgba(0, 0, 0, 0.2);
  width: 100%;
  max-width: 1600px; /* Limit the form width */
}

/* --- 2. Form Element Styles --- */
.user-form h2 {
  text-align: center;
  margin-bottom: 25px;
  color: #333;
}

.form-group {
  margin-bottom: 15px;
}

.form-group label {
  display: block;
  margin-bottom: 5px;
  font-weight: bold;
  color: #555;
}

.form-control {
  width: 100%;
  padding: 10px;
  border: 1px solid #ccc;
  border-radius: 4px;
  box-sizing: border-box; /* Include padding and border in the element's total width and height */
  font-size: 16px;
}

.form-control:focus {
  border-color: #3f51b5; /* Highlight color on focus */
  outline: none;
  box-shadow: 0 0 0 3px rgba(63, 81, 181, 0.2);
}

/* --- 3. Button Style (Assuming a general "button" class) --- */
.button {
  display: block;
  width: 100%;
  padding: 10px;
  margin-top: 20px;
  background-color: #3f51b5; /* Primary color */
  color: white;
  border: none;
  border-radius: 4px;
  font-size: 18px;
  cursor: pointer;
  transition: background-color 0.2s;
}

.button:hover {
  background-color: #303f9f; /* Darker shade on hover */
}
</style>