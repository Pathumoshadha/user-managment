<template>
  <header>
    <h1>The System</h1>
  </header>
</template>

<script>
/* eslint-disable vue/multi-word-component-names */ 
export default {
  name: 'Header' // If you explicitly name it
  // ...
}
</script>

<style>
header {
  display: block;
  padding: 10px;
  background-color: var(--dark); /* Assuming --dark is a CSS variable */
}

header h1 {
  color: #FFF;
  font-size: 28px;
}
</style>
