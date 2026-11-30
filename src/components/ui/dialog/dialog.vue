<template>
    <div class="overlay">
        <div class="dialog">
            <header class="dialog__header">
                <h1 class="dialog__header-title"> {{ mainTitle }} </h1>
                <span class="material-icons">close</span>
            </header>
            <main class="dialog__main">
                <slot>hi</slot>
            </main>
            <footer class="dialog__footer">
                <slot name="footer"></slot>
            </footer>
        </div>
    </div>
</template>

<script setup lang="ts">
    type DialogProps = {
        mainTitle?: string,
        showCloseButton?: boolean,
        showCancelButton?: boolean,
        showConfirmButton?: boolean,
        confirmLabel?: string,
        cancelLabel?: string,
        isPersistent?: boolean,
    }

    withDefaults(defineProps<DialogProps>(), {
        mainTitle: 'Attention!',
        showCloseButton: true,
        showCancelButton: true,
        showConfirmButton: true,
        confirmLabel: 'Accept',
        cancelLabel: 'Cancel',
        isPersistent: false,
    })
</script>

<style scoped lang="scss">
.overlay {
    position: fixed;
    left: 0;
    top: 0;
    display: flex;
    align-items: center;
    justify-content: center;
    width: 100vw;
    height: 100vh;
    background-color: rgba(100, 175, 75, .7);
}

.dialog {
    position: absolute;
    background-color: white;
    padding: 1.5rem;
    border-radius: .5rem;
    width: 80%;

    &__header {
        display: flex;
        justify-content: space-between;
    }

    &__header-title {
        margin: 0;
        font-size: 3rem;
    }

    &__main {

    }

    &__footer {

    }
}
</style>