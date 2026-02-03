<template>
  <div class="main">
    <KPTableQuery :event-bus="eventBus" :query-params="queryParams" exclude="planTime" query-height="180px" border-radius="10px">
      <KPDatePicker v-model="queryParams.planTime" value-format="YYYY-MM" label="月计划时间" type="month" :span="6" @change="kpSelectChange(eventBus, queryParams)" />
    </KPTableQuery>

    <el-card v-if="myMonthlyPlan.length === 0" v-loading="loading" class="body_card" shadow="hover" style="height: calc(100vh - 180px)">
      <el-empty description="本月无分配的月计划、尽情摸鱼吧" style="height: calc(100vh - 180px)" />
    </el-card>

    <template v-else>
      <el-collapse v-model="activeNames" v-loading="loading" style="border-radius: 10px; overflow: hidden">
        <el-collapse-item name="item1">
          <template #title>
            <span style="font-size: 17px; margin-left: 20px; font-weight: 600; display: flex; align-items: center; gap: 8px">
              <IconifyIconOnline icon="ri:calendar-check-fill" style="display: inline-block; color: #165dff" />
              本月分配给我的所有计划
            </span>
          </template>

          <div style="margin: 10px 20px 10px 20px">
            <div v-for="(monthlyPlan, index) in myMonthlyPlan" :key="index" class="body_list">
              <p class="title">
                <span>{{ monthlyPlan.taskName }}</span>
                <span>{{ monthlyPlan.projectName }}</span>
              </p>
              <p class="describe">{{ monthlyPlan.taskDescribe }}</p>
              <p class="foot">
                <IconifyIconOnline icon="ep:calendar" style="margin-right: 5px" />
                {{ monthlyPlan.startDate + " 至 " + monthlyPlan.endDate }}
                <IconifyIconOnline icon="ri:user-add-line" style="margin-right: 5px; margin-left: 30px" />
                创建者: {{ monthlyPlan.createUserName }}
                <IconifyIconOnline icon="ri:open-source-line" style="margin-right: 5px; margin-left: 30px" />
                来源: {{ monthlyPlan.source }}
                <el-tag v-if="monthlyPlan.status === 3" type="success" round style="margin-left: 30px">待拆分</el-tag>
                <el-tag v-if="monthlyPlan.status === 5" type="primary" round style="margin-left: 30px">进行中</el-tag>
                <el-tag v-if="monthlyPlan.status === 6" type="success" round style="margin-left: 30px">已完成</el-tag>
                <el-tag v-if="monthlyPlan.status === 7" type="danger" round style="margin-left: 30px">逾期</el-tag>
              </p>
            </div>
          </div>
        </el-collapse-item>
      </el-collapse>

      <el-card v-loading="loading" class="body_card" shadow="hover">
        <p style="font-size: 20px; font-weight: bold">本月份周计划拆分</p>
        将月度计划拆分为每周具体任务，点击切换不同周次

        <el-tabs v-model="tabName" class="demo-tabs">
          <el-tab-pane v-for="(week, index) in weeksInJune" :key="index" :label="week.title + '(' + week.start.substring(5) + ' 至 ' + week.end.substring(5) + ')'" :name="week.title">
            <h3 style="display: flex; justify-content: space-between">
              {{ week.title }}任务列表
              <Auth :value="basic.addButtonAuth">
                <KPButton title="添加任务" icon="ri:add-circle-line" round button-style="font-size:16px;" @click="openDialog(OperateEnum.add, null, week)" />
              </Auth>
            </h3>

            <el-empty v-if="!myWeekPlan[week.title]" description="本周暂无拆分的任务，快去新建一个吧" />

            <div v-for="(weekPlan, index1) in myWeekPlan[week.title]" :key="index1" class="body_list">
              <p class="title">
                {{ weekPlan.taskTitle }}
                <span>{{ weekPlan.taskName }}</span>
                <KPDropdown
                  icon="ri:more-2-fill"
                  :font-size="20"
                  :items="[
                    { label: '查询详情', value: 'details', icon: 'ep:view', iconColor: '#67C23A' },
                    { label: '修改任务', value: 'edit', icon: 'ic:round-edit', iconColor: '#165DFF' },
                    { label: '删除任务', value: 'delete', icon: 'ic:round-delete', iconColor: '#FF4D4F' },
                    { label: '废弃任务', value: 'discard', icon: 'ic:round-info', iconColor: '#6B7280' }
                  ]"
                  @command="value => handleCommand(value, weekPlan)"
                />
              </p>

              <p class="describe">{{ weekPlan.taskDescribe }}</p>
              <p class="foot">
                <IconifyIconOnline icon="ep:calendar" style="margin-right: 5px" />
                {{ weekPlan.taskStartDate + " 至 " + weekPlan.taskEndDate }}
                <IconifyIconOnline icon="ep:wind-power" style="margin-right: 5px; margin-left: 30px" />
                优先级：
                <el-tag v-if="weekPlan.taskPriority === 1" type="danger" round style="margin-left: 5px">紧急</el-tag>
                <el-tag v-if="weekPlan.taskPriority === 2" type="warning" round style="margin-left: 5px">高</el-tag>
                <el-tag v-if="weekPlan.taskPriority === 3" type="primary" round style="margin-left: 5px">中</el-tag>
                <el-tag v-if="weekPlan.taskPriority === 4" type="info" round style="margin-left: 5px">低</el-tag>
                <IconifyIconOnline icon="ri:hourglass-fill" style="margin-right: 5px; margin-left: 30px" />
                状态：
                <el-tag v-if="weekPlan.taskStatus === 1" type="info" round style="margin-left: 5px">未开始</el-tag>
                <el-tag v-if="weekPlan.taskStatus === 2" type="primary" round style="margin-left: 5px">进行中</el-tag>
                <el-tag v-if="weekPlan.taskStatus === 3" type="success" round style="margin-left: 5px">已完成</el-tag>
                <el-tag v-if="weekPlan.taskStatus === 4" type="warning" round style="margin-left: 5px">废弃</el-tag>
              </p>
            </div>
          </el-tab-pane>
        </el-tabs>
      </el-card>

      <el-row v-loading="loading" :gutter="30" style="margin-top: 10px">
        <el-col :span="12">
          <el-card class="body_card" shadow="hover">
            <template #header>
              <div class="card-header">
                <span>本月计划完成情况</span>
              </div>
            </template>
            <div id="planCompletionStatus" style="height: 400px" />
          </el-card>
        </el-col>

        <el-col :span="12">
          <el-card class="body_card" shadow="hover">
            <template #header>
              <div class="card-header">
                <span>本月计划拆分情况</span>
              </div>
            </template>

            <div id="monthlyPlanAllocation" style="height: 400px" />
          </el-card>
        </el-col>
      </el-row>
    </template>

    <KPDialogFormEdit v-model="dialogVisible" :title="basic.title" :event-bus="eventBus" :query-params="queryParams" :table-key="basic.tableKey" :date-structure="EditData" :edit-params="editForm" :rules="rules" :api-path="basic.apiPath" :save-api="basic.saveApi" :update-api="basic.updateApi" :details-api="basic.detailsApi" label-width="100px">
      <KPSelect v-model="editForm.monthlyId" label="月计划" prop="monthlyId" :options="monthlyPlanSelect" :span="12" @change="handleMonthlyChange" />
      <KPInputText v-model="editForm.taskTitle" label="拆分标题" prop="taskTitle" :span="12" />
      <KPInputText v-model="editForm.taskDescribe" label="任务描述" prop="taskDescribe" type="textarea" :rows="2" />
      <KPSelect v-model="editForm.taskWeek" label="周数" prop="taskWeek" :options="taskWeekSelect" :span="12" @change="handleWeekChange" />
      <KPDatePicker v-model="editForm.completeDate" type="daterange" label="完成时间" prop="completeDate" :span="12" disabled />
      <KPRadio v-model="editForm.taskPriority" label="优先级" prop="taskPriority" :options="WeelPriorityEnum" />
      <KPInputText v-model="editForm.remark" label="备注" type="textarea" />
    </KPDialogFormEdit>

    <KPDialogDetails v-model="detailsDialogVisible" :title="basic.title + '详情'" :event-bus="eventBus" :table-key="basic.tableKey" :details-column="detailsColumn" :api-path="basic.apiPath" :details-api="basic.detailsApi" label-width="120px" />
  </div>
