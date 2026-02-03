<template>
  <div class="main">
    <KPTableQueryMany :event-bus="eventBus" :query-params="queryParams" exclude="orderBy,planTimes" query-height="180px" border-radius="10px">
      <KPDatePicker v-model="queryParams.planTimes" type="monthrange" label="计划时间" :span="6" />
      <KPInputText v-model="queryParams.taskName" label="任务名称" :span="6" />
      <KPSelect v-model="queryParams.priority" label="优先级" :span="6" :options="PriorityEnum" @change="kpSelectChange(eventBus, queryParams)" />
      <KPSelect v-model="queryParams.status" label="状态" :span="6" :options="PlanStatusReviewEnum" @change="kpSelectChange(eventBus, queryParams)" />
      <KPTreeSelectApi v-model="queryParams.deptId" label="部门" api="/dept/select" :api-params="{ isTree: 1 }" :span="6" @change="kpSelectChange(eventBus, queryParams)" />
      <KPTreeSelectApi v-model="queryParams.postId" label="岗位" api="/post/select" :span="6" @change="kpSelectChange(eventBus, queryParams)" />
      <KPInputText v-model="queryParams.projectName" label="项目名称" :span="6" />
    </KPTableQueryMany>

    <KPTable ref="tableRef" :event-bus="eventBus" :query-params="queryParams" :table-key="basic.tableKey" :table-column="tableColumn" :api-path="basic.apiPath" :list-api="basic.listApi" :del-api="basic.delApi" :add-button-auth="basic.addButtonAuth" :update-button-auth="basic.updateButtonAuth" :del-button-auth="basic.delButtonAuth" :details-button-auth="basic.detailsButtonAuth" details-button-row update-button-row del-button-row checkbox>
      <template #toolbar>
        <Auth value="week:monthly:report:submit:review">
          <el-button class="operate_button" type="success" title="提交审核" circle @click="handleSubmitReview(null)">
            <IconifyIconOnline icon="fa-solid:stamp" />
          </el-button>
        </Auth>
      </template>

      <template #actions="{ row }">
        <el-button v-if="hasAuth('week:monthly:report:submit:review') && row.status === 1" type="success" size="small" title="提交审核" link @click="handleSubmitReview(row)">
          <IconifyIconOnline icon="fa-solid:stamp" />
          &nbsp;提交审核
        </el-button>
      </template>
    </KPTable>

    <KPDialogFormEdit v-model="dialogVisible" :title="basic.title" :event-bus="eventBus" :query-params="queryParams" :table-key="basic.tableKey" :date-structure="EditData" :edit-params="editForm" :rules="rules" :api-path="basic.apiPath" :save-api="basic.saveApi" :update-api="basic.updateApi" :details-api="basic.detailsApi" label-width="100px">
      <KPInputText v-model="editForm.taskName" label="任务名称" prop="taskName" :span="12" />
      <KPInputText v-model="editForm.projectName" label="项目名称" :span="12" />
      <KPInputText v-model="editForm.taskDescribe" label="任务描述" type="textarea" :rows="4" prop="taskDescribe" />
      <KPDatePicker v-model="editForm.planTime" value-format="YYYY-MM" label="月计划时间" prop="planTime" type="month" :span="12" @change="handlePlanTimeChange" />
      <KPDatePicker v-model="editForm.completeDate" type="daterange" label="完成时间" prop="completeDate" :span="12" />
      <KPTreeSelectApi v-model="editForm.deptId" label="部门" prop="deptId" api="/dept/select" :api-params="{ isTree: 1 }" :span="12" />
      <KPSelectApi v-model="editForm.postId" label="岗位" prop="postId" api="/post/select" :span="12" />
      <KPUserMultiple v-model="editForm.userIds" label="负责人" prop="userIds" :max-tags="8" />
      <KPRadio v-model="editForm.priority" label="优先级" prop="priority" :options="PriorityEnum" />
      <KPSelectApi v-model="editForm.source" label="来源" prop="source" api="/open/dict/data/list" :api-params="{ projectCode: 'weekFlow', dictType: 'monthly_plan_source' }" />
      <KPInputText v-model="editForm.remark" label="备注" type="textarea" />
    </KPDialogFormEdit>

    <KPDialogDetails v-model="detailsDialogVisible" :title="basic.title + '详情'" :event-bus="eventBus" :table-key="basic.tableKey" :details-column="detailsColumn" :api-path="basic.apiPath" :details-api="basic.detailsApi" label-width="120px" />
  </div>
