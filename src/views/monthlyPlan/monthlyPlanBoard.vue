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
            <VueDraggableNext v-model="monthlyPlan[3]" group="taskGroup" ghost-class="ghost" class="draggable-list" @end="handleDragEnd">
              <div v-for="monthly in monthlyPlan[3]" :key="monthly.monthlyId" v-loading="monthlyLoading[monthly.monthlyId]" :data-id="monthly.monthlyId" :data-status="monthly.status" class="body_list">
                <p class="title">
                  {{ monthly.taskName }}
                  <!--                <span>{{ monthly.taskName }}</span>
                <span>
                  <KPButton :content="(weekPlan[monthly.monthlyId] ?? []).length === 0 ? '展开' : '收起'" :icon="(weekPlan[monthly.monthlyId] ?? []).length === 0 ? 'fa-solid:chevron-down' : 'fa-solid:chevron-up'" type="success" button-style="font-size:20px;color: #9ca3af" link  @click="handleExpand(monthly.monthlyId)" />
                </span>-->
                </p>
                <p class="describe">
                  <span>{{ monthly.projectName }}</span>
                </p>
                <p class="describe">{{ monthly.taskDescribe }}</p>

                <p class="foot">
                  <IconifyIconOnline icon="ep:calendar" style="margin-right: 5px" />
                  {{ monthly.startDate + " 至 " + monthly.endDate }}

                  <IconifyIconOnline icon="ep:wind-power" style="margin-right: 5px; margin-left: 30px" />
                  优先级：
                  <el-tag v-if="monthly.priority === 1" type="danger" size="small" round style="margin-left: 5px">紧急</el-tag>
                  <el-tag v-if="monthly.priority === 2" type="warning" size="small" round style="margin-left: 5px">高</el-tag>
                  <el-tag v-if="monthly.priority === 3" type="primary" size="small" round style="margin-left: 5px">中</el-tag>
                  <el-tag v-if="monthly.priority === 4" type="info" size="small" round style="margin-left: 5px">低</el-tag>
                  <el-tag v-if="monthly.priority === 5" type="info" size="small" round style="margin-left: 5px">规划调研</el-tag>
                </p>
                <p class="foot_head">
                  <span class="head">
                    <KPAvatar v-for="(user, userIndex) in monthly.userList" :key="userIndex" size="small" :src="user.avatar ? user.avatar : Avatar" shape="circle" />
                  </span>
                  <span>
                    完成率：
                    <strong style="color: #13ce66">{{ monthly.progress }}%</strong>
                  </span>
                </p>

                <div v-for="week in weekPlan[monthly.monthlyId]" :key="week.weeklyId" class="sub_plan" v-motion-slide-top>
                  <p class="subTitle">{{ week.taskTitle }}</p>
                  <p class="subTitle">{{ week.taskDescribe }}</p>

                  <p class="subTitle">
                    <span style="display: flex; align-items: center">
                      <IconifyIconOnline icon="ri:hourglass-fill" />
                      状态：
                      <el-tag v-if="week.taskStatus === 1" type="info" round style="margin-left: 5px">未开始</el-tag>
                      <el-tag v-if="week.taskStatus === 2" type="primary" round style="margin-left: 5px">进行中</el-tag>
                      <el-tag v-if="week.taskStatus === 3" type="success" round style="margin-left: 5px">已完成</el-tag>
                      <el-tag v-if="week.taskStatus === 4" type="warning" round style="margin-left: 5px">废弃</el-tag>
                    </span>

                    <span>
                      <KPAvatar size="small" :src="week.avatar ? week.avatar : Avatar" shape="circle" :avatar-message="week.realName" />
                    </span>
                  </p>
                </div>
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
            <VueDraggableNext v-model="monthlyPlan[5]" group="taskGroup" ghost-class="ghost" class="draggable-list" @end="handleDragEnd">
              <div v-for="monthly in monthlyPlan[5]" :key="monthly.monthlyId" v-loading="monthlyLoading[monthly.monthlyId]" :data-id="monthly.monthlyId" :data-status="monthly.status" class="body_list">
                <p class="title">
                  <span>{{ monthly.taskName }}</span>
                  <span>
                    <KPButton :content="(weekPlan[monthly.monthlyId] ?? []).length === 0 ? '展开' : '收起'" :icon="(weekPlan[monthly.monthlyId] ?? []).length === 0 ? 'fa-solid:chevron-down' : 'fa-solid:chevron-up'" type="success" button-style="font-size:20px;color: #9ca3af;" link @click="handleExpand(monthly.monthlyId)" />
                  </span>
                </p>
                <p class="describe">
                  <span>{{ monthly.projectName }}</span>
                </p>
                <p class="describe">{{ monthly.taskDescribe }}</p>

                <p class="foot">
                  <IconifyIconOnline icon="ep:calendar" style="margin-right: 5px" />
                  {{ monthly.startDate + " 至 " + monthly.endDate }}

                  <IconifyIconOnline icon="ep:wind-power" style="margin-right: 5px; margin-left: 30px" />
                  优先级：
                  <el-tag v-if="monthly.priority === 1" type="danger" size="small" round style="margin-left: 5px">紧急</el-tag>
                  <el-tag v-if="monthly.priority === 2" type="warning" size="small" round style="margin-left: 5px">高</el-tag>
                  <el-tag v-if="monthly.priority === 3" type="primary" size="small" round style="margin-left: 5px">中</el-tag>
                  <el-tag v-if="monthly.priority === 4" type="info" size="small" round style="margin-left: 5px">低</el-tag>
                  <el-tag v-if="monthly.priority === 5" type="info" size="small" round style="margin-left: 5px">规划调研</el-tag>
                </p>
                <p class="foot_head">
                  <span class="head">
                    <KPAvatar v-for="(user, userIndex) in monthly.userList" :key="userIndex" size="small" :src="user.avatar ? user.avatar : Avatar" shape="circle" />
                  </span>
                  <span>
                    完成率：
                    <strong style="color: #13ce66">{{ monthly.progress }}%</strong>
                  </span>
                </p>

                <div v-for="week in weekPlan[monthly.monthlyId]" :key="week.weeklyId" class="sub_plan" v-motion-slide-top>
                  <p class="subTitle">{{ week.taskTitle }}</p>
                  <p class="subTitle">{{ week.taskDescribe }}</p>

                  <p class="subTitle">
                    <span style="display: flex; align-items: center">
                      <IconifyIconOnline icon="ri:hourglass-fill" />
                      状态：
                      <el-tag v-if="week.taskStatus === 1" type="info" round style="margin-left: 5px">未开始</el-tag>
                      <el-tag v-if="week.taskStatus === 2" type="primary" round style="margin-left: 5px">进行中</el-tag>
                      <el-tag v-if="week.taskStatus === 3" type="success" round style="margin-left: 5px">已完成</el-tag>
                      <el-tag v-if="week.taskStatus === 4" type="warning" round style="margin-left: 5px">废弃</el-tag>
                    </span>

                    <span>
                      <KPAvatar size="small" :src="week.avatar ? week.avatar : Avatar" shape="circle" :avatar-message="week.realName" />
                    </span>
                  </p>
                </div>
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
            <VueDraggableNext v-model="monthlyPlan[6]" group="taskGroup" ghost-class="ghost" class="draggable-list" @end="handleDragEnd">
              <div v-for="monthly in monthlyPlan[6]" :key="monthly.monthlyId" v-loading="monthlyLoading[monthly.monthlyId]" :data-id="monthly.monthlyId" :data-status="monthly.status" class="body_list">
                <p class="title">
                  <span>{{ monthly.taskName }}</span>
                  <span>
                    <KPButton :content="(weekPlan[monthly.monthlyId] ?? []).length === 0 ? '展开' : '收起'" :icon="(weekPlan[monthly.monthlyId] ?? []).length === 0 ? 'fa-solid:chevron-down' : 'fa-solid:chevron-up'" type="success" button-style="font-size:20px;color: #9ca3af" link @click="handleExpand(monthly.monthlyId)" />
                  </span>
                </p>
                <p class="describe">
                  <span>{{ monthly.projectName }}</span>
                </p>
                <p class="describe">{{ monthly.taskDescribe }}</p>

                <p class="foot">
                  <IconifyIconOnline icon="ep:calendar" style="margin-right: 5px" />
                  {{ monthly.startDate + " 至 " + monthly.endDate }}

                  <IconifyIconOnline icon="ep:wind-power" style="margin-right: 5px; margin-left: 30px" />
                  优先级：
                  <el-tag v-if="monthly.priority === 1" type="danger" size="small" round style="margin-left: 5px">紧急</el-tag>
                  <el-tag v-if="monthly.priority === 2" type="warning" size="small" round style="margin-left: 5px">高</el-tag>
                  <el-tag v-if="monthly.priority === 3" type="primary" size="small" round style="margin-left: 5px">中</el-tag>
                  <el-tag v-if="monthly.priority === 4" type="info" size="small" round style="margin-left: 5px">低</el-tag>
                  <el-tag v-if="monthly.priority === 5" type="info" size="small" round style="margin-left: 5px">规划调研</el-tag>
                </p>
                <p class="foot_head">
                  <span class="head">
                    <KPAvatar v-for="(user, userIndex) in monthly.userList" :key="userIndex" size="small" :src="user.avatar ? user.avatar : Avatar" shape="circle" />
                  </span>
                  <span>
                    完成率：
                    <strong style="color: #13ce66">{{ monthly.progress }}%</strong>
                  </span>
                </p>

                <div v-for="week in weekPlan[monthly.monthlyId]" :key="week.weeklyId" class="sub_plan" v-motion-slide-top>
                  <p class="subTitle">{{ week.taskTitle }}</p>
                  <p class="subTitle">{{ week.taskDescribe }}</p>

                  <p class="subTitle">
                    <span style="display: flex; align-items: center">
                      <IconifyIconOnline icon="ri:hourglass-fill" />
                      状态：
                      <el-tag v-if="week.taskStatus === 1" type="info" round style="margin-left: 5px">未开始</el-tag>
                      <el-tag v-if="week.taskStatus === 2" type="primary" round style="margin-left: 5px">进行中</el-tag>
                      <el-tag v-if="week.taskStatus === 3" type="success" round style="margin-left: 5px">已完成</el-tag>
                      <el-tag v-if="week.taskStatus === 4" type="warning" round style="margin-left: 5px">废弃</el-tag>
                    </span>

                    <span>
                      <KPAvatar size="small" :src="week.avatar ? week.avatar : Avatar" shape="circle" :avatar-message="week.realName" />
                    </span>
                  </p>
                </div>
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
import Avatar from "@/assets/user.png"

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
const monthlyPlan = ref<{ 3: any[]; 5: any[]; 6: any[] }>({ 3: [], 5: [], 6: [] })
//等待框
const loading = ref(false)
//待处理数
const notStartedCount = ref(0)
//进行中数
const inProgressCount = ref(0)
//已完成的数
const completedCount = ref(0)
//周计划数据
const weekPlan = ref<Record<string, any[]>>({})
//月计划等待框
const monthlyLoading = ref<Record<string, boolean>>({})

