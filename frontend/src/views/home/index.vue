<template>
    <div class="dashboard">
        <a-row :gutter="16">
            <a-col
                v-for="item in statCards"
                :key="item.key"
                :xs="24"
                :sm="12"
                :md="8"
                :lg="item.span"
                :xl="item.span">
                <div
                    class="stat-card"
                    :class="`stat-card--${item.color}`"
                    @click="item.path && goTo(item.path)">
                    <div class="stat-card__icon">
                        <component :is="item.icon" />
                    </div>
                    <div class="stat-card__body">
                        <div class="stat-card__value">{{ item.value }}</div>
                        <div class="stat-card__title">{{ item.title }}</div>
                    </div>
                </div>
            </a-col>
        </a-row>

        <a-row
            :gutter="16"
            style="margin-top: 16px">
            <a-col
                :xs="24"
                :lg="12">
                <a-card
                    :title="$t('pages.dashboard.policyDistribution')"
                    :bordered="false">
                    <x-chart
                        :options="pieChartOptions"
                        height="320" />
                </a-card>
            </a-col>
            <a-col
                :xs="24"
                :lg="12">
                <a-card
                    :title="$t('pages.dashboard.resourceOverview')"
                    :bordered="false">
                    <x-chart
                        :options="barChartOptions"
                        height="320" />
                </a-card>
            </a-col>
        </a-row>

        <a-card
            :title="$t('pages.dashboard.quickLinks')"
            :bordered="false"
            style="margin-top: 16px">
            <a-row :gutter="16">
                <a-col
                    :xs="12"
                    :sm="6">
                    <a-card
                        hoverable
                        class="quick-link-card"
                        @click="goTo('/space/list')">
                        <database-outlined class="quick-link-icon" />
                        <div class="quick-link-text">{{ $t('pages.dashboard.spaces') }}</div>
                    </a-card>
                </a-col>
                <a-col
                    :xs="12"
                    :sm="6">
                    <a-card
                        hoverable
                        class="quick-link-card"
                        @click="goTo('/resource/application')">
                        <appstore-outlined class="quick-link-icon" />
                        <div class="quick-link-text">{{ $t('pages.dashboard.applications') }}</div>
                    </a-card>
                </a-col>
                <a-col
                    :xs="12"
                    :sm="6">
                    <a-card
                        hoverable
                        class="quick-link-card"
                        @click="goTo('/resource/service')">
                        <cloud-server-outlined class="quick-link-icon" />
                        <div class="quick-link-text">{{ $t('pages.dashboard.services') }}</div>
                    </a-card>
                </a-col>
                <a-col
                    :xs="12"
                    :sm="6">
                    <a-card
                        hoverable
                        class="quick-link-card"
                        @click="goTo('/policy/loadbalance')">
                        <safety-outlined class="quick-link-icon" />
                        <div class="quick-link-text">{{ $t('pages.dashboard.policies') }}</div>
                    </a-card>
                </a-col>
            </a-row>
        </a-card>
    </div>
</template>

<script setup>
import { computed, onMounted, reactive, markRaw } from 'vue'
import { useRouter } from 'vue-router'
import { useI18n } from 'vue-i18n'
import {
    DatabaseOutlined,
    AppstoreOutlined,
    CloudServerOutlined,
    ClusterOutlined,
    BranchesOutlined,
    SafetyOutlined,
} from '@ant-design/icons-vue'
import apis from '@/apis'
import request from '@/utils/request'
import { useAppStore } from '@/store'

defineOptions({
    name: 'home',
})

const router = useRouter()
const { t } = useI18n()
const appStore = useAppStore()
const isDark = computed(() => appStore.config.theme === 'dark')

const counts = reactive({
    spaces: 0,
    applications: 0,
    services: 0,
    serviceGroups: 0,
    serviceAliases: 0,
})

const policyCounts = reactive({
    permission: 0,
    limit: 0,
    invocation: 0,
    route: 0,
    loadbalance: 0,
    fault: 0,
    circuitBreak: 0,
    auth: 0,
})

const POLICY_META = [
    { key: 'permission', fetch: apis.policy.getPermissionList },
    { key: 'limit', fetch: apis.policy.getLimitList },
    { key: 'invocation', fetch: apis.policy.getInvocationList },
    { key: 'route', fetch: apis.policy.getRouteList },
    { key: 'loadbalance', fetch: apis.policy.getLoadbalanceList },
    { key: 'fault', fetch: apis.policy.getFaultList },
    { key: 'circuitBreak', fetch: apis.policy.getCircuitBreakList },
    { key: 'auth', fetch: apis.policy.getAuthList },
]

