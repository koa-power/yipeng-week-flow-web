<template>
  <div class="main">
    <KPInfoCard :card-list="statistics" :xs="24" :sm="24" :md="12" :lg="6" :xl="6" border-radius="10px">
      <!-- 必须添加内容插槽，否则卡片内容区域会为空 -->
      <template #cardContent="{ card }">
        <div style="font-size: 30px; font-weight: bold; color: #1d2129">{{ card.number }}</div>
        <div style="font-size: 14px; color: #6b7280" v-html="card.message" />
      </template>
    </KPInfoCard>

    <el-row :gutter="30">
      <el-col :xs="24" :sm="24" :md="12" :lg="18" :xl="18">
        <el-card v-loading="planCompletionStatusLoading" shadow="hover" style="margin-bottom: 20px">
          <template #header>
            <div class="card-header">
              <span>本月计划完成情况</span>
            </div>
          </template>

          <div id="planCompletionStatus" style="height: 400px" />
        </el-card>

        <el-card v-loading="monthlyPlanAllocationLoading" shadow="hover" style="margin-bottom: 20px">
          <template #header>
            <div class="card-header">
              <span>本月计划拆分情况</span>
            </div>
          </template>
          <div id="monthlyPlanAllocation" style="height: 400px" />
        </el-card>
      </el-col>

      <el-col :xs="24" :sm="24" :md="12" :lg="6" :xl="6">
        <el-card v-loading="serviceLoading" shadow="hover" style="margin-bottom: 20px">
          <template #header>
            <div class="card-header">
              <span>服务监控</span>
              <span><el-switch v-model="openDynamicServer" inline-prompt active-text="开启" inactive-text="未开启" @click="handleSwitchStatus" /></span>
            </div>
          </template>

          <div style="height: 400px">
            <div class="left-right-layout">
              <div style="color: #adaeaf; font-size: 13px">OS</div>
              <div style="color: #484a4d; font-size: 12px">{{ (service.sys?.osName || "") + " / " + (service.sys?.osArch || "") }}</div>
            </div>

            <div class="left-right-layout">
              <div style="color: #adaeaf; font-size: 13px">CUP</div>
              <div style="color: #484a4d; font-size: 12px">{{ service.cpu?.all || "" }}</div>
            </div>
            <el-progress :percentage="Number((service.cpu?.all || '').replace('%', '')) || 0" color="#67C23A" :show-text="false" />
            <span style="color: #89898c; font-size: 12px">{{ service.cpu?.cpuNum || "" }}</span>

            <div class="left-right-layout">
              <div style="color: #adaeaf; font-size: 13px">系统内存</div>
              <div style="color: #484a4d; font-size: 12px">{{ service.mem?.usedRate || "" }}</div>
            </div>
            <el-progress :percentage="Number((service.mem?.usedRate || '').replace('%', '')) || 0" color="#67C23A" :show-text="false" />
            <span style="color: #89898c; font-size: 12px">({{ (service.mem?.used || "") + " / " + (service.mem?.total || "") }})</span>

            <div class="left-right-layout">
              <div style="color: #adaeaf; font-size: 13px">JVM内存</div>
              <div style="color: #484a4d; font-size: 12px">{{ service.jvm?.usedRate || "" }}</div>
            </div>
            <el-progress :percentage="Number((service.jvm?.usedRate || '').replace('%', '')) || 0" color="#67C23A" :show-text="false" />
            <span style="color: #89898c; font-size: 12px">({{ (service.jvm?.used || "") + " / " + (service.jvm?.total || "") }})</span>

            <div class="left-right-layout">
              <div style="color: #adaeaf; font-size: 13px">java名称</div>
              <div style="color: #484a4d; font-size: 12px">{{ service.jvm?.javaName }}</div>
            </div>

            <div class="left-right-layout">
              <div style="color: #adaeaf; font-size: 13px">java版本</div>
              <div style="color: #484a4d; font-size: 12px">{{ service.jvm?.javaVersion }}</div>
            </div>

            <div class="left-right-layout">
              <div style="color: #adaeaf; font-size: 13px">应用启动时间</div>
              <div style="color: #484a4d; font-size: 12px">{{ service.jvm?.javaStartTime }}</div>
            </div>

            <div class="left-right-layout">
              <div style="color: #adaeaf; font-size: 13px">应用运行时间</div>
              <div style="color: #484a4d; font-size: 12px">{{ service.jvm?.javaRunTime }}</div>
            </div>

            <div class="left-right-layout">
              <div style="color: #adaeaf; font-size: 13px">安装路径</div>
              <div style="color: #484a4d; font-size: 12px">{{ service.jvm?.javaPath }}</div>
            </div>
          </div>
        </el-card>

        <el-card v-loading="loginRecordLoading" shadow="hover" style="margin-bottom: 20px">
          <template #header>
            <div class="card-header">
              <span>登录记录</span>
            </div>
          </template>
          <el-scrollbar height="400px">
            <el-timeline>
              <el-timeline-item v-for="(item, index) in loginViveRecord" :key="index" :color="item.color" :hollow="item.hollow" :timestamp="item.loginDate">
                {{ item.body }}
              </el-timeline-item>
            </el-timeline>
          </el-scrollbar>
        </el-card>
      </el-col>
    </el-row>
  </div>
