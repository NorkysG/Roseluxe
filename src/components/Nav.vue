<script></script>

<template>
  <div class="containerNavPrincipal">
    <div class="containerNav2">
      <header class="headerNav">
        <img class="roseLogo" src="../assets/img/RoseLogo.webp">
        <h1 class="h1Roseluxe">Roseluxé</h1>
      </header>
      <nav class="nav">
        <ul class="navList">
          <li class="lis"><a href="#home">Home</a></li>
          <li class="lis"><a href="#about">About</a></li>
          <li class="lis"><a href="#services">Services</a></li>
          <li class="lis"><a href="#services">Catalog</a></li>
        </ul>
      </nav>
      <button class="btnContact">Contact</button>
    </div>
  </div>
</template>

<style scoped>
.containerNavPrincipal {
  position: fixed;
  top: 0;
  z-index: 900;
  height: 90px;
  width: 100%;
}

.headerNav {
    display: flex;
    align-items: center;
    gap: 5px;
}

.roseLogo {
    width: 30px;
    margin-top: 5px;
}

.containerNav2 {
  background-color: #ffff;
  width: 100%;
  height: 60px;
  display: flex;
  justify-content: center;
  align-items: center;
  gap: 50px;
}

.h1Roseluxe {
  font-family: "Playfair Display", serif;
  margin-right: 200px;
  font-size: 28px;
}

.navList {
  display: flex;
  gap: 50px;
  list-style: none;
}

.lis a {
  text-decoration: none;
  color: #000;
  font-family: "Playfair Display", serif;
}

.btnContact {
  background-color: #f3d6d9;
  width: 100px;
  height: 29px;
  border: none;
  border-radius: 8px;
  cursor: pointer;
}
</style>