const COLORS = ['#73c0de', '#fac858', '#9a60b4', '#91cc75', '#5470c6', '#fc8452', '#ee6666', '#3ba272']

onMounted(async () => {
    const params = { current: 1, pageSize: 1 }
    const [spaceRes, appRes, svcRes, groupRes, aliasRes] = await Promise.all([
        apis.space.getSpaceList(params).catch(() => ({ total: 0 })),
        apis.application.getApplicationList(params).catch(() => ({ total: 0 })),
        apis.service.getServiceList(params).catch(() => ({ total: 0 })),
        request.basic.get('/api/v1/service-groups', params).catch(() => ({ total: 0 })),
        request.basic.get('/api/v1/service-aliases', params).catch(() => ({ total: 0 })),
    ])

    counts.spaces = spaceRes.total || 0
    counts.applications = appRes.total || 0
    counts.services = svcRes.total || 0
    counts.serviceGroups = groupRes.total || 0
    counts.serviceAliases = aliasRes.total || 0

    const policyResults = await Promise.all(POLICY_META.map((p) => p.fetch(params).catch(() => ({ total: 0 }))))
    policyResults.forEach((res, i) => {
        policyCounts[POLICY_META[i].key] = res.total || 0
    })
})

const statCards = computed(() => [
    {
        key: 'spaces',
        title: t('pages.dashboard.spaces'),
        value: counts.spaces,
        icon: markRaw(DatabaseOutlined),
        color: 'blue',
        path: '/space/list',
        span: 4,
    },
    {
        key: 'applications',
        title: t('pages.dashboard.applications'),
        value: counts.applications,
        icon: markRaw(AppstoreOutlined),
        color: 'green',
        path: '/resource/application',
        span: 5,
    },
    {
        key: 'services',
        title: t('pages.dashboard.services'),
        value: counts.services,
        icon: markRaw(CloudServerOutlined),
        color: 'purple',
        path: '/resource/service',
        span: 5,
    },
    {
        key: 'serviceGroups',
        title: t('pages.dashboard.serviceGroups'),
        value: counts.serviceGroups,
        icon: markRaw(ClusterOutlined),
        color: 'orange',
        path: '',
        span: 5,
    },
    {
        key: 'serviceAliases',
        title: t('pages.dashboard.serviceAliases'),
        value: counts.serviceAliases,
        icon: markRaw(BranchesOutlined),
        color: 'cyan',
        path: '',
        span: 5,
    },
])

const pieChartOptions = computed(() => ({
    tooltip: { trigger: 'item', formatter: '{b}: {c} ({d}%)' },
    legend: { orient: 'vertical', left: 'left', top: 'middle' },
    series: [
        {
            type: 'pie',
            radius: ['40%', '70%'],
            center: ['60%', '50%'],
            avoidLabelOverlap: false,
            itemStyle: { borderRadius: 6, borderColor: isDark.value ? '#141722' : '#ffffff', borderWidth: 2 },
            label: { show: false },
            emphasis: { label: { show: true, fontSize: 14, fontWeight: 'bold' } },
            data: POLICY_META.map((p, i) => ({
                name: t(`pages.dashboard.policies.${p.key}`),
                value: policyCounts[p.key],
                itemStyle: { color: COLORS[i] },
            })),
        },
    ],
}))

const barChartOptions = computed(() => ({
    tooltip: { trigger: 'axis' },
    grid: { left: '3%', right: '4%', bottom: '3%', containLabel: true },
    xAxis: {
        type: 'category',
        data: [
            t('pages.dashboard.spaces'),
            t('pages.dashboard.applications'),
            t('pages.dashboard.services'),
            t('pages.dashboard.serviceGroups'),
            t('pages.dashboard.serviceAliases'),
        ],
        axisLabel: { rotate: 0 },
    },
    yAxis: { type: 'value', minInterval: 1 },
    series: [
        {
            type: 'bar',
            data: [counts.spaces, counts.applications, counts.services, counts.serviceGroups, counts.serviceAliases],
            barWidth: 40,
            itemStyle: {
                color: {
                    type: 'linear',
                    x: 0,
                    y: 0,
                    x2: 0,
                    y2: 1,
                    colorStops: [
                        { offset: 0, color: '#9578ff' },
                        { offset: 1, color: '#7c5cfc' },
                    ],
                },
                borderRadius: [4, 4, 0, 0],
            },
        },
    ],
}))

