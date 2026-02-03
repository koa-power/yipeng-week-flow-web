<template>
  <div class="main">
    <KPTableQuery :event-bus="eventBus" :query-params="queryParams" exclude="planTime" query-height="180px" border-radius="10px">
      <KPDatePicker v-model="queryParams.planTime" value-format="YYYY-MM" label="月计划时间" type="month" :span="6" @change="kpSelectChange(eventBus, queryParams)" />
    </KPTableQuery>

    <KPInfoCard :card-list="statistics" :span="5" border-radius="10px">
      <!-- 必须添加内容插槽，否则卡片内容区域会为空 -->
      <template #cardContent="{ card }">
        <div style="font-size: 30px; font-weight: bold; color: #1d2129">{{ card.number }}</div>
        <div style="font-size: 14px; color: #6b7280" v-html="card.message" />
      </template>
    </KPInfoCard>

    <el-row :gutter="25">
      <el-col :span="8">
        <el-card v-loading="loading" class="body_card" shadow="hover">
          <template #header>
            <div class="card-header">
              <div class="card-header-left">
                <div class="rounded-full bg-warning" />
                <span>待处理</span>
              </div>
              <span class="card-header-right bg-warning">{{ notStartedCount }}</span>
            </div>
          </template>

          <el-scrollbar class="draggable-list">
            <VueDraggableNext v-model="myWeekPlan[1]" group="taskGroup" ghost-class="ghost" class="draggable-list" @end="handleDragEnd">
              <div v-for="week in myWeekPlan[1]" :key="week.weeklyId" :data-id="week.weeklyId" :data-status="week.taskStatus" class="body_list">
                <p class="title">
                  <span>{{ week.taskTitle }}</span>
                </p>
                <p class="describe">
                  <span>所属计划：{{ week.taskName }}</span>
                </p>
                <p class="describe">{{ week.taskDescribe }}</p>

                <p class="foot">
                  <IconifyIconOnline icon="ep:calendar" style="margin-right: 5px" />
                  {{ week.taskStartDate + " 至 " + week.taskEndDate }}
                  <IconifyIconOnline icon="ep:wind-power" style="margin-right: 5px; margin-left: 30px" />
                  优先级：
                  <el-tag v-if="week.taskPriority === 1" type="danger" size="small" round style="margin-left: 5px">紧急</el-tag>
                  <el-tag v-if="week.taskPriority === 2" type="warning" size="small" round style="margin-left: 5px">高</el-tag>
                  <el-tag v-if="week.taskPriority === 3" type="primary" size="small" round style="margin-left: 5px">中</el-tag>
                  <el-tag v-if="week.taskPriority === 4" type="info" size="small" round style="margin-left: 5px">低</el-tag>
                </p>
              </div>
            </VueDraggableNext>
          </el-scrollbar>
        </el-card>
      </el-col>
      <el-col :span="8">
        <el-card v-loading="loading" class="body_card" shadow="hover">
          <template #header>
            <div class="card-header">
              <div class="card-header-left">
                <div class="rounded-full bg-primary" />
                <span>进行中</span>
              </div>
              <span class="card-header-right bg-primary">{{ inProgressCount }}</span>
            </div>
          </template>

          <el-scrollbar class="draggable-list">
            <VueDraggableNext v-model="myWeekPlan[2]" group="taskGroup" ghost-class="ghost" class="draggable-list" @end="handleDragEnd">
              <div v-for="week in myWeekPlan[2]" :key="week.weeklyId" :data-id="week.weeklyId" :data-status="week.taskStatus" class="body_list">
                <p class="title">
                  <span>{{ week.taskTitle }}</span>
                </p>
                <p class="describe">
                  <span>所属计划：{{ week.taskName }}</span>
                </p>
                <p class="describe">{{ week.taskDescribe }}</p>

                <p class="foot">
                  <IconifyIconOnline icon="ep:calendar" style="margin-right: 5px" />
                  {{ week.taskStartDate + " 至 " + week.taskEndDate }}
                  <IconifyIconOnline icon="ep:wind-power" style="margin-right: 5px; margin-left: 30px" />
                  优先级：
                  <el-tag v-if="week.taskPriority === 1" type="danger" size="small" round style="margin-left: 5px">紧急</el-tag>
                  <el-tag v-if="week.taskPriority === 2" type="warning" size="small" round style="margin-left: 5px">高</el-tag>
                  <el-tag v-if="week.taskPriority === 3" type="primary" size="small" round style="margin-left: 5px">中</el-tag>
                  <el-tag v-if="week.taskPriority === 4" type="info" size="small" round style="margin-left: 5px">低</el-tag>
                </p>
              </div>
            </VueDraggableNext>
          </el-scrollbar>
        </el-card>
      </el-col>
      <el-col :span="8">
        <el-card v-loading="loading" class="body_card" shadow="hover">
          <template #header>
            <div class="card-header">
              <div class="card-header-left">
                <div class="rounded-full bg-success" />
                <span>已完成</span>
              </div>
              <span class="card-header-right bg-success">{{ completedCount }}</span>
            </div>
          </template>

          <el-scrollbar class="draggable-list">
            <VueDraggableNext v-model="myWeekPlan[3]" group="taskGroup" ghost-class="ghost" class="draggable-list" @end="handleDragEnd">
              <div v-for="week in myWeekPlan[3]" :key="week.weeklyId" :data-id="week.weeklyId" :data-status="week.taskStatus" class="body_list">
                <p class="title">
                  <span>{{ week.taskTitle }}</span>
                </p>
                <p class="describe">
                  <span>所属计划：{{ week.taskName }}</span>
                </p>
                <p class="describe">任务描述：{{ week.taskDescribe }}</p>

                <p class="foot">
                  <IconifyIconOnline icon="ep:calendar" style="margin-right: 5px" />
                  {{ week.taskStartDate + " 至 " + week.taskEndDate }}
                  <IconifyIconOnline icon="ep:wind-power" style="margin-right: 5px; margin-left: 30px" />
                  优先级：
                  <el-tag v-if="week.taskPriority === 1" type="danger" size="small" round style="margin-left: 5px">紧急</el-tag>
                  <el-tag v-if="week.taskPriority === 2" type="warning" size="small" round style="margin-left: 5px">高</el-tag>
                  <el-tag v-if="week.taskPriority === 3" type="primary" size="small" round style="margin-left: 5px">中</el-tag>
                  <el-tag v-if="week.taskPriority === 4" type="info" size="small" round style="margin-left: 5px">低</el-tag>
                </p>
              </div>
            </VueDraggableNext>
          </el-scrollbar>
        </el-card>
      </el-col>
    </el-row>
  </div>
