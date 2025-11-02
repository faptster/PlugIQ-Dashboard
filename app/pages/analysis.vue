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

// const analysData = ref({
//         labels: data.value.chart.labels,
//         datasets: [
//             {
//             label: 'Data One',
//             backgroundColor: '#FF9A00',
//             data: data.value.chart.datasets.data
//         }
//         ]
// })
</script>

<template>
    <div class="h-[80vh] w-[90vw] lg:w-[70vw] flex flex-col items-center justify-around">
        <div class="text-2xl lg:text-3xl text-(--theme-dark) pt-5 h-[20vh]">
            Energy Insights
        </div>
        <div class="flex flex-col h-[60vh] justify-center">
            <div class="mt-[1rem] lg:mt-[0rem]"></div>
            <span class="m-5 flex">
                <div class="">
                    <div class="h-[1.5rem] mb-1"></div>
                    <div class="w-[1.5 rem] lg:w-[3rem] h-[3rem] pl-[0.5rem] text-(--theme-dark)"></div>
                </div>
                <div class="">
                    <div class="flex justify-center mb-1 text-(--theme-dark) h-[1.5rem] text-sm">
                    MIN USAGE
                    </div>
                    <div class="flex flex-col lg:flex-row items-center">
                        <div class="w-[10rem] h-[3rem] flex justify-center items-center rounded-xl bg-(--theme-planeup) inset-shadow-sm inset-shadow-gray-700/40 lg:mx-1">
                        {{ data?.min.date ?? 'Data Loading ...' }}
                        </div>
                        <div class="w-[10rem] h-[3rem] flex justify-center items-center rounded-xl bg-(--theme-planeup) inset-shadow-sm inset-shadow-gray-700/40 mt-2 lg:mt-0 mx-1">
                        {{ data?.min.energy ?? 'Data Loading ...' }}
                        </div>
                    </div>
                </div>
                <div class="">
                    <div class="h-[1.5rem] mb-1"></div>
                    <div class="w-[3rem] h-[3rem] pl-[0.5rem] mb-1 lg:w-0 lg:h-0 lg:pl-0 lg:mb-0"></div>
                    <div class="w-[3rem] h-[3rem] pl-[0.5rem] flex items-center justify-center font-thin text-(--theme-dark)">
                    unit
                    </div>
                </div>
            </span>
            <span class="m-5 flex">
                <div class="">
                    <div class="h-[1.5rem] mb-1"></div>
                    <div class="w-[1.5 rem] lg:w-[3rem] h-[3rem] pl-[0.5rem] text-(--theme-dark)"></div>
                </div>
                <div class="">
                    <div class="flex justify-center mb-1 text-(--theme-dark) h-[1.5rem] text-sm">
                    MAX USAGE
                    </div>
                    <div class="flex flex-col lg:flex-row items-center">
                        <div class="w-[10rem] h-[3rem] flex justify-center items-center rounded-xl bg-(--theme-planeup) inset-shadow-sm inset-shadow-gray-700/40 lg:mx-1">
                        {{ data?.max.date ?? 'Data Loading ...' }}
                        </div>
                        <div class="w-[10rem] h-[3rem] flex justify-center items-center rounded-xl bg-(--theme-planeup) inset-shadow-sm inset-shadow-gray-700/40 mt-2 lg:mt-0 mx-1">
                        {{ data?.max.energy ?? 'Data Loading ...' }}
                        </div>
                    </div>
                </div>
                <div class="">
                    <div class="h-[1.5rem] mb-1"></div>
                    <div class="w-[3rem] h-[3rem] pl-[0.5rem] mb-1 lg:w-0 lg:h-0 lg:pl-0 lg:mb-0"></div>
                    <div class="w-[3rem] h-[3rem] pl-[0.5rem] flex items-center justify-center font-thin text-(--theme-dark)">
                    unit
                    </div>
                </div>
            </span>
        </div>
        <div class="mt-[5rem]"></div>
        <div></div>
        <div></div>
    </div>
</template>