</template>

<script setup lang="ts">
import { onMounted, onUnmounted, reactive, ref } from "vue"
import { postJson } from "@/api/common"
import { splitMonthIntoWeeks } from "@/utils/kp/tool/date"
import { generateRandomColor } from "@//utils/kp/tool/color"
import { barChartByGroups, doughnutChart } from "@/utils/kp/tool/echarts"
import { CardItem } from "@/utils/kp/data/systemData"
import { projectCode, serverPath } from "@/utils/serverPath"
import dayjs from "dayjs"

//统计数据
const statistics = reactive<CardItem[]>([])

// 加载状态
const planCompletionStatusLoading = ref(true)
const monthlyPlanAllocationLoading = ref(true)
const loginRecordLoading = ref(true)
const serviceLoading = ref(false)
// 登录记录
const loginViveRecord = ref<Array<any>>([])
// 所有周
const weeksInJune = ref([{ title: "", start: "", end: "" }])
// 服务信息
const service = ref<any>({})
//是否开启动态监控服务
const openDynamicServer = ref<boolean>(false)
// 定时器引用：轮询定时器（3秒查一次）、自动停止定时器（5分钟后关闭）
let pollTimer: NodeJS.Timeout | null = null

onMounted(async () => {
  weeksInJune.value = splitMonthIntoWeeks(dayjs().year(), dayjs().month() + 1)
  queryService(true)
  await queryStatistics()
  await queryPlanCompletionStatus()
  await loginRecord()
  await queryMonthlyPlanAllocation()
})

// 组件卸载时清除所有定时器
onUnmounted(() => {
  if (pollTimer) {
    clearInterval(pollTimer)
    pollTimer = null
  }
})

/**
 * 查询统计信息
 */
const queryStatistics = async () => {
  const body = await postJson("/week/welcom/board/number", {}, serverPath.weekFlow)

  statistics.splice(0, statistics.length)

  statistics.push({
    title: "本月总月计划数",
    icon: "ep:calendar",
    iconColor: "#165DFF",
    iconBackgroundColor: "#E7EEFF",
    number: body.data.monthly.validTaskCount,
    message: "不含草稿及待审批计划"
  })

  statistics.push({
    title: "已完成月计划",
    icon: "fa-solid:check",
    iconColor: "#52C41A",
    iconBackgroundColor: "#EDF9E8",
    number: body.data.monthly.completedCount,
    message: `完成率 <span style="color: #13ce66">${body.data.monthly.validTaskCount === 0 ? 0 : Math.round((body.data.monthly.completedCount / body.data.monthly.validTaskCount) * 100)}%</span>`
  })

  statistics.push({
    title: "本月总周任务数",
    icon: "fa-solid:server",
    iconColor: "#165DFF",
    iconBackgroundColor: "#E7EEFF",
    number: body.data.week.totalTaskCount,
    message: "所有负责人拆分的任务数"
  })

  statistics.push({
    title: "已完成周任务数",
    icon: "fa-solid:check",
    iconColor: "#52C41A",
    iconBackgroundColor: "#EDF9E8",
    number: body.data.week.completedCount,
    message: `完成率 <span style="color: #13ce66">${body.data.week.totalTaskCount === 0 ? 0 : Math.round((body.data.week.completedCount / body.data.week.totalTaskCount) * 100)}%</span> `
  })
}

