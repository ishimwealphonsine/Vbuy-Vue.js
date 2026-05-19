<script setup>
</script>

<template>
  <nav class="navbar navbar-expand-lg bg-body-tertiary">
    <div class="container-fluid">
      <button
        class="navbar-toggler"
        type="button"
        data-bs-toggle="collapse"
        data-bs-target="#navbarNavAltMarkup"
        aria-controls="navbarNavAltMarkup"
        aria-expanded="false"
        aria-label="Toggle navigation"
      >
        <span class="navbar-toggler-icon"></span>
      </button>
      <div class="collapse navbar-collapse" id="navbarNavAltMarkup">
        <div class="navbar-nav">
          <RouterLink to="/"><a class="nav-link active" aria-current="page">Home</a></RouterLink>
          <RouterLink to="/products"><a class="nav-link" >Products</a></RouterLink>
          <RouterLink to="/cart"><a class="nav-link" >Cart</a></RouterLink>
          <RouterLink to="/about"><a class="nav-link" >About Us</a></RouterLink>
          <RouterLink to="/contact"><a class="nav-link" >Contact Us</a></RouterLink>
        </div>
      </div>
    </div>
  </nav>
</template>

<style scoped>
  a {
    text-decoration: none;
    color: inherit;
  }
</style>