</template>

<script setup lang="ts">
import { reactive, ref } from "vue"
import mitt from "mitt"
import { removeEmptyAndNull } from "@/utils/kp/tool/json"
import { DetailsColumn, PageData, TableColumn, TableDialogColumn } from "@/utils/kp/data/systemData"
import { PlanStatusReviewEnum, PriorityEnum } from "@/utils/kp/data/serviceData"
import { postJson } from "@/api/common"
import { serverPath } from "@/utils/serverPath"
import { monthEnd, monthStart, now } from "@/utils/kp/tool/date"
import { kpSelectChange } from "@/utils/kp/tool/list"
import { message, numberMessageBox, selectMessageBox } from "@/utils/message"
import { hasAuth } from "@/router/utils"
import { DateValue } from "@/utils/kp/data/systemType"
import { getMonthFirstDay, getMonthLastDay } from "@/utils/kp/tool/date"

let basic: TableDialogColumn = {
  title: "月度计划",
  tableKey: "monthlyId",
  apiPath: serverPath.weekFlow,
  listApi: "/week/monthly/report/page/list",
  saveApi: "/week/monthly/report/save",
  addButtonAuth: "week:monthly:report:save",
  updateApi: "/week/monthly/report/update",
  updateButtonAuth: "week:monthly:report:update",
  delApi: "/week/monthly/report/batch/remove",
  delButtonAuth: "week:monthly:report:batch:remove",
  detailsApi: "/week/monthly/report/details",
  detailsButtonAuth: "week:monthly:report:details"
}

/**
 * 搜索内容
 */
const queryParams = reactive({
  ...new PageData(),
  projectName: null as string | null,
  taskName: null as string | null,
  planTimes: [monthStart(), monthStart()] as [string, string],
  deptId: null as string | null,
  postId: null as string | null,
  status: null as number | null,
  priority: null as number | null,
  orderBy: "priority asc"
})

/**
 * table 列表 定义显示列
 */
let tableColumn: TableColumn[] = [
  { prop: "planTime", label: "计划时间", width: 100 },
  { prop: "taskName", label: "任务名称", sort: true, width: 200 },
  { prop: "projectName", label: "项目名称", sort: true, width: 160 },
  { prop: "userNamss", label: "负责人", sort: true, width: 150 },
  { prop: "priority", label: "优先级", sort: true, render: { 1: "紧急", 2: "高", 3: "中", 4: "低", 5: "规划调研" }, tag: { 1: "danger", 2: "danger", 3: "warning", 4: "success", 5: "info" }, width: 110 },
  { prop: "progress", label: "进度", sort: true, type: "progress", width: 150 },
  { prop: "status", label: "状态", sort: true, render: { 1: "草稿", 2: "待审核", 3: "审核成功(待拆分)", 4: "审核驳回", 5: "进行中", 6: "已完成", 7: "逾期" }, width: 110 },
  { prop: "postId", label: "岗位", sort: true, translate: { api: "/api/post/query/ids/list", responseLabelKey: "postName" }, width: 120 },
  { prop: "deptId", label: "部门", sort: true, translate: { api: "/api/dept/query/ids/list", responseLabelKey: "deptName" }, width: 140 },
  { prop: "endDate", label: "完成时间", width: 110 },
  { prop: "createUserName", label: "创建用户", sort: true, width: 120 },
  { prop: "createDate", label: "创建时间", sort: true, width: 160 }
]
/**
 * 详情显示列
 */
