<script setup>
import { ref } from 'vue'

const isOpen = ref(false)

const closeModal = () => isOpen.value = false
const openModal = () => isOpen.value = true

defineExpose({
    open: openModal
})
</script>

<template>
    <Transition name="fade-modal">
        <div v-if="isOpen" class="modal-mask" @click.self="closeModal">
            <div class="modal-content">
                <p>This is a Modal Component</p>
            </div>
        </div>
    </Transition>
</template>

<style scoped>
.modal-mask {
    position: fixed;
    top: 0;
    bottom: 0;
    left: 0;
    right: 0;
    width: 100dvw;
    height: 100dvh;
    z-index: 9999;
    backdrop-filter: blur(8px);
    display: grid;
    place-items: center;
}
.modal-content {
    border-radius: 12px;
    padding: 12px;
    background-color: rgb(88, 133, 229);
    border: 1px solid rgba(88, 133, 229, .4);
    max-width: 400px;
    /* margin: 40% auto 0; */
}
.modal-content p {
    color: #333;
    font-size: 20px;
    font-weight: 500;
    line-height: 1.4;
}

.fade-modal-enter-active,
.fade-modal-leave-active {
    transition: opacity .4s ease;
}
.fade-modal-enter-from,
.fade-modal-leave-to {
    opacity: 0;
}
</style>
