<template>
  <div class="app-container">
    <BaseFormMini :config="config" v-model="form" ref="formRef" :isView="true">
      <template #footerAction>
        <el-button @click="handleSubmit">提交</el-button>
      </template>
    </BaseFormMini>
  </div>
</template>

<script setup name="Form">
import { computed, reactive, toRefs } from 'vue'

const config = computed(() => {
  return {
    labelWidth: '120px',
    labelPosition: 'top',
    formItems: [
      {
        label: '名称',
        name: 'name',
        value: '',
        component: 'input',
        span: 24,
        options: {
          maxlength: 100,
        },
        rules: [{ required: true, message: '请输入全称', trigger: 'blur' }]
      },
      {
        label: '编码',
        name: 'code',
        value: '',
        component: 'input',
        span: 24,
        options: {
          placeholder: '',
        },
      },
     
      {
        label: '状态',
        name: 'status',
        value: '',
        component: 'switch',
        span: 12,
      },
       {
        label: '类型',
        name: 'riskType',
        value: '',
        component: 'select',
        options:{
          item:[]
        },
        span: 12,
        hideHandle: '$.status'
      },
      {
        label: '发现时间',
        name: 'foundDate',
        value: '',
        component: 'date',
        span: 12,
        hideHandle: 'disabled.value',
      },

    ]
  }
})

const data = reactive({
  form: {},
  disabled:false
})

const { form,disabled } = toRefs(data)

/** 提交 */
const handleSubmit = ()=>{
  
}
</script>
<style scoped lang="scss">

</style>