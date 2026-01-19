<script></script>

<template>
  <section class="section2">
    <div class="divBestProducts">
      <header>
        <h1 class="h1ProductsTitle">Best Products</h1>
      </header>
      <div class="divImgProducts">
        <div class="details">
          <img class="imgProducts" src="../assets/img/Dior.webp" />
          <h2 class="titles">Dior Lipstick</h2>
          <span>$40.40</span>
          <button class="shopNow">Shop Now</button>
        </div>
        <div class="details">
          <img class="imgProducts" src="../assets/img/Fenty.webp" />
          <h3 class="titles">LipGloss Fenty</h3>
          <span>$55.35</span>
          <button class="shopNow">Shop Now</button>
        </div>
        <div class="details">
          <img class="imgProducts" src="../assets/img/Maybe.webp" />
          <h4 class="titles">Setting Powder</h4>
          <span>$35.20</span>
          <button class="shopNow">Shop Now</button>
        </div>
         <div class="details">
          <img class="imgProducts" src="../assets/img/Dior.webp" />
          <h4 class="titles">Setting Powder</h4>
          <span>$35.20</span>
          <button class="shopNow">Shop Now</button>
        </div>
      </div>
    </div>
  </section>
</template>

<style scoped>
.section2 {
  background-color: #f3d6d9;
  width: 100%;
  height: 450px;
  display: flex;
  justify-content: center;
  align-items: center;
}

.h1ProductsTitle {
  font-family: "Playfair Display", serif;
}

.divBestProducts {
  display: flex;
  justify-content: center;
  align-items: center;
  flex-direction: column;
  gap: 50px;
}

.divImgProducts {
  display: flex;
  gap: 90px;
}

.imgProducts {
  width: 150px;
}

.details {
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  gap: 15px;
}

.titles {
  font-family: "Poppins", system-ui;
  font-size: 18px;
}

.shopNow {
  width: 87px;
  height: 40px;
  background-color: #F5A9B0;
  border: none;
  border-radius: 10px;
  font-weight: bold;
  cursor: pointer;
}
</style>