</template>

<script setup lang="ts">
import { onMounted, reactive, ref } from "vue"
import { now, splitMonthIntoWeeks } from "@/utils/kp/tool/date"
import { barChartByGroups, doughnutChart } from "@/utils/kp/tool/echarts"
import { WeelPriorityEnum } from "@/utils/kp/data/serviceData"
import { kpSelectChange } from "@/utils/kp/tool/list"
import mitt from "mitt"
import { postJson } from "@/api/common"
import { removeEmptyAndNull } from "@/utils/kp/tool/json"
import { serverPath } from "@/utils/serverPath"
import { DetailsColumn, OperateEnum, TableDialogColumn } from "@/utils/kp/data/systemData"
import { message, selectMessageBox } from "@/utils/message"
import dayjs from "dayjs"

let basic: TableDialogColumn = {
  title: "周计划拆分",
  tableKey: "weeklyId",
  apiPath: serverPath.weekFlow,
  saveApi: "/week/weekly/palan/save",
  addButtonAuth: "week:weekly:palan:save",
  updateApi: "/week/weekly/palan/update",
  detailsApi: "/week/weekly/palan/details"
}

/**
 * 需要编辑的对象内容定义
 */
class EditData {
  weeklyId: string = null
  monthlyId: string = null
  taskTitle: string = null
  taskDescribe: string = null
  completeDate: [string, string] = ["", ""]
  taskPriority: number = 3
  taskWeek: string = null
  remark: string = null
}

