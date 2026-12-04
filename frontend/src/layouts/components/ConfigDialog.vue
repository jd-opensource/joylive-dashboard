<template>
    <a-drawer
        v-model:open="open"
        :title="$t('app.setting.pagestyle')"
        :closable="false"
        :width="360">
        <a-form
            label-align="left"
            :colon="false"
            :label-col="{ span: 24 }">
            <a-form-item
                :label="$t('app.setting.theme')"
                class="mb-8-2"
                :label-col="{ flex: 'auto' }"
                :wrapper-col="{ style: { flex: '0 0 auto' } }">
                <a-select
                    v-model:value="config.theme"
                    :options="themeList"
                    @change="onThemeChange"></a-select>
            </a-form-item>
            <a-form-item
                :label="$t('app.setting.headerTheme')"
                class="mb-8-2"
                :label-col="{ flex: 'auto' }"
                :wrapper-col="{ style: { flex: '0 0 auto' } }">
                <a-select
                    v-model:value="config.headerTheme"
                    :options="themeList"
                    @change="onChange"></a-select>
            </a-form-item>
            <a-form-item
                :label="$t('app.setting.sideTheme')"
                class="mb-8-2"
                :label-col="{ flex: 'auto' }"
                :wrapper-col="{ style: { flex: '0 0 auto' } }">
                <a-select
                    v-model:value="config.sideTheme"
                    :options="themeList"
                    @change="onChange"></a-select>
            </a-form-item>
        </a-form>
    </a-drawer>
</template>

<script setup>
import { storeToRefs } from 'pinia'
import { computed, ref } from 'vue'
import { useAppStore } from '@/store'
import { useI18n } from 'vue-i18n'

const { t } = useI18n()
const appStore = useAppStore()

const { config } = storeToRefs(appStore)

const open = ref(false)
const themeList = computed(() => [
    { value: 'light', label: t('app.setting.pagestyle.light') },
    { value: 'dark', label: t('app.setting.pagestyle.dark') },
])

function handleOpen() {
    open.value = true
}

function onThemeChange(val) {
    config.value.headerTheme = val
    config.value.sideTheme = val
    appStore.updateConfig()
}

function onChange() {
    appStore.updateConfig()
}

defineExpose({
    handleOpen,
})
</script>

<style lang="less" scoped></style>
