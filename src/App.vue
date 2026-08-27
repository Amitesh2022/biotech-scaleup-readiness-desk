<script setup lang="ts">
import { onMounted } from 'vue'
import { storeToRefs } from 'pinia'
import { RouterLink, RouterView } from 'vue-router'
import { useDeliveryStore } from './store'
const store = useDeliveryStore()
const { approvedShare, offers, urgent } = storeToRefs(store)
onMounted(store.load)
</script>

<template><div class="shell"><aside><div class="brand">BioScaleEU<span>biotech scale-up readiness</span></div><nav><RouterLink to="/">Scale-up programmes</RouterLink><RouterLink to="/insights">Investment guidance</RouterLink></nav><div class="health"><i /> Java biotech readiness service connected</div></aside><main><header><div><span class="eyebrow">Coordinate biotech development and market readiness across Europe</span><h1>Biotech Scale-up Readiness Desk</h1></div><button @click="store.addOffer">Add scale-up programme</button></header><section class="summary"><article><small>Programmes ready</small><strong>{{ approvedShare }}%</strong><div class="bar"><span :style="{ width: `${approvedShare}%` }" /></div></article><article><small>Programmes coordinated</small><strong>{{ offers.length }}</strong><p>Shared readiness view</p></article><article><small>High-priority blockers</small><strong>{{ urgent }}</strong><p>Needs attention</p></article></section><RouterView /></main></div></template>