onMounted(async () => {
  await queryList(true)
})

const queryList = async (isLoading: boolean) => {
  if (isLoading) loading.value = true
  eventBus.emit("tableQueryList")
  const { data } = await postJson("/week/monthly/report/list/group/status", removeEmptyAndNull(queryParams), serverPath.weekFlow)
  monthlyPlan.value = { 3: data[3] ?? [], 5: data[5] ?? [], 6: data[6] ?? [] }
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
  let monthlyId = item.id
  if (!monthlyId) {
    message("未获取到任务ID，操作失败", { type: "error" })
    return
  }

  //移动的数据
  let foundTask = null
  //移动后的状态
  let status = 0

  for (const statuss of [3, 5, 6] as const) {
    foundTask = monthlyPlan.value[statuss].find(
      task => task.monthlyId.toString() === monthlyId // 确保类型一致
    )
    if (foundTask) {
      status = statuss
      break
    }
  }
  if (item.status.toString() === status.toString()) {
    message("同层级禁止移动", { type: "warning" })
    await queryList(false)
    return
  }
  if (status.toString() === "3") {
    message("禁止移动回待处理", { type: "warning" })
    await queryList(false)
    return
  }
  await postJson("/week/monthly/report/update/move/status", { monthlyId: foundTask.monthlyId, status: status }, serverPath.weekFlow)
  await queryList(false)
}

