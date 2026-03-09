<template>
<v-container class="d-flex justify-center align-center" style="height:100vh">

<v-card width="400">

<v-card-title class="text-h5 text-center">
Login
</v-card-title>

<v-card-text>

<v-text-field
label="Usuario"
v-model="usuario"
/>

<v-text-field
label="Contraseña"
type="password"
v-model="password"
/>

</v-card-text>

<v-card-actions>

<v-btn color="primary" block @click="login">
Ingresar
</v-btn>

</v-card-actions>

</v-card>

</v-container>
</template>

<script>
export default {

data(){
return{
usuario:"",
password:""
}
},

methods:{
login(){

if(this.usuario === "admin" && this.password === "1234"){
alert("Bienvenido")
}else{
alert("Datos incorrectos")
}

}

}

}
</script>