/**
 * 详情显示列
 */
let detailsColumn: DetailsColumn[] = [
  { prop: "weeklyId", label: "周计划id" },
  { prop: "monthlyId", label: "月度计划Id" },
  { prop: "taskTitle", label: "标题名称" },
  { prop: "taskPriority", label: "优先级", render: { 1: "紧急", 2: "高", 3: "中", 4: "低" } },
  { prop: "taskDescribe", label: "任务描述", span: 2 },
  { prop: "taskWeek", label: "周数" },
  { prop: "taskStatus", label: "状态", render: { 1: "未开始", 2: "进行中", 3: "已完成", 4: "废弃" } },
  { prop: "taskStartDate", label: "开始日期" },
  { prop: "taskEndDate", label: "结束日期" },
  { prop: "createDate", label: "创建时间" },
  { prop: "updateDate", label: "修改时间" },
  { prop: "createUserId", label: "创建用户编号" },
  { prop: "updateUserId", label: "修改用户编号" },
  { prop: "createUserName", label: "创建用户名称" },
  { prop: "updateUserName", label: "修改用户名称" },
  { prop: "remark", label: "备注", span: 2 }
]

/**
 * 搜索内容
 */
const queryParams = reactive({
  planTime: now("YYYY-MM") as string // 使用类型断言
})
// 创建事件总线实例
const eventBus = mitt()
// 控制标签页的切换
const activeNames = ref<string[]>(["item1"])
// 标签页切换
const tabName = ref("第一周")
// 所有周
const weeksInJune = ref([{ title: "", start: "", end: "" }])
// 本月我的月计划
const myMonthlyPlan = ref([])
// 本月我的周计划
const myWeekPlan = ref([])
//等待框
const loading = ref(false)
//是否显示模态框
const dialogVisible = ref<boolean>(false)
//编辑表单数据
const editForm = reactive<EditData>(new EditData())
// 月计划下拉框
const monthlyPlanSelect = ref<{ value: string; label: string }[]>([])
// 周数下拉框
const taskWeekSelect = ref<{ value: string; label: string }[]>([])
//详情模态框
const detailsDialogVisible = ref<boolean>(false)

/**
 * 新增 修改的表单校验对象
 */
const rules = reactive({
  monthlyId: [{ required: true, message: "请选择月计划", trigger: "blur" }],
  taskTitle: [{ required: true, message: "请输入拆分标题", trigger: "blur" }],
  taskDescribe: [{ required: true, message: "请输入描述信息", trigger: "blur" }],
  taskWeek: [{ required: true, message: "请选择周数", trigger: "blur" }],
  completeDatek: [{ required: true, message: "请选择完成时间", trigger: "blur" }],
  taskPriority: [{ required: true, message: "请选择优先级", trigger: "blur" }]
})

onMounted(async () => {
  loading.value = true

  weeksInJune.value = splitMonthIntoWeeks(dayjs().year(), dayjs().month() + 1)
  taskWeekSelect.value = weeksInJune.value.map(item => {
    return {
      value: item.start + "," + item.end + "," + item.title,
      label: item.title
    }
  })
  await queryList()
})

const queryList = async () => {
  loading.value = true
  await queryMyMonthlyPlan()
  await queryMyWeekPlan()
  await queryPlanCompletionStatus()
  await queryMonthlyPlanAllocation()
  loading.value = false
  eventBus.emit("queryListSuccess")
}

/**
 * 我的月度计划
 */
const queryMyMonthlyPlan = async () => {
  const { data } = await postJson("/week/monthly/report/my/list", removeEmptyAndNull(queryParams), serverPath.weekFlow)

  myMonthlyPlan.value = data ?? myMonthlyPlan.value

  monthlyPlanSelect.value = myMonthlyPlan.value.map(item => {
    return {
      value: item.monthlyId,
      label: item.taskName
    }
  })
}

/**
 * 查询我的周计划
 */
