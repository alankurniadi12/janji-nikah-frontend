<template>
  <div class="golden-divider" aria-hidden="true">
    <span class="blossom">
      <i v-for="petal in 6" :key="petal" :style="{ '--angle': (petal - 1) * 60 + 'deg' }" />
    </span>
  </div>
</template>

<style scoped>
.golden-divider {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 9px;
  margin: 0 auto .65rem;
  width: min(11rem, 58%);
  pointer-events: none;
}
.golden-divider::before,
.golden-divider::after {
  content: "";
  flex: 1;
  height: 1px;
  background: linear-gradient(to right, transparent, #bd924a);
  transform-origin: right center;
}
.golden-divider::after {
  background: linear-gradient(to left, transparent, #bd924a);
  transform-origin: left center;
}
.blossom {
  display: block;
  position: relative;
  width: 32px;
  height: 32px;
}
.blossom i {
  position: absolute;
  bottom: 50%;
  left: calc(50% - 4px);
  width: 8px;
  height: 14px;
  border: 1px solid #bb9151;
  border-radius: 80% 25% 70% 30%;
  background: linear-gradient(135deg, #fff3d4 10%, #d9b573 76%);
  transform-origin: bottom center;
  transform: rotate(var(--angle));
}
.blossom::after {
  content: "";
  position: absolute;
  inset: 13px;
  border-radius: 50%;
  background: #a47836;
}
@media screen and (prefers-reduced-motion: no-preference) {
  .golden-divider::before,
  .golden-divider::after { transition: scale 1.2s ease-out; }
  .golden-divider[data-stage-pending]::before,
  .golden-divider[data-stage-pending]::after { scale: 0 1; }
  .blossom i { transition: transform 1s cubic-bezier(.2,.7,.25,1); }
  .golden-divider[data-stage-pending] .blossom i {
    transform: rotate(calc(var(--angle) - 35deg)) scale(.3);
  }
}
</style>
