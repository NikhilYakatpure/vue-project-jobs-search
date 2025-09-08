<script setup>
import { defineProps, ref, computed } from 'vue';
import { RouterLink } from 'vue-router';


const props = defineProps({
    job: Object,
});


const showFullDescription = ref(false);

const toggleFullDescription = ()=>{
  showFullDescription.value = !showFullDescription.value;
}

const truncatedDescription = computed(()=>{
  let description = props.job.description;
  console.log(description);
  if(!showFullDescription.value){
    description = description.substring(0, 90)+ '...';
  }
  return description;
})


console.log(truncatedDescription)


</script>


<template>
     <div class="bg-gray-50 rounded-xl shadow-md relative">
    <div class="p-4">
      <div class="mb-6">
        <div class="text-gray-500 my-2">{{ job.type }}</div>
        <h3 class="text-xl text-zinc-800 font-bold">{{ job.title }}</h3>
      </div>

      <div class="mb-5 text-zinc-700">
        <div>
          {{ truncatedDescription }}
        </div>
        <button
          @click="toggleFullDescription"
          class="text-amber-700 font-medium hover:text-amber-800 mb-5"
        >
          {{ showFullDescription ? 'Less' : 'More' }}
        </button>
      </div>

      <h3 class="text-amber-500 mb-2">{{ job.salary }} / Year</h3>

      <div class="border border-gray-100 mb-5"></div>

      <div class="flex flex-col lg:flex-row justify-between mb-4">
        <div class="text-blue-600 mb-3">
          <i class="pi pi-map-marker text-blue-600"></i>
          {{ job.location }}
        </div>
        <RouterLink :to="'/jobs/'+ job.id"
          class="h-[36px] bg-amber-500 hover:bg-amber-600 text-white px-4 py-2 rounded-lg text-center text-sm">
          Read More
        </RouterLink>
      </div>
    </div>
  </div>
</template>