<template>
  <div class="about">
    <h1>Hola Mundo</h1>
    <p>Esto es un parrafo escrito desde la vista AboutView.vue</p>
  </div>
</template>

<style>
@media (min-width: 1024px) {
  .about {
    min-height: 100vh;
    display: flex;
    flex-direction: column;
    justify-content: center;
    align-items: center;
  }


  @media (min-width: 800px){
   .about {
    min-height: 100vh;
    display: flex;
    flex-direction: column;
    justify-content: center;
    align-items: center;
  } 
  }

}
</style>
