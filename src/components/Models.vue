<script></script>

<template>
  <section class="section2">
    <div class="divPrincipalModels">
      <div><img class="imgModels1" src="../assets/img/Selena.webp" /></div>
      <div class="divInfo">
        <header class="headerModels">
          <h1 class="h1Catalog">
            Explore our exclusive collection and find products that enhance your
            beauty with elegance
          </h1>
        </header>
        <img class="imgLogoModels" src="../assets/img/RoseLogo.webp" />
        <button class="btnCatalog">View Catalog</button>
      </div>
      <div>
        <img class="imgModels1" src="../assets/img/Modelo2.webp" />
      </div>
    </div>
  </section>
</template>

<style scoped>
.section2 {
  background-color: #fff;
  width: 100%;
  height: 700px;
  display: flex;
  justify-content: center;
  align-items: center;
}

.divPrincipalModels {
  display: flex;
  gap: 30px;
}

.imgModels1 {
  width: 370px;
  border-radius: 100px;
}

.divInfo {
  display: flex;
  justify-content: center;
  align-items: center;
  flex-direction: column;
  gap: 30px;
}

.h1Catalog {
  font-family: "Playfair Display", serif;
  text-align: center;
  font-size: 20px;
  width: 300px;
}

.btnCatalog {
  width: 120px;
  height: 40px;
  background-color: #f5a9b0;
  border: none;
  border-radius: 100px;
  font-weight: bold;
}

.imgLogoModels {
  width: 45px;
}
</style>