/**
 * 查询统计信息
 */
const queryStatistics = async () => {
  const body = await postJson("/week/monthly/statistics/board/number", removeEmptyAndNull(queryParams), serverPath.weekFlow)

  notStartedCount.value = body.data.notStartedCount
  inProgressCount.value = body.data.inProgressCount
  completedCount.value = body.data.completedCount
  statistics.splice(0, statistics.length)

  statistics.push({
    title: "本月计划数",
    icon: "ep:calendar",
    iconColor: "#165DFF",
    iconBackgroundColor: "#E7EEFF",
    number: body.data.validTaskCount,
    message: "不含草稿及待审批任务"
  })

  statistics.push({
    title: "待处理的计划",
    icon: "ep:clock",
    iconColor: "#FAAD14",
    iconBackgroundColor: "#FEF7E7",
    number: body.data.notStartedCount,
    message: "拆分后自动变为进行中"
  })

  statistics.push({
    title: "进行中计划",
    icon: "ep:loading",
    iconColor: "#165DFF",
    iconBackgroundColor: "#E7EEFF",
    number: body.data.inProgressCount,
    message: "工作中的计划"
  })

  statistics.push({
    title: "已完成计划",
    icon: "fa-solid:check",
    iconColor: "#52C41A",
    iconBackgroundColor: "#EDF9E8",
    number: body.data.completedCount,
    message: "需要负责人手动拖拽完成"
  })

  statistics.push({
    title: "延期计划",
    icon: "fa-solid:exclamation-triangle",
    iconColor: "#FF4D4F",
    iconBackgroundColor: "#FFEDED",
    number: body.data.overdueCount,
    message: "过时未完成"
  })
}

