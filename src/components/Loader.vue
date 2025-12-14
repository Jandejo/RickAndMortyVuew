<template>
  <div class="loader">Loading...</div>
</template>

<style>
.loader {
  font-size: 24px;
  text-align: center;
  margin: 50px 0;
  animation: blink 1s infinite;
}
@keyframes blink {
  0%, 50%, 100% { opacity: 1; }
  25%, 75% { opacity: 0.2; }
}
</style>
