<script></script>

<template>
  <section class="section1">
    <div>
      <img class="imgs" src="../assets/img/RuborLogo.webp" />
    </div>
    <div class="texts">
      <h1 class="h1Title">
        Take advantage of our exclusive discounts and transform your look with
        up to 50% savings
      </h1>
      <h2 class="h2Slogan">
        Elevate your style with elegance and <br />
        discover products that reflect luxury, quality and distinction in every
        detail.
      </h2>
      <button class="shopBtn">Shop Now</button>
    </div>
    <div>
      <img class="imgs" src="../assets/img/LabialLogo.webp" />
    </div>
  </section>
</template>

<style scoped>
.section1 {
  width: 100%;
  height: 400px;
  background-color: #fff;
  display: flex;
  justify-content: center;
  align-items: center;
}

.texts {
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  gap: 18px;
}

.h1Title {
  font-family: "Poppins", system-ui;
  font-size: 25px;
  text-align: center;
  width: 270px;
}

.h2Slogan {
  font-size: 13px;
  text-align: center;
  font-weight: 100;
   font-family: "Poppins", system-ui;
}

.imgs {
  width: 350px;
}

.shopBtn {
  width: 110px;
  height: 40px;
  border-radius: 100px;
  border: none;
  background-color: #f3d6d9;
  cursor: pointer;
  font-weight: bold;
}
</style>
