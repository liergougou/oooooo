<template>
  <div ref="chartref" style="width: 100%; height: 400px;"></div>
</template>

<script setup lang="ts">

import * as echarts from 'echarts';
import { onMounted, ref, onUnmounted } from 'vue';

const chartref = ref<HTMLDivElement | null>(null);

onMounted(() => {
  if (!chartref.value) return;

  const myChart = echarts.init(chartref.value);
  let option;


  option = {
    xAxis: {
      type: 'category',
      data: ['Mon', 'Tue', 'Wed', 'Thu', 'Fri', 'Sat', 'Sun']
    },
    yAxis: {
      type: 'value'
    },
    series: [
      {
        data: [820, 932, 901, 934, 1290, 1330, 1320],
        type: 'line',
        smooth: true
      }
    ]
  };

  option && myChart.setOption(option);
  onUnmounted(() => {
    myChart?.dispose()
  })



});


</script>

<style scoped></style>