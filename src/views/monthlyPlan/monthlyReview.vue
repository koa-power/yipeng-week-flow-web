<template>
  <div class="main">
    <KPTableQueryMany :event-bus="eventBus" :query-params="queryParams" exclude="orderBy,status,planTimes,pageSize" query-height="180px" border-radius="10px">
      <KPDatePicker v-model="queryParams.planTimes" type="monthrange" label="计划时间" :span="6" />
      <KPInputText v-model="queryParams.taskName" label="任务名称" :span="6" />
      <KPSelect v-model="queryParams.priority" label="优先级" :span="6" :options="PriorityEnum" @change="kpSelectChange(eventBus, queryParams)" />
      <KPSelect v-model="queryParams.status" label="状态" :span="6" :options="PlanStatusReviewEnum" @change="kpSelectChange(eventBus, queryParams)" />
      <KPTreeSelectApi v-model="queryParams.deptId" label="部门" api="/dept/select" :api-params="{ isTree: 1 }" :span="6" @change="kpSelectChange(eventBus, queryParams)" />
      <KPTreeSelectApi v-model="queryParams.postId" label="岗位" api="/post/select" :span="6" @change="kpSelectChange(eventBus, queryParams)" />
      <KPInputText v-model="queryParams.projectName" label="项目名称" :span="6" />
    </KPTableQueryMany>

    <KPInfoCard :card-list="statistics" :span="6" border-radius="10px">
      <!-- 必须添加内容插槽，否则卡片内容区域会为空 -->
      <template #cardContent="{ card }">
        <div style="font-size: 30px; font-weight: bold; color: #1d2129">{{ card.number }}</div>
        <div style="font-size: 14px; color: #6b7280">{{ card.message }}</div>
      </template>
    </KPInfoCard>

    <div class="order_class">
      <p>月计划</p>
      <KPDropdown
        content="排序"
        content-color="#6B7280"
        :items="[
          { value: 'createDate desc', label: '创建时间(最新)' },
          { value: 'priority asc', label: '优先级(最高)' }
        ]"
        default-value="优先级(最高)"
        right-icon
        is-select-value
        @command="handleCommand"
      />
    </div>

    <el-card v-if="bodyList.list.length === 0" v-loading="loading" class="body_card" shadow="hover">
      <el-empty description="暂无数据" />
    </el-card>

    <el-card v-loading="loading" v-for="(item, index) in bodyList.list" :key="index" class="body_card" shadow="hover">
      <p style="font-size: 20px; font-weight: bold">
        {{ item.taskName }}
        <el-tag v-if="item.status === 1" type="info" round style="margin-left: 10px">草稿</el-tag>
        <el-tag v-if="item.status === 2" type="warning" round style="margin-left: 10px">待审核</el-tag>
        <el-tag v-if="item.status === 3" type="success" round style="margin-left: 10px">审核成功(待拆分)</el-tag>
        <el-tag v-if="item.status === 4" type="danger" round style="margin-left: 10px">审核驳回</el-tag>
        <el-tag v-if="item.status === 5" type="primary" round style="margin-left: 10px">进行中(已拆分)</el-tag>
        <el-tag v-if="item.status === 6" type="success" round style="margin-left: 10px">已完成</el-tag>
        <el-tag v-if="item.status === 7" type="danger" round style="margin-left: 10px">逾期</el-tag>
      </p>

      <el-row :gutter="30">
        <el-col :span="18">
          <el-row :gutter="30">
            <el-col :span="18">
              <p class="title">项目名称</p>
              <span class="body">{{ item.projectName ? item.projectName : "暂无" }}</span>
            </el-col>

            <el-col :span="6">
              <span class="body">
                完成进度：
                <el-progress type="circle" :percentage="item.progress" :width="70" />
              </span>
            </el-col>

            <el-col :span="8">
              <p class="title">月计划时间</p>
              <span class="body">{{ item.planTime }}</span>
            </el-col>

            <el-col :span="8">
              <p class="title">完成时间</p>
              <span class="body">{{ item.startDate }} - {{ item.endDate }}</span>
            </el-col>

            <el-col :span="8">
              <p class="title">来源</p>
              <span class="body">{{ item.source }}</span>
            </el-col>

            <el-col :span="8">
              <p class="title">部门</p>
              <span class="body">{{ item.deptName }}</span>
            </el-col>

            <el-col :span="8">
              <p class="title">岗位</p>
              <span class="body">{{ item.postName }}</span>
            </el-col>

            <el-col :span="8">
              <p class="title">优先级</p>
              <span class="body">
                <el-tag v-if="item.priority === 1" type="danger" round>紧急</el-tag>
                <el-tag v-if="item.priority === 2" type="danger" round>高</el-tag>
                <el-tag v-if="item.priority === 3" type="warning" round>中</el-tag>
                <el-tag v-if="item.priority === 4" type="success" round>低</el-tag>
                <el-tag v-if="item.priority === 5" type="info" round>规划调研</el-tag>
              </span>
            </el-col>

            <el-col :span="24">
              <p class="title">任务描述</p>
              <span class="body significant">
                <div v-if="item.taskDescribe" v-html="item.taskDescribe.replaceAll('\n', '<br>')" />
                <div v-if="!item.taskDescribe">暂无</div>
              </span>
            </el-col>

            <el-col :span="24">
              <p class="title">备注</p>
              <span class="body">
                <div v-if="item.remark" v-html="item.remark.replaceAll('\n', '<br>')" />
                <div v-if="!item.remark">暂无</div>
              </span>
            </el-col>

            <el-col :span="24">
              <p class="title">审核意见</p>
              <span class="body">
                <div v-if="item.reviewComments" v-html="item.reviewComments.replaceAll('\n', '<br>')" />
                <div v-if="!item.reviewComments">暂无</div>
              </span>
            </el-col>
          </el-row>
        </el-col>

        <el-col :span="6">
          <el-row :gutter="30" class="right_body">
            <el-col :span="24">
              <p class="title">创建用户</p>
              <span class="body">李鹏</span>
            </el-col>

            <el-col :span="24">
              <p class="title">创建时间</p>
              <span class="body">2025-10-01</span>
            </el-col>

            <el-col :span="24">
              <p class="title">修改用户</p>
              <span class="body">李鹏</span>
            </el-col>

            <el-col :span="24">
              <p class="title">修改时间</p>
              <span class="body">2025-10-01</span>
            </el-col>

            <el-col :span="24">
              <p class="title">负责人</p>
              <span class="body">
                <KPAvatar v-for="(user, userIndex) in item.userList" :key="userIndex" size="small" :src="user.avatar ? user.avatar : Avatar" shape="circle" :avatar-message="user.realName" />
              </span>
            </el-col>
          </el-row>
        </el-col>
      </el-row>

      <template v-if="item.status === 2" #footer>
        <div style="display: flex; justify-content: flex-end; gap: 8px" class="card-footer">
          <KPButton title="驳回" icon="ep:circle-close-filled" type="danger" round button-style="font-size: 17px;" @click="openDialog(item, 0)" />
          <KPButton title="通过" icon="ep:circle-check-filled" type="success" round button-style="font-size: 17px;" @click="openDialog(item, 1)" />
        </div>
      </template>
    </el-card>

    <el-pagination class="pagination" background layout="total, prev, pager, next" :total="bodyList.total" :page-sizes="[3, 5, 10]" :current-page="queryParams.pageNum" :page-size="queryParams.pageSize" @current-change="handlePaginationChange" @size-change="handlePaginationSize" />

    <KPDialogForm v-model="dialogVisible" title="月计划审核" :event-bus="eventBus" :from-params="editForm" :rules="rules" @handleSave="handleSave">
      <KPInputText v-model="editForm.reviewComments" label="审核意见" type="textarea" :rows="4" />
      <KPRadio v-model="editForm.priority" label="优先级" prop="priority" :options="PriorityEnum" />
      <KPRadio v-model="editForm.status" label="审核状态" prop="status" :options="AgreeOrNot" disabled />
    </KPDialogForm>
  </div>
