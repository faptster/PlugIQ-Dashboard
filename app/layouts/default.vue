<script setup>
const isActive = ref(false);
</script>

<template>
    <nav class="flex justify-between items-center w-full h-[8vh] bg-(--theme-light) text-2xl text-(--theme-dark) drop-shadow-xl fixed top-0">
        <div class="ml-[2vw]">
            <button @click="isActive = !isActive" class="text-2xl">
                <Icon name="ci:hamburger-lg"/>
            </button>
        </div>
        <div class="place-content-center">
            <button @click="navigateTo(`../`)">
                Smart Meter
            </button>
        </div>
        <div class="mr-[2vw]">
        </div>
    </nav>
    <div class="flex justify-center items-center pt-[8vh] h-[100vh] bg-(--plane)">
        <div v-if="isActive" class="flex-row absolute left-0 z-10 text-(--plane) bg-black/70 w-[100vw] h-[92vh] lg:w-[27vw]">
            <button class="flex justify-center w-full pt-[2vh]" @click="isActive=false; navigateTo(`../`) ">
                USAGE
            </button>
            <button class="flex justify-center w-full pt-[2vh]" @click="isActive=false; navigateTo(`../analysis`) ">
                ANALYSIS
            </button>
        </div>
        <div class="bg-(--theme-plane) h-[80vh] w-[90vw] lg:w-[70vw] rounded-xl drop-shadow-xl">
            <slot></slot>
        </div>
    </div>
</template>