<script setup>
const config = useRuntimeConfig();

let date = new Date
let year = date.getFullYear()
let month = date.getMonth() + 1

function dateNow() {
    return `${year}-${month}`
}

const { data } = await useFetch(
    `${config.public.apiUrl}/analysis?month=${dateNow()}`,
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
    <div class="h-[80vh] w-[90vw] lg:w-[70vw] flex items-center">
        <Barchart
        :chartData="analysData"
        />
    </div>
</template>