function goTo(path) {
    router.push(path)
}
</script>

<style lang="less" scoped>
.dashboard {
    padding: 0;
}

.stat-card {
    --accent: #1677ff;
    --accent-rgb: 22, 119, 255;
    display: flex;
    align-items: center;
    gap: 14px;
    min-height: 96px;
    padding: 18px 20px;
    margin-bottom: 16px;
    border-radius: 10px;
    cursor: pointer;
    position: relative;
    overflow: hidden;
    background:
        radial-gradient(circle at 88% 12%, rgba(var(--accent-rgb), 0.16), transparent 40%),
        linear-gradient(180deg, rgba(var(--accent-rgb), 0.06), rgba(var(--accent-rgb), 0.02)),
        var(--color-bg-container, #fff);
    border: 1px solid rgba(var(--accent-rgb), 0.14);
    transition:
        transform 0.22s ease,
        box-shadow 0.22s ease,
        border-color 0.22s ease;

    &::before {
        content: '';
        position: absolute;
        top: 0;
        left: 0;
        width: 100%;
        height: 3px;
        background: linear-gradient(90deg, var(--accent), rgba(var(--accent-rgb), 0.25));
    }

    &:hover {
        transform: translateY(-3px);
        border-color: rgba(var(--accent-rgb), 0.4);
        box-shadow: 0 12px 30px rgba(var(--accent-rgb), 0.18);
    }

    &__icon {
        flex-shrink: 0;
        width: 46px;
        height: 46px;
        border-radius: 10px;
        display: flex;
        align-items: center;
        justify-content: center;
        font-size: 22px;
        color: var(--accent);
        background: rgba(var(--accent-rgb), 0.12);
    }

    &__body {
        min-width: 0;
    }

    &__value {
        font-size: 26px;
        font-weight: 700;
        line-height: 1.1;
        font-feature-settings: 'tnum';
        color: var(--color-text-primary);
    }

    &__title {
        font-size: 13px;
        font-weight: 500;
        margin-top: 4px;
        color: var(--color-text-secondary);
    }

    &--blue {
        --accent: #1677ff;
        --accent-rgb: 22, 119, 255;
    }
    &--green {
        --accent: #13c2c2;
        --accent-rgb: 19, 194, 194;
    }
    &--purple {
        --accent: #722ed1;
        --accent-rgb: 114, 46, 209;
    }
    &--orange {
        --accent: #fa8c16;
        --accent-rgb: 250, 140, 22;
    }
    &--cyan {
        --accent: #2f54eb;
        --accent-rgb: 47, 84, 235;
    }
}

.quick-link-card {
    text-align: center;
    cursor: pointer;
    transition: all 0.3s;
    margin-bottom: 16px;

    &:hover {
        box-shadow: var(--shadow-md);
        transform: translateY(-2px);
    }
}

.quick-link-icon {
    font-size: 32px;
    color: var(--color-primary);
    margin-bottom: 8px;
    transition: color 0.3s;
}

.quick-link-text {
    font-size: 14px;
    color: var(--color-text-secondary);
    transition: color 0.3s;
}

// 暗黑模式适配
html[data-theme='dark'],
:root[data-theme='dark'],
body[data-theme='dark'] {
    .stat-card {
        background:
            radial-gradient(circle at 88% 12%, rgba(var(--accent-rgb), 0.22), transparent 40%),
            linear-gradient(180deg, rgba(var(--accent-rgb), 0.1), rgba(var(--accent-rgb), 0.03)),
            var(--color-bg-container);
        border-color: rgba(var(--accent-rgb), 0.22);

        &__value {
            color: var(--color-text-primary);
        }

        &__title {
            color: var(--color-text-secondary);
        }

        &:hover {
            box-shadow: 0 12px 30px rgba(var(--accent-rgb), 0.28);
        }
    }

    .quick-link-card {
        &:hover {
            box-shadow: var(--shadow-glow);
        }
    }

    .quick-link-icon {
        color: var(--color-primary-hover);
    }

    .quick-link-text {
        color: var(--color-text-primary);
    }
}
</style>
