<!-- 客户选择组件 -->
<template>
  <el-dialog width="1010px"
    v-model="dialogVisible"
    :fullscreen="isFullScreen"
    append-to-body>
    <el-form :inline="true" :model="queryParams" class="demo-form-inline" @submit.prevent>
      <el-form-item label="客户姓名">
        <el-input v-model="queryParams.cadreName" placeholder="姓名"></el-input>
      </el-form-item>
      <el-form-item>
        <el-button type="primary" @click="getDataList()">查询</el-button>
      </el-form-item>
    </el-form>
    <el-table :data="dataList" border stripe @row-click="rowClick" highlight-current-row v-loading="dataListLoading">
      <el-table-column label="编号" align="center" prop="cadreId" v-show="false"/>
      <el-table-column label="姓名" align="center" prop="cadreName" />
      <el-table-column label="部门" align="center" prop="dept.deptName" />
      <el-table-column label="性别" align="center" prop="cadreGender">
        <template #default="scope">
          <dict-tag :options="sys_user_gender" :value="scope.row.cadreGender"/>
        </template>
      </el-table-column>
      <el-table-column label="纪检岗位" align="center" prop="cadreCheckpost">
        <template #default="scope">
          <dict-tag :options="sys_yes_no" :value="scope.row.cadreCheckpost"/>
        </template>
      </el-table-column>
      <el-table-column label="是否在职" align="center" prop="cadreOnjob">
        <template #default="scope">
          <dict-tag :options="sys_yes_no" :value="scope.row.cadreOnjob"/>
        </template>
      </el-table-column>
    </el-table>
    <pagination
      v-show="total>0"
      :total="total"
      v-model:page="queryParams.pageNum"
      v-model:limit="queryParams.pageSize"
      @pagination="getList"
    />
    <template #footer>
      <div class="dialog-footer">
      </div>
    </template>

    <!--注释代码 全屏-->
    <template v-slot:title>
      <div>
        <span class="el-dialog__title">选择客户</span>
        <el-tag v-if="id" ref="employeeTag" type="success">{{ name }}</el-tag>
        <button type="button" @click="isFullScreen = !isFullScreen" aria-label="Close" class="el-dialog__headerbtn"
                style="right: 40px">
          <i class="el-dialog__close iconfont icon-sky-quanping3"></i>
        </button>
      </div>
    </template>
  </el-dialog>
</template>

<script setup>
import { listCadre } from "@/api/check/cadre";
import {reactive, ref, toRefs, nextTick, getCurrentInstance} from "vue"
const {proxy} = getCurrentInstance()
const {  sys_yes_no, sys_user_gender } = proxy.useDict('sys_yes_no', 'sys_user_gender');


const dataListLoading = ref(false)
const dataList = ref([])
// const pageIndex = ref(1)
// const pageSize = ref(10)
// 总条数
const total = ref(0);
const dialogVisible = ref(false)
const isFullScreen = ref(false)
const id = ref('')
const name = ref('')
const data = reactive({
  queryParams: {
    pageNum: 1,
    pageSize: 10,
    cadreName: null
  }
})
const {queryParams} = toRefs(data)

const emit = defineEmits(["customerSelect"])

defineExpose({init})

function initData() {
  id.value = ''
  name.value = ''
  queryParams.value.cadreName = ''
}

function init() {
  dialogVisible.value = true
  nextTick(() => {
    isFullScreen.value = false
    initData()
    getDataList()
  })
}

// 获取数据列表
function getDataList() {
  dataListLoading.value = true
  listCadre(queryParams.value).then(response => {
    if (response && response.code === 200) {
      dataList.value = response.rows;
      total.value = response.total;
    } else {
      dataList.value = []
      total.value = 0
    }
    dataListLoading.value = false
  });

  // listCadre({
  //   pageNum: 1,
  //   pageSize: 10,
  //   cadreName: queryParams.value.cadreName
  // }).then(response => {
  //   if (response && response.code === 200) {
  //     dataList.value = response.data.records
  //     totalPage.value = response.data.total
  //   } else {
  //     dataList.value = []
  //     totalPage.value = 0
  //   }
  //   dataListLoading.value = false
  // })
}

// 每页数
function sizeChangeHandle(val) {
  pageSize.value = val
  pageIndex.value = 1
  getDataList()
}

// 当前页
function currentChangeHandle(val) {
  pageIndex.value = val
  getDataList()
}
function rowClick(row, event, column) {
  name.value = row.cadreName
  id.value = row.cadreId

  dialogVisible.value = false
  emit('customerSelect', id.value, name.value, row)
}

</script>
<style lang="scss">
.el-dialog__body {
  padding: 10px 20px;
  color: #606266;
  font-size: 14px;
}

.el-pagination {
  margin-top: 10px;
  text-align: right;
}

</style>