</template>

<script setup lang="ts">
import { onMounted, reactive, ref } from "vue"
import mitt from "mitt"
import { CardItem, PageData } from "@/utils/kp/data/systemData"
import { AgreeOrNot, PlanStatusReviewEnum, PriorityEnum } from "@/utils/kp/data/serviceData"
import { serverPath } from "@/utils/serverPath"
import { monthStart } from "@/utils/kp/tool/date"
import { kpSelectChange } from "@/utils/kp/tool/list"
import { removeEmptyAndNull } from "@/utils/kp/tool/json"
import { postJson } from "@/api/common"
import { ResultTable } from "@/config/requestType"
import Avatar from "@/assets/user.png"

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
  status: 2,
  priority: null as number | null,
  orderBy: "priority asc",
  pageSize: 3
})

// 创建事件总线实例
const eventBus = mitt()
//是否显示模态框
const dialogVisible = ref<boolean>(false)
//编辑表单数据
const editForm = reactive({
  ids: null as string[] | null,
  reviewComments: null as string | null,
  priority: null as number | null,
  status: null as number | null
})
//统计数据
const statistics = reactive<CardItem[]>([])
//list列表数据
const bodyList = ref<ResultTable["data"]>({ list: [], total: 0, size: 100 })
//等待框
const loading = ref(false)

