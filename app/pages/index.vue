<script setup>
const config = useRuntimeConfig();
let date = new Date
let year = date.getFullYear()
let month = date.getMonth() + 1
let day = date.getDate()
const datamog = {"energy" : 14.55}

const { data } = await useFetch(
    `${config.public.apiUrl}/usage`,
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

function dateNow() {
    return `${year}-${month}-${day}`
}
function dateMinus() {
    let mYear = year
    let mMonth = month - 1
    if (mMonth == 0) {
        mYear = year - 1
        mMont = 12
    }
    return `${mYear}-${mMonth}`
}

</script>

<template>
    <div class="h-[80vh] w-[90vw] lg:w-[70vw] flex flex-col justify-around items-center">
      <div class="text-2xl lg:text-3xl text-(--theme-dark)">
        Electric Usage
      </div>
      <div class="flex flex-col lg:flex-row">
        <span class="m-5 flex">
          <div class="">
            <div class="flex justify-center mb-1 text-(--theme-dark) h-[1.5rem]">
              UNIT
            </div>
            <div class="w-[10rem] h-[3rem] flex justify-center items-center rounded-xl bg-(--theme-planeup) inset-shadow-sm inset-shadow-gray-700/40">
              {{ data?.energy ?? 'Data Loading ...' }}
            </div>
          </div>
          <div>
            <div class="h-[1.5rem] mb-1"></div>
            <div class="w-[3rem] h-[3rem] pl-[0.5rem] flex items-center font-thin text-(--theme-dark)">
              unit
            </div>
          </div>
        </span>
        <span class="m-5 flex">
          <div class="">
            <div class="flex justify-center mb-1 text-(--theme-dark) h-[1.5rem]">
              COST
            </div>
            <div class="w-[10rem] h-[3rem] flex justify-center items-center rounded-xl bg-(--theme-planeup) inset-shadow-sm inset-shadow-gray-700/40">
              {{ data?.cost ?? 'Data Loading ...' }}
            </div>
          </div>
          <div>
            <div class="h-[1.5rem] mb-1"></div>
            <div class="w-[3rem] h-[3rem] pl-[0.5rem] flex items-center font-thin text-(--theme-dark)">
              bath
            </div>
          </div>
        </span>
      </div>
      <div></div>
      <div></div>
    </div>
</template>