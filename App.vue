<script setup>
import {ref,nextTick} from 'vue'
const open=ref(false)
const trigger=ref(null)
function close(){open.value=false;nextTick(()=>trigger.value.focus())}
</script>
<template><nav aria-label="Main" @keydown.esc="close">
<button ref="trigger" :aria-expanded="open" aria-controls="links" @click="open=!open">Explore</button>
<div id="links" v-show="open"><a href="#hours">Hours</a> · <a href="#team">Team</a></div>
</nav><h2 id="hours">Hours</h2><p>9–5</p><h2 id="team">Team</h2><p>Studio staff</p></template>
