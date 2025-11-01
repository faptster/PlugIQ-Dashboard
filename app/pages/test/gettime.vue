<script setup>

let date = new Date
let year = date.getFullYear()
let month = date.getMonth() + 1
let day = date.getDate()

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
    Predict Date :{{ dateNow() }}
    Minus Date : {{ dateMinus() }}
</template>