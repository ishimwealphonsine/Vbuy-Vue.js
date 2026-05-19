<script setup>

</script>

<template>
  <footer class="bg-dark text-white pt-5 pb-4">
    <div class="container text-md-start">
      <div class="row text-md-start">
        
        <!-- About / Company Info -->
        <div class="col-md-3 col-lg-3 col-xl-3 mx-auto mt-3">
          <h5 class="text-uppercase mb-4 font-weight-bold">VBuy E-Commerce</h5>
          <p>
            Providing high-quality products at affordable prices.
          </p>
        </div>

        <!-- Quick Links -->
        <div class="col-md-2 col-lg-2 col-xl-2 mx-auto mt-3">
          <h5 class="text-uppercase mb-4 font-weight-bold">Quick Links</h5>
          <p><RouterLink to="/"><a class="nav-link active" aria-current="page">Home</a></RouterLink></p>
          <p><RouterLink to="/products"><a class="nav-link" >Products</a></RouterLink></p>
          <p><RouterLink to="/cart"><a class="nav-link" >Cart</a></RouterLink></p>
          <p><RouterLink to="/about"><a class="nav-link" >About Us</a></RouterLink></p>
          <p><RouterLink to="/contact"><a class="nav-link" >Contact Us</a></RouterLink></p>
        </div>

        <!-- Useful Links -->
        <div class="col-md-3 col-lg-2 col-xl-2 mx-auto mt-3">
          <h5 class="text-uppercase mb-4 font-weight-bold">Resources</h5>
          <p><a href="#" class="text-white text-decoration-none">Blog</a></p>
          <p><a href="#" class="text-white text-decoration-none">FAQs</a></p>
          <p><a href="#" class="text-white text-decoration-none">Support</a></p>
          <p><a href="#" class="text-white text-decoration-none">Privacy Policy</a></p>
        </div>

        <!-- Social Media -->
        <div class="col-md-4 col-lg-3 col-xl-3 mx-auto mt-3">
          <h5 class="text-uppercase mb-4 font-weight-bold">Follow Us</h5>
          <a href="#" class="text-white me-4"><i class="bi bi-facebook"></i> Facebook</a><br>
          <a href="#" class="text-white me-4"><i class="bi bi-twitter"></i> Twitter</a><br>
          <a href="#" class="text-white me-4"><i class="bi bi-instagram"></i> Instagram</a><br>
          <a href="#" class="text-white me-4"><i class="bi bi-linkedin"></i> LinkedIn</a>
        </div>
        
      </div>

      <hr class="mb-4">
      
      <div class="row align-items-center">
        <div class="col-md-7 col-lg-8">
          <p>© 2026 Your Company. All Rights Reserved.</p>
        </div>
        <div class="col-md-5 col-lg-4">
          <div class="text-center text-md-end">
            <a href="#" class="text-white me-4"><i class="bi bi-facebook"></i></a>
            <a href="#" class="text-white me-4"><i class="bi bi-twitter"></i></a>
            <a href="#" class="text-white me-4"><i class="bi bi-instagram"></i></a>
            <a href="#" class="text-white me-4"><i class="bi bi-linkedin"></i></a>
          </div>
        </div>
      </div>
      
    </div>
  </footer>
</template>

<style scoped>
  a {
    text-decoration: none;
    color: inherit;
  }

  /* footer {
    height: 100%;
    margin: 0;
  } */
</style>