const queryMyWeekPlan = async () => {
  if (myMonthlyPlan.value.length === 0) return
  const { data } = await postJson("/week/weekly/palan/my/list", removeEmptyAndNull(queryParams), serverPath.weekFlow)
  myWeekPlan.value = data ?? myWeekPlan.value
}

/**
 * 本月计划完成情况
 */
const queryPlanCompletionStatus = async () => {
  if (myMonthlyPlan.value.length === 0) return
  const { data } = await postJson("/week/weekly/palan/statistics/my/completion", removeEmptyAndNull(queryParams), serverPath.weekFlow)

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
}

/**
 * chartData
 */
const queryMonthlyPlanAllocation = async () => {
  if (myMonthlyPlan.value.length === 0) return
  let parameter = {
    planTime: queryParams.planTime,
    monthlyIds: myMonthlyPlan.value.map(item => item.monthlyId)
  }
  const { data } = await postJson("/week/monthly/statistics/my/split", parameter, serverPath.weekFlow)
  // 转换接口数据为图表所需格式（如果接口返回空则用空数组）
  const chartData = myMonthlyPlan.value.map(monthly => ({
    name: monthly.taskName, // 月计划的任务名称
    value: 0 // 默认未拆分，数量为0
  }))

  if (data && Array.isArray(data)) {
    data.forEach(item => {
      // 找到初始数据中对应的任务（按任务名称匹配）
      const target = chartData.find(chart => chart.name === item.taskName)
      if (target) {
        target.value = item.taskCount // 用实际拆分数量覆盖默认0
      }
    })
  }
  doughnutChart("monthlyPlanAllocation", "本月计划拆分情况", 15, 140, chartData)
}

/**
 * 打开模态框
 * @param edit 操作类型
 * @param row 行数据
 */
const openDialog = async (edit: string, row: any, week: any) => {
  eventBus.emit("openEditDialog", { edit, row })
  editForm.taskWeek = week.start + "," + week.end + "," + week.title
  editForm.completeDate = [week.start, week.end]
  editForm.taskWeek = week.title
}

/**
 * 选中月计划后自动填充周计划优先级
 * @param value
 */
const handleMonthlyChange = async (value: string) => {
  if (!value) {
    editForm.taskPriority = 3
    return
  }

  // 查找选中的月计划，直接获取优先级（无值则用默认值3）
  const priority = myMonthlyPlan.value.find(plan => plan.monthlyId === value)?.priority ?? 3
  // 处理特殊转换（5→4），并赋值
  editForm.taskPriority = priority === 5 ? 4 : priority
}

/**
 * 选中周数后自动填充完成时间 和 重新设置周数的值
 * @param value
 */
const handleWeekChange = async (value: string) => {
  let [start, end, title] = value.split(",")
  editForm.completeDate = [start, end]
  editForm.taskWeek = title
}

/**
 * 功能操作区
 * @param value
 */
const handleCommand = async (value: string, weekItem: any) => {
  switch (value) {
    case "details":
      eventBus.emit("openDetailsDialog", weekItem)
      break
    case "edit":
      eventBus.emit("openEditDialog", { edit: OperateEnum.updateRow, row: weekItem })
      break
    case "delete":
      selectMessageBox("确认删除" + weekItem.taskTitle + " 周计划吗？").then(async () => {
        const body = await postJson("/week/weekly/palan/remove", { weeklyId: weekItem.weeklyId }, serverPath.weekFlow)
        if (!body.success) return
        await queryList()
        message("操作成功", { type: "success" })
      })
      break
    case "discard":
      selectMessageBox("确认废弃" + weekItem.taskTitle + " 周计划吗？").then(async () => {
        const body = await postJson("/week/weekly/palan/discard", { weeklyId: weekItem.weeklyId }, serverPath.weekFlow)
        if (!body.success) return
        await queryList()
        message("操作成功", { type: "success" })
      })
      break
  }
}

/**
 * 生产者 对外授权
 */
// 查询列表
eventBus.on("queryList", () => {
  queryList()
})
</script>
<style lang="scss" scoped>
.body_list {
  border: #edf0f2 1.5px solid;
  padding: 20px;
  margin: 10px 0px;
  border-radius: 7px;
  transition: border-color 0.3s ease;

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
    font-size: 14px;
    margin-top: 5px;
    display: flex; /* 设置为 Flex 容器，子元素会默认在一行排列 */
    align-items: center; /* 垂直居中对齐，让图标和文字在垂直方向上居中 */
  }
}

.body_list:hover {
  border: #93b2fa 1.5px solid;
}

.body_card {
  margin-top: 10px;
  border-radius: 10px;
}
</style>