/**
 * 本月计划完成情况
 */
const queryPlanCompletionStatus = async () => {
  planCompletionStatusLoading.value = true
  const { data } = await postJson("/week/welcom/monthly/completion", {}, serverPath.weekFlow)

  const colors = ["#D0DFFF", "#DCF3D1"]
  let xdata: any[] = weeksInJune.value.map(week => week.title)
  // 1. 创建默认数据数组（所有周初始化为0）
  const totalTaskCountData = xdata.map(() => 0)
  const completedTaskCountData = xdata.map(() => 0)

  // 2. 如果接口返回了数据，更新对应周的数据
  if (data && Array.isArray(data)) {
    data.forEach(item => {
      // 找到当前周在xdata中的索引位置
      const index = xdata.indexOf(item.taskWeek)
      // 如果找到了对应索引（防止数据异常）
      if (index !== -1) {
        totalTaskCountData[index] = item.totalTaskCount || 0
        completedTaskCountData[index] = item.completedTaskCount || 0
      }
    })
  }

  // 3. 构建系列数据
  const series: any[] = [
    {
      name: "计划任务数",
      type: "bar",
      data: totalTaskCountData
    },
    {
      name: "已完成的任务数",
      type: "bar",
      data: completedTaskCountData
    }
  ]

  // 渲染图表
  barChartByGroups("planCompletionStatus", colors, "个", xdata, series)
  planCompletionStatusLoading.value = false
}

/**
 * 本月计划拆分情况
 */
const queryMonthlyPlanAllocation = async () => {
  monthlyPlanAllocationLoading.value = true
  const { data } = await postJson("/week/welcom/monthly/split", {}, serverPath.weekFlow)

  const chartData = data.map(monthly => ({
    name: monthly.taskName, // 月计划的任务名称
    value: monthly.taskCount // 默认未拆分，数量为0
  }))

  doughnutChart("monthlyPlanAllocation", "本月计划拆分情况", 15, 320, chartData)
  monthlyPlanAllocationLoading.value = false
}

/**
 * 查询登录记录
 */
const loginRecord = async () => {
  loginRecordLoading.value = true
  const loginRecord = await postJson("/auth/welcome/login/record", { projectCode: projectCode })
  if (!loginRecord.success) return
  loginViveRecord.value = loginRecord.data
  loginViveRecord.value.forEach((item: any) => {
    item.color = generateRandomColor()
    item.hollow = true
  })
  loginRecordLoading.value = false
}

/**
 * 查询服务器信息
 */
const queryService = async (isLoading: boolean) => {
  if (isLoading) serviceLoading.value = true
  const { data } = await postJson("/open/server/system/message", {}, serverPath.weekFlow)
  service.value = data ?? {}
  if (isLoading) serviceLoading.value = false
}

/**
 * 处理服务监控开关状态切换
 */
const handleSwitchStatus = () => {
  if (openDynamicServer.value) {
    queryService(false)
    pollTimer = setInterval(() => {
      queryService(false)
    }, 3000)
  } else {
    if (pollTimer) {
      clearInterval(pollTimer)
      pollTimer = null
    }
  }
}
</script>

<style lang="scss" scoped>
.left-right-layout {
  display: flex;
  justify-content: space-between;
  padding-top: 14px;
}
.card-header {
  display: flex;
  justify-content: space-between; // 左右布局（替代原 left-right-layout）
  align-items: center; // 关键：让标题文字和开关垂直居中对齐
  height: 20px; // 固定标题栏高度（可根据设计调整，如 36px/44px）
  line-height: 20px; // 文字行高与容器高度一致，避免文字垂直偏移
}
</style>