/**
 * 展开或者关闭周计划
 * @param monthlyId
 */
const handleExpand = async (monthlyId: string) => {
  monthlyLoading.value[monthlyId] = true
  if ((weekPlan.value[monthlyId] ?? []).length === 0) {
    Object.keys(weekPlan.value).forEach(key => (weekPlan.value[key] = []))
    const { data } = await postJson("/week/weekly/palan/list", { monthlyId: monthlyId, orderBy: "taskPriority asc" }, serverPath.weekFlow)
    weekPlan.value[monthlyId] = data ?? []
  } else {
    Object.keys(weekPlan.value).forEach(key => (weekPlan.value[key] = []))
  }
  monthlyLoading.value[monthlyId] = false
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
  margin-bottom: 10px;
  border-radius: 7px;
  transition: border-color 0.3s ease;

  .title {
    color: #1d2129;
    font-size: 14px;
    letter-spacing: 1px;
    gap: 8px; /* 头像之间的间距 */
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

  .foot_head {
    color: #1d2129;
    font-size: 14px;
    display: flex;
    justify-content: space-between;
    margin-top: 10px;

    .head {
      display: flex; /* 启用Flex布局 */
      gap: 3px; /* 头像之间的间距 */
      flex-wrap: wrap; /* 当空间不足时自动换行 */
      justify-content: space-between;
    }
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

.sub_plan {
  background-color: #f9fafb;
  padding: 10px;
  border-radius: 10px;
  margin-top: 10px;

  .subTitle {
    color: #1d2129;
    font-size: 12px;
    letter-spacing: 1px;
    gap: 8px; /* 头像之间的间距 */
    display: flex;
    justify-content: space-between;
    margin-top: 6px;
  }
}
/*
:deep(.el-scrollbar__wrap) {
  overflow-y: hidden; !* 隐藏横向滚动条 *!
}

:deep(.el-scrollbar__thumb) {
  background: transparent; !* 设置滚动条颜色为透明 *!
}*/
</style>