</template>

<script setup lang="ts">
import { onMounted, reactive, ref } from "vue"
import mitt from "mitt"
import { CardItem } from "@/utils/kp/data/systemData"
import { serverPath } from "@/utils/serverPath"
import { now } from "@/utils/kp/tool/date"
import { kpSelectChange } from "@/utils/kp/tool/list"
import { removeEmptyAndNull } from "@/utils/kp/tool/json"
import { postJson } from "@/api/common"
import { VueDraggableNext } from "vue-draggable-next"
import type { SortableEvent } from "sortablejs"
import { message } from "@/utils/message"

/**
 * 搜索内容
 */
const queryParams = reactive({
  planTime: now("YYYY-MM") as string // 使用类型断言
})

// 创建事件总线实例
const eventBus = mitt()
//统计数据
const statistics = reactive<CardItem[]>([])
// 本月我的月计划
const myWeekPlan = ref<{ 1: any[]; 2: any[]; 3: any[] }>({ 1: [], 2: [], 3: [] })
//等待框
const loading = ref(false)
//待处理数
const notStartedCount = ref(0)
//进行中数
const inProgressCount = ref(0)
//已完成的数
const completedCount = ref(0)

onMounted(async () => {
  await queryList(true)
})

const queryList = async (isLoading: boolean) => {
  if (isLoading) loading.value = true
  eventBus.emit("tableQueryList")
  const { data } = await postJson("/week/weekly/palan/my/list/status", removeEmptyAndNull(queryParams), serverPath.weekFlow)
  myWeekPlan.value = { 1: data[1] ?? [], 2: data[2] ?? [], 3: data[3] ?? [] }
  await queryStatistics()
  eventBus.emit("queryListSuccess")
  if (isLoading) loading.value = false
}

/**
 * 移动
 * @param evt - 拖拽事件对象
 */
const handleDragEnd = async (evt: SortableEvent) => {
  // 检查是否有实际移动
  if (evt.oldIndex === undefined || evt.newIndex === undefined) return

  if (evt.oldIndex === evt.newIndex && evt.from === evt.to) {
    // console.log("任务未发生实际移动，终止操作")
    return
  }

  let item = (evt.item as HTMLElement).dataset
  let weeklyId = item.id
  if (!weeklyId) {
    message("未获取到任务ID，操作失败", { type: "error" })
    return
  }

  //移动的数据
  let foundTask = null
  //移动后的状态
  let status = 0

  for (const statuss of [1, 2, 3] as const) {
    foundTask = myWeekPlan.value[statuss].find(
      task => task.weeklyId.toString() === weeklyId // 确保类型一致
    )
    if (foundTask) {
      status = statuss
      break
    }
  }
  if (item.status.toString() === status.toString()) {
    message("同层级禁止移动", { type: "warning" })
    return
  }
  await postJson("/week/weekly/palan/update/move/status", { weeklyId: foundTask.weeklyId, taskStatus: status }, serverPath.weekFlow)
  await queryList(false)
}

