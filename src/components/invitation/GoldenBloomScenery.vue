<script setup>
defineProps({ edgesOnly: Boolean });

// Different paths and phases keep petals dispersed when the scene first appears.
const petals = [
  [6, 13, -2, 24], [15, 17, -11, -20], [25, 14, -7, 34],
  [37, 19, -15, 28], [49, 16, -4, -26], [58, 21, -12, 32],
  [69, 15, -9, -36], [76, 20, -3, 21], [86, 18, -13, -18], [94, 14, -6, -30]
];
// Narrower paths leave the centre free for photos, controls and invitation details.
const edgePetals = [
  [1, 12, -3, 6], [4, 17, -12, -8], [8, 15, -7, -10], [12, 21, -16, 12],
  [88, 19, -9, -12], [92, 14, -11, 8], [96, 17, -2, -6], [98, 13, -6, 5]
];
</script>

<template>
  <div class="bloom-scenery" :class="{ 'edge-petals': edgesOnly }" aria-hidden="true">
    <template v-if="!edgesOnly">
      <div class="stage-light" />
      <div v-for="side in ['left', 'right']" :key="side" class="branch-anchor" :class="side">
        <div class="branch">
          <i v-for="leaf in 6" :key="leaf" :style="{ '--leaf': leaf }" />
        </div>
      </div>
    </template>
    <i
      v-for="[left, duration, phase, drift] in (edgesOnly ? edgePetals : petals)"
      :key="left"
      class="petal"
      :style="{ left: left + '%', '--duration': duration + 's', '--phase': phase + 's', '--drift': drift + 'px' }"
    />
  </div>
</template>

<style scoped>
.bloom-scenery {
  position: absolute;
  inset: 0;
  z-index: 2;
  overflow: hidden;
  pointer-events: none;
  container-type: size;
}
.stage-light {
  position: absolute;
  inset: -15%;
  background: radial-gradient(ellipse at 22% 12%, rgb(255 221 148 / 27%), transparent 48%);
}
.branch-anchor {
  position: absolute;
  bottom: 3%;
  left: 1%;
  width: clamp(42px, 7vw, 95px);
  height: clamp(94px, 17vw, 212px);
  transform: rotate(-22deg);
}
.branch-anchor.right {
  right: 1%;
  left: auto;
  transform: scaleX(-1) rotate(-22deg);
}
.branch {
  position: absolute;
  inset: 0 18% 0 0;
  border-right: 1px solid #e2bf7c;
  border-radius: 0 60% 0 0;
  transform-origin: bottom right;
}
.branch i {
  position: absolute;
  right: calc((6 - var(--leaf)) * 4%);
  top: calc(var(--leaf) * 13%);
  width: 44%;
  height: 12%;
  border-radius: 0 90% 0 90%;
  background: linear-gradient(32deg, #98723d, #ebd19b 50%, #bf995c 52%, #d8b778);
  transform-origin: bottom right;
}
.branch i:nth-child(even) { transform: rotate(85deg); }
.petal {
  position: absolute;
  top: -18px;
  width: 8px;
  height: 14px;
  border-radius: 85% 12% 75% 18%;
  background: linear-gradient(125deg, #fff0c6, #d7a255 68%, #956531);
}
/* A single viewport of petals follows the lower sections, even on long galleries. */
.edge-petals {
  position: sticky;
  inset: auto;
  top: 0;
  height: 100vh;
  height: 100svh;
  margin-bottom: -100vh;
  margin-bottom: -100svh;
}
.edge-petals .petal {
  width: 9px;
  height: 16px;
  background: linear-gradient(135deg, #f0d798, #c0964b 60%, #90682f);
}
.edge-petals .petal:nth-child(3n) {
  width: 6px;
  height: 10px;
}
@media (max-width: 640px) {
  .edge-petals .petal { width: 6px; height: 11px; }
  .edge-petals .petal:nth-child(4),
  .edge-petals .petal:nth-child(5) { display: none; }
}
@media (prefers-reduced-motion: reduce), print {
  .edge-petals { display: none; }
}
@media screen and (prefers-reduced-motion: no-preference) {
  .stage-light { animation: bloom-light 11s ease-in-out infinite alternate; }
  .branch { animation: bloom-sway 6s ease-in-out infinite alternate; }
  .right .branch { animation-delay: -4s; }
  .petal { animation: bloom-fall var(--duration) linear var(--phase) infinite; }
  @keyframes bloom-light {
    from { transform: translateX(-6%) rotate(-5deg); opacity: .5; }
    to { transform: translateX(14%) rotate(8deg); opacity: 1; }
  }
  @keyframes bloom-sway { from { rotate: -4deg; } to { rotate: 5deg; } }
  @keyframes bloom-fall {
    0% { transform: translateY(0) rotate(10deg); opacity: 0; }
    12%, 85% { opacity: .85; }
    50% { transform: translate(var(--drift), 50cqh) rotate(110deg) scaleX(.45); }
    100% { transform: translate(0, calc(100cqh + 22px)) rotate(245deg); opacity: 0; }
  }
}
</style>