/**
 * 新增 修改的表单校验对象
 */
const rules = reactive({
  priority: [{ required: true, message: "请选择优先级", trigger: "blur" }],
  status: [{ required: true, message: "请选择审核状态", trigger: "blur" }]
})

onMounted(async () => {
  await queryList(true)
})

const queryList = async (isQueryStatistics: boolean) => {
  bodyList.value = { list: [], total: 0, size: 100 }
  loading.value = true
  eventBus.emit("tableQueryList")
  const { data } = await postJson("/week/monthly/review/page/list", removeEmptyAndNull(queryParams), serverPath.weekFlow)
  bodyList.value = data ?? bodyList.value

  if (isQueryStatistics) await queryStatistics()
  eventBus.emit("queryListSuccess")
  loading.value = false
}
/**
 * 查询统计信息
 */
const queryStatistics = async () => {
  const statisticsBody = await postJson("/week/monthly/statistics/number", removeEmptyAndNull(queryParams), serverPath.weekFlow)
  const { totalCount, pendingReviewCount, notStartedCount, rejectedCount } = statisticsBody.data

  statistics.splice(0, statistics.length)
  statistics.push({
    title: "全部计划",
    icon: "fa-solid:clock",
    iconColor: "#165DFF",
    iconBackgroundColor: "#E7EEFF",
    number: totalCount,
    message: "符合查询条件的所有计划"
  })

  statistics.push({
    title: "待审核计划",
    icon: "fa-solid:check",
    iconColor: "#52C41A",
    iconBackgroundColor: "#EDF9E8",
    number: pendingReviewCount,
    message: "需要您进行审核"
  })

  statistics.push({
    title: "已通过计划",
    icon: "ep:circle-check-filled",
    iconColor: "#52C41A",
    iconBackgroundColor: "#EDF9E8",
    number: notStartedCount,
    message: "您已经审核完成"
  })

  statistics.push({
    title: "已驳回计划",
    icon: "ep:circle-close-filled",
    iconColor: "#FF4D4F",
    iconBackgroundColor: "#FFEDED",
    number: rejectedCount,
    message: "需要重新提交"
  })
}

/**
 * 页码跳转
 * @param currentPage
 */
const handlePaginationChange = async (currentPage: number) => {
  queryParams.pageNum = currentPage
  await queryList(false)
}

/**
 * 设置每页显示多少条数据
 * @param pageSize
 */
const handlePaginationSize = async (pageSize: number) => {
  queryParams.pageSize = pageSize
  await queryList(false)
}

/**
 * 打开模态框
 * @param status
 */
const openDialog = async (item: any, status: number) => {
  dialogVisible.value = true
  editForm.status = status
  editForm.ids = [item.monthlyId]
  editForm.priority = item.priority
}

/**
 * 审核保存
 */
const handleSave = async (params: any, resolve) => {
  await postJson("/week/monthly/review/batch/submit", editForm, serverPath.weekFlow)
  dialogVisible.value = false
  await queryList(true)

  resolve() // ✅ 调用 resolve 告诉子组件：我这边已经处理完了
}

const handleCommand = async (value: string) => {
  queryParams.pageNum = 1
  queryParams.orderBy = value
  await queryList(false)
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

  .title {
    color: #6b7280;
    font-size: 15px;
    margin-top: 15px;
  }

  .body {
    color: #1d2129;
    font-size: 16px;
    display: flex; /* 启用Flex布局 */
    gap: 12px; /* 头像之间的间距 */
    flex-wrap: wrap; /* 当空间不足时自动换行 */
    align-items: center; /* 垂直居中对齐 */
  }

  .right_body {
    background-color: #f9fafb;
    border-radius: 10px;
    padding: 20px;
    margin-top: 10px;
  }

  .significant {
    background-color: #f9fafb;
    border-radius: 10px;
    padding: 5px 10px;
  }
}

:deep(.body_card .el-card__footer) {
  background-color: #f9fafb;
}

.pagination {
  margin: 10px 0px;
  background-color: #ffffff;
  border-radius: 10px;
  padding: 10px;
  /* 新增以下3行，实现靠右显示 */
  display: flex; /* 启用Flex布局 */
  justify-content: flex-end; /* 子元素（分页）靠右对齐 */
  align-items: center; /* 垂直居中（可选，优化视觉） */
}

.order_class {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 10px;

  p {
    color: #1d2129;
    font-size: 20px;
    font-weight: 600;
    padding-left: 10px;
  }
}
</style>
