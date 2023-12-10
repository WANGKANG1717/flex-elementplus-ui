<!-- 联想输入框+选择 -->
<template>
  <div>
    <el-autocomplete
      v-model="targetName"
      :fetch-suggestions="querySearchAsync"
      :placeholder="placeholder"
      :trigger-on-focus="false"
      :disabled="disabled"
      :size="size?'small':'default'"
      :clearable="clearable"
      @select="handleSelect">
      <template #append>
        <el-button @click="showSelect">
          <el-icon>
            <search/>
          </el-icon>
        </el-button>
      </template>
      <!--      自定义下拉选项数据格式-->
      <template #default="{ item }" v-if="type === 'employee' || type === 'customer'">
        <span>{{ item.name }}</span> - <span>{{ item.value }}</span>
      </template>
    </el-autocomplete>


    <!--    <el-input v-model="targetId" style="display: none" />-->
<!--    <employee-select v-if="employeeSelectVisible" ref="employeeSelectRef" @employeeSelect="employeeSelectHandle"/>-->
    <customer-select v-if="customerSelectVisible" ref="customerSelectRef" @customerSelect="customerSelectHandle"/>

  </div>
</template>

<script setup>
// import EmployeeSelect from '@/components/employee-select'
// import {getEmployee,listEmployee} from '@/api/employee/employee'
import CustomerSelect from '@/components/CustomerSelect'
import {listCadre} from '@/api/check/cadre'


const props = defineProps({
  // 透传参数，无实际用途，为了标识同一个页面多个相同的组件 子组件到父组件完整传递
  param: {
    type: String,
    required: true
  },
  // 透传参数，无实际用途，为了标识同一个页面多个相同的组件 子组件到父组件完整传递
  index: {
    type: Number,
    default: 0,
    required: false
  },
  // 封装通用组件
  type: {
    type: String,
    default: 'customer',
    required: true
  },
  // 是否禁用组件
  disabled: {
    type: Boolean,
    default: false,
    required: false
  },
  // 组件过滤条件
  filterWhere: {
    type: String,
    default: '',
    required: false
  },
  // 组件过滤条件
  filterObject: {
    type: Object,
    default: () => ({}),
    required: false
  },
  // 父组件中的employeeId
  targetIdProp: {
    type: String,
    default: ''
  },
  // 父组件中的employeeName
  targetNameProp: {
    type: String,
    default: ''
  },
  placeholder: {
    type: String,
    default: '关键字联想',
    required: false
  },
  size: {
    type: Boolean,
    default: false
  },
  clearable: {
    type: Boolean,
    default: true
  }
})

const { proxy } = getCurrentInstance();
//const employeeSelectVisible = ref(false)
const customerSelectVisible = ref(true)
const timeout = ref('')
//从表中选中的数据，如employeeId和employeeName
const targetId = ref('')
const targetName = ref('')
const resultAllList = ref([])

const emits = defineEmits(['commonAutoCompleteSelect']);

watch(()=>props.targetIdProp, (val, oldVal) => {

  if (val === null || val === undefined || val === '') {
    return false
  } else {
    targetId.value = val
  }
  if (props.type === 'employee' && props.targetIdProp && !props.targetNameProp) {
    getEmployeeName(val)
  }
}, {immediate: true, deep: true});
watch(()=>props.targetNameProp, (val, oldVal) => {
  if (!val) {
    targetName.value = ''
  } else {
    targetName.value = props.targetNameProp
  }
}, {immediate: true, deep: true});
watch(targetName, (newQuestion, oldQuestion) => {
  if (newQuestion === '' || newQuestion === undefined) {
    targetId.value = ''
    emits('commonAutoCompleteSelect', props.param, '', '')
  }
})

function init() {
  nextTick(() => {
    targetName.value = ''
  })
}

function showSelect() {
  if(props.disabled){
    return
  }
  if (props.type === 'customer') {
    showCustomerSelect()
  }
}

// 员工选择
function showEmployeeSelect() {
  employeeSelectVisible.value = true
  nextTick(() => {
    proxy.$refs.employeeSelectRef.init()
  })
}

function employeeSelectHandle(id, name, row) {
  targetId.value = id
  targetName.value = name
  emits('commonAutoCompleteSelect', props.param, id, name, row, props.index)
}

//根据employeeId获取employeeName
function getEmployeeName(val) {
  if (val === undefined || val === null || val === 'null') {
    return false
  } else {
    getEmployee(targetId.value).then(res => {
      if (res.code === 200) {
        targetName.value = res.data?res.data.employeeName:''
      }
    })
    proxy.$emit('commonAutoCompleteSelect', props.param, targetId.value, targetName.value)
  }
}
// 客户选择
function showCustomerSelect() {
  customerSelectVisible.value = true
  nextTick(() => {
    // proxy.$refs.customerSelectRef.dataForm.value.customerId = props.filterWhere
    proxy.$refs.customerSelectRef.init()
  })
}

function customerSelectHandle(id, name, row) {
  targetId.value = id
  targetName.value = name
  emits('commonAutoCompleteSelect', props.param, id, name, row, props.index)
}


// 触发联想搜索------------------
function querySearchAsync(queryValue, cb) {
  if (props.type === 'customer'
    || props.type === 'employee'
  ) {
    searchAssociate(queryValue, cb)
  }
}

// KeyUp客户联想输入查询(搜索中输入联系词时触发)
function searchAssociate(queryValue, cb) {
  if (queryValue === '' || queryValue === undefined) return
  if (props.type === 'customer') {
    listCadre({customerName: queryValue}).then((res) => {
      resultAllList.value = loadQueryData(res)
      cb(resultAllList.value)
    })
  }
}

//联想查询结果格式化(返回的是{id,name,value})
function loadQueryData(res) {
  let serier = []
  if (res.rows) {
    for (let i = 0, l = res.rows.length; i < l; i++) {
      let tempList = {
        'id': res.rows[i].id
      }

      if (props.type === 'customer') {
        tempList.name = res.rows[i].customerName
        tempList.value = res.rows[i].customerName
      }

      serier.push(tempList)
    }
    if (res.rows.length === 0) {
      serier.push({'value': '无查询数据'})
    }
  }
  return serier
}

// 点击联想下拉列表触发
function handleSelect(item) {
  emits('commonAutoCompleteSelect', props.param, item.id, item.value, item, props.index)
}


</script>

<style lang="scss">

</style>
