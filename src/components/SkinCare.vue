<script></script>

<template>
  <section class="divSection3">
    <div class="divSkinProducts">
      <div class="divDetailsSkin">
        <h1 class="h1Skin">Introducing Our New Skincare Collection</h1>
        <h2 class="h2Skin">
          Reveal your natural glow with our latest range of luxurious skincare
          essentials, crafted to nourish and revitalize every day.
        </h2>
        <button class="btnSkin">Explore the Collection</button>
      </div>
      <div>
        <img class="imgSkin" src="../assets/img/Skin.webp" />
      </div>
    </div>
  </section>
</template>

<style scoped>
.divSection3 {
  background-color: #f3d6d9;
  width: 100%;
  height: 400px;
  display: flex;
  justify-content: center;
  align-items: center;
}

.divSkinProducts {
  display: flex;
  justify-content: center;
  align-items: center;
  gap: 30px;
}

.imgSkin {
  width: 490px;
}

.divDetailsSkin {
  display: flex;
  justify-content: center;
  align-items: center;
  flex-direction: column;
  width: 490px;
  gap: 15px;
}

.h1Skin {
  text-align: center;
  font-family: "Playfair Display", serif;
}

.h2Skin {
  text-align: center;
  font-size: 16px;
  font-family: "Poppins", system-ui;
  font-weight: 100;
}

.btnSkin {
  width: 165px;
  height: 40px;
  border: none;
  border-radius: 100px;
  background-color: #F5A9B0;
  font-weight: bold;
  cursor: pointer;
}
</style>
