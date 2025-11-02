<template>
  <NuxtLayout>
    <NuxtPage />
  </NuxtLayout>
</template>

<style>
  @import url('https://fonts.googleapis.com/css2?family=Prompt:wght@300;400;500;600&display=swap');

  :root,* {
    font-family: "Prompt", sans-serif;
    font-style: normal;
    --plane : #D2CDC7;

    --theme-plane : #F6F1E9;
    --theme-planeup : #F5EEDC;
    --theme-light : #DDA853;
    --theme-mid : #FF9A00;
    --theme-dark : #4F200D;
    --theme-post : #FFFCF8

  }

  html,
  body {
    margin: 0;
    padding: 0;
    font-size: 24px;
  }

  body {
    background-color: var(--plan);

    button {
      cursor: pointer;
    }
  }

  
</style>