let detailsColumn: DetailsColumn[] = [
  { prop: "monthlyId", label: "计划Id" },
  { prop: "priority", label: "优先级", render: { 1: "紧急", 2: "高", 3: "中", 4: "低", 5: "规划调研" } },
  { prop: "taskName", label: "任务名称" },
  { prop: "projectName", label: "项目名称" },
  { prop: "deptName", label: "部门" },
  { prop: "postName", label: "岗位" },
  { prop: "planTime", label: "计划时间" },
  { prop: "completeDate", label: "完成时间", isList: "-" },
  { prop: "source", label: "来源" },
  { prop: "status", label: "状态", render: { 1: "草稿", 2: "待审核", 3: "审核成功(待拆分)", 4: "审核驳回", 5: "进行中", 6: "已完成", 7: "逾期" } },
  { prop: "userNames", label: "负责人", span: 2 },
  { prop: "taskDescribe", label: "任务描述", span: 2 },
  { prop: "createDate", label: "创建时间" },
  { prop: "updateDate", label: "修改时间" },
  { prop: "createUserId", label: "创建用户编号" },
  { prop: "updateUserId", label: "修改用户编号" },
  { prop: "createUserName", label: "创建用户名称" },
  { prop: "updateUserName", label: "修改用户名称" },
  { prop: "remark", label: "备注", span: 2 },
  { prop: "reviewComments", label: "审批意见", span: 2 }
]

/**
 * 新增 修改的表单校验对象
 */
const rules = reactive({
  planTime: [{ required: true, message: "请选择计划时间", trigger: "blur" }],
  taskName: [{ required: true, message: "请输入任务名称", trigger: "blur" }],
  priority: [{ required: true, message: "请选择优先级", trigger: "blur" }],
  source: [{ required: true, message: "请选择来源", trigger: "blur" }],
  deptId: [{ required: true, message: "请选择部门", trigger: "blur" }],
  postId: [{ required: true, message: "请选择岗位", trigger: "blur" }],
  completeDate: [{ required: true, message: "请选择完成时间", trigger: "blur" }],
  userIds: [{ required: true, message: "请选择负责人", trigger: "blur" }],
  status: [{ required: true, message: "请选择岗位状态", trigger: "blur" }],
  taskDescribe: [{ required: true, message: "请输入任务描述", trigger: "blur" }]
})

/**
 * 需要编辑的对象内容定义
 */
class EditData {
  monthlyId: string = null
  projectName: string = null
  taskName: string = null
  taskDescribe: string = null
  planTime: string = now("YYYY-MM")
  completeDate: [string, string] = [monthStart(), monthEnd()]
  postId: string = null
  deptId: string = null
  priority: number = 3
  source: string = null
  status: number = 1
  remark: string = null
  userIds: string[] = []
}

//编辑表单数据
const editForm = reactive<EditData>(new EditData())
// 创建事件总线实例
const eventBus = mitt()
//是否显示模态框
const dialogVisible = ref<boolean>(false)
//详情模态框
const detailsDialogVisible = ref<boolean>(false)
//KPtable 的 ref
const tableRef = ref(null)

/**
 * 批量提交审核
 */
const handleSubmitReview = async (row: any) => {
  let ids = []
  if (row == null) {
    if (numberMessageBox(tableRef.value.multiSelectValue.length, 2)) return
    tableRef.value.multiSelectValue.forEach(row => {
      ids.push(row.monthlyId)
    })
  } else {
    ids.push(row.monthlyId)
  }

  selectMessageBox("提交审核后计划将锁定，无法修改。确定提交吗？").then(async () => {
    const body = await postJson("/week/monthly/report/submit/review", ids, serverPath.weekFlow)
    if (!body.success) return
    eventBus.emit("queryList", removeEmptyAndNull(queryParams))
    message("提交审核成功", { type: "success" })
  })
}

/**
 * 自动填充计划时间
 * @param value
 */
const handlePlanTimeChange = async (value: DateValue) => {
  editForm.completeDate = [getMonthFirstDay(value), getMonthLastDay(value)]
}
</script>

<style lang="scss" scoped></style>