/**
 * 查询统计信息
 */
const queryStatistics = async () => {
  const body = await postJson("/week/weekly/palan/statistics/my/number", removeEmptyAndNull(queryParams), serverPath.weekFlow)

  notStartedCount.value = body.data.notStartedCount
  inProgressCount.value = body.data.inProgressCount
  completedCount.value = body.data.completedCount
  statistics.splice(0, statistics.length)

  statistics.push({
    title: "总任务数",
    icon: "fa-solid:server",
    iconColor: "#165DFF",
    iconBackgroundColor: "#E7EEFF",
    number: body.data.totalTaskCount,
    message: "全部任务数"
  })

  statistics.push({
    title: "待处理",
    icon: "ep:clock",
    iconColor: "#FAAD14",
    iconBackgroundColor: "#FEF7E7",
    number: body.data.notStartedCount,
    message: "未开始任务数"
  })

  statistics.push({
    title: "进行中",
    icon: "ep:loading",
    iconColor: "#165DFF",
    iconBackgroundColor: "#E7EEFF",
    number: body.data.inProgressCount,
    message: "进行任务数"
  })

  statistics.push({
    title: "已完成",
    icon: "fa-solid:check",
    iconColor: "#52C41A",
    iconBackgroundColor: "#EDF9E8",
    number: body.data.completedCount,
    message: "已完成任务数"
  })

  statistics.push({
    title: "已废弃",
    icon: "fa-solid:ban",
    iconColor: "#6B7280",
    iconBackgroundColor: "#E5E7EB",
    number: body.data.abandonedCount,
    message: "废弃任务数"
  })
}

/**
 * 生产者 对外授权
 */
// 查询列表
eventBus.on("queryList", () => {
  queryList(true)
})
</script>

<style lang="scss" scoped>
.body_card {
  margin-top: 10px;
  border-radius: 10px;
}

.card-header {
  display: flex;
  align-items: center;
  gap: 10px;
  justify-content: space-between;
}

.card-header-left {
  display: flex;
  align-items: center;
  gap: 10px;
}
.rounded-full {
  width: 13px;
  height: 13px;
  border-radius: 50%;
}
.card-header-right {
  color: white; /* 增加文字白色，确保对比 */
  padding: 1px 8px; /* 上下窄、左右宽的内边距，形成椭圆感 */
  border-radius: 10px; /* 大圆角，接近椭圆效果 */
  font-size: 14px; /* 调整字体大小适配 */
  text-align: center; /* 文字居中 */
}
.bg-warning {
  background-color: #faad14;
}
.bg-primary {
  background-color: #2e6cfa;
}
.bg-success {
  background-color: #52c41a;
}

.body_list {
  border: #edf0f2 1.5px solid;
  padding: 10px 10px;
  border-radius: 7px;
  transition: border-color 0.3s ease;
  margin-bottom: 10px;

  .title {
    color: #1d2129;
    font-size: 14px;
    letter-spacing: 1px;
    display: flex;
    justify-content: space-between;
  }

  .describe {
    color: #6b7280;
    font-size: 13px;
    letter-spacing: 1px;
    margin-top: 3px;
  }

  .foot {
    color: #1d2129;
    font-size: 12px;
    margin-top: 5px;
    display: flex; /* 设置为 Flex 容器，子元素会默认在一行排列 */
    align-items: center; /* 垂直居中对齐，让图标和文字在垂直方向上居中 */
  }
}

.body_list:hover {
  border: #93b2fa 1.5px solid;
  cursor: pointer;
}
.draggable-list {
  height: calc(100vh - 443px);
}

.ghost {
  opacity: 0.8;
  border: 1px solid #2e6cfa;
  transform: scale(1.02);
  box-shadow: 0 8px 16px rgba(0, 0, 0, 0.12);
  background-color: rgba(255, 255, 255, 0.95);
  transition: all 0.2s ease;
  cursor: grabbing;
}
/*
:deep(.el-scrollbar__wrap) {
  overflow-y: hidden; !* 隐藏横向滚动条 *!
}

:deep(.el-scrollbar__thumb) {
  background: transparent; !* 设置滚动条颜色为透明 *!
}*/
</style>
