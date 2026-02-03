<script setup>
import { ref, watch } from "vue";

const step = ref(1);
const count = ref(0);
const previousCount = ref(0)

// ใช้ watch เพื่อคอยติดตามการเปลี่ยนแปลงของ count 
// เมื่อมีการเปลี่ยนค่า จะบันทึกค่าเดิม (oldValue) ลงใน previousCount อัตโนมัติ
watch(count, (_newValue, oldValue) => {
  previousCount.value = oldValue
})

// ฟังก์ชันเพิ่มค่า โดยบวกค่า count ตามจำนวน step ที่กำหนด
function increment() {
  count.value += step.value;
}

// ฟังก์ชันลดค่า โดยลบค่า count ตามจำนวน step ที่กำหนด
// และมีเงื่อนไขป้องกันไม่ให้ค่าต่ำกว่า 0
function decrement() {
  count.value -= step.value;

  if (count.value <= 0) {
    count.value = 0;
  }
}

// ฟังก์ชันรีเซ็ตค่า count ให้กลับเป็น 0
function reset() {
  count.value = 0;
}

// ฟังก์ชัน Undo สำหรับย้อนกลับไปใช้ค่าก่อนหน้าที่มีการบันทึกไว้
function undo() {
  count.value = previousCount.value
}
</script>

<template>
  <div class="card">
    <h1>Counter App</h1>
    <p class="caption">Click buttons to change the numbers.</p>
    <div class="count">{{ count }}</div>

    <div class="row">
      <button class="btn inc" @click="increment()">+ Increase</button>
      <button class="btn dec" @click="decrement()" :disabled="count === 0">
        - Decrease
      </button>
      <button class="btn" @click="undo()">Undo</button>
    </div>

    <div class="row" style="margin-top: 5px">
      <button class="btn reset" @click="reset()">Reset</button>
    </div>

    <div class="hint">
      <label for="">Step: </label>
      <input type="number" min="1" v-model.number="step" />
    </div>
  </div>
</template>

<style scoped>
.card {
  width: min(480px, 92vw);
  background-color: white;
  border-radius: 16px;
  padding: 24px;
  box-shadow: 0 8px 30px rgba(0, 0, 0, 0.08);
  position: absolute;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);

  display: flex;
  flex-direction: column;

  h1 {
    text-align: center;
  }
}

.caption {
  text-align: center;
  font-size: 14px;
  margin-top: 0.45em;
  color: rgb(141, 141, 141);
}

.count {
  text-align: center;
  font-size: 42px;
  font-weight: 700;
  margin-block: 25px;
}

.row {
  display: flex;
  gap: 5px;
}

.btn {
  width: 100%;
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 10px 12px;
  font-weight: 500;
  outline: 0;
  border: 0;
  border-radius: 8px;
  background-color: rgb(226, 226, 226);

  &.inc {
    background-color: rgb(200, 234, 255);
  }

  &.dec {
    background-color: rgb(255, 193, 193);
  }
}

.hint {
  margin-top: 12px;
  display: grid;

  label {
    padding-bottom: 5px;
    color: rgb(141, 141, 141);
    font-size: 14px;
  }
}

input {
  width: 100%;
  padding: 10px 12px;
  border: 1px solid rgb(224, 224, 224);
  border-radius: 5px;
}
</style>
