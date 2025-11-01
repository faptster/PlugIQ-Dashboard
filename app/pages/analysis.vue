<script setup>
const config = useRuntimeConfig();
const { data } = await useFetch(
    `${config.public.apiUrl}/analysis`,
    {
    server: true, // ให้ทำที่ฝั่งเซิร์ฟเวอร์
    lazy: false,  // ดึงทันทีตอนโหลดหน้า
    }
)

let intervalId

onMounted(() => {
    intervalId = setInterval(async () => {
        try {
        await refresh()
        } catch (err) {
        console.error("Fetch error:", err)
        }
    }, 5000)
})

onUnmounted(() => clearInterval(intervalId))

const analysData = ref({
        labels: data.value.chart.labels,
        datasets: [
            {
            label: 'Data One',
            backgroundColor: '#FF9A00',
            data: data.value.chart.datasets.data
        }
        ]
})
</script>

<template>
    <div class="flex flex-col lg:flex-row">
        <span class="m-5 flex">
            <div class="">
                <div class="flex justify-center mb-1 text-(--theme-dark) h-[1.5rem]">
                MIN USAGE
                </div>
                <div class="w-[10rem] h-[3rem] flex justify-center items-center rounded-xl bg-(--theme-planeup) inset-shadow-sm inset-shadow-gray-700/40">
                {{ data?.energy ?? 'Data Loading ...' }}
                </div>
            </div>
            </span>
            <span class="m-5 flex">
            <div class="">
                <div class="flex justify-center mb-1 text-(--theme-dark) h-[1.5rem]">
                MAX USAGE
                </div>
                <div class="w-[10rem] h-[3rem] flex justify-center items-center rounded-xl bg-(--theme-planeup) inset-shadow-sm inset-shadow-gray-700/40">
                {{ data?.cost ?? 'Data Loading ...' }}
                </div>
            </div>
        </span>
    </div>
</template>