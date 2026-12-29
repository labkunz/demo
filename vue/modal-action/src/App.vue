<script setup>
import Modal from './components/Modal.vue'
import { ref } from 'vue'

const modalRef = ref(null)

const openModal = () => {
  if (modalRef.value) {
    modalRef.value.open()
  }
}
</script>

<template>
  <h1>Modal Component</h1>
  <p>
    使用 Vue 3 環境實際寫一次，主要是使用 <code>defineExpose()</code> 去暴露出操作方法，讓外層可以做使用
  </p>
  <button type="button" class="action-btn" @click="openModal">
    <span>Open</span>
  </button>
  <Modal ref="modalRef"></Modal>
</template>

<style scoped>
.action-btn {
  display: grid;
  place-items: center;
  padding: 4px 12px;
  border: 0;
  border-radius: 4px;
  background-color: #333;
}
.action-btn span {
  font-weight: 500;
  color: hsl(0, 0%, 80%);
}
</style>
