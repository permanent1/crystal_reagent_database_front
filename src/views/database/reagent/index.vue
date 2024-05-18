<template>
  <div class="app-container">
    <!--工具栏-->
    <div class="head-container">
      <div v-if="crud.props.searchToggle">
        <!-- 搜索 -->
        <label class="el-form-item-label">浮选试剂名称</label>
        <el-input v-model="query.name" clearable placeholder="浮选试剂名称" style="width: 185px;" class="filter-item" @keyup.enter.native="crud.toQuery" />
        <date-range-picker
          v-model="query.updateTime"
          start-placeholder="开始时间"
          end-placeholder="结束时间"
          class="date-item"
        />
        <rrOperation :crud="crud" />
      </div>
      <!--如果想在工具栏加入更多按钮，可以使用插槽方式， slot = 'left' or 'right'-->
      <crudOperation :permission="permission" />
      <!--表单组件-->
      <el-dialog :close-on-click-modal="false" :before-close="crud.cancelCU" :visible.sync="crud.status.cu > 0" :title="crud.status.title" width="500px">
        <el-form ref="form" :model="form" :rules="rules" size="small" label-width="80px">
          <el-form-item label="浮选试剂名称" prop="name">
            <el-input v-model="form.name" style="width: 370px;" />
          </el-form-item>
          <el-form-item label="浮选矿物类别" prop="kindId">
            未设置字典，请手动设置 Select
          </el-form-item>
          <el-form-item label="浮选药剂使用方法或工艺">
            <el-input v-model="form.method" style="width: 370px;" />
          </el-form-item>
          <el-form-item label="真空中能量">
            <el-input v-model="form.energyVacuum" style="width: 370px;" />
          </el-form-item>
          <el-form-item label="SMD能量">
            <el-input v-model="form.energySmd" style="width: 370px;" />
          </el-form-item>
          <el-form-item label="溶剂自由能">
            <el-input v-model="form.solvationFreeEnergy" style="width: 370px;" />
          </el-form-item>
          <el-form-item label="最高占据分子轨道的能量（HOMO-1）">
            <el-input v-model="form.homoMinus1" style="width: 370px;" />
          </el-form-item>
          <el-form-item label="最高占据分子轨道的能量（HOMO）">
            <el-input v-model="form.homo" style="width: 370px;" />
          </el-form-item>
          <el-form-item label="最低未占据分子轨道的能量（LUMO）">
            <el-input v-model="form.lumo" style="width: 370px;" />
          </el-form-item>
          <el-form-item label="最低未占据分子轨道的能量（LUMO+1）">
            <el-input v-model="form.lumoPlus1" style="width: 370px;" />
          </el-form-item>
          <el-form-item label="HOMO-LUMO能隙">
            <el-input v-model="form.homoLumoGap" style="width: 370px;" />
          </el-form-item>
          <el-form-item label="零点修正">
            <el-input v-model="form.zeroPointCorrection" style="width: 370px;" />
          </el-form-item>
          <el-form-item label="零点振动能">
            <el-input v-model="form.zpve" style="width: 370px;" />
          </el-form-item>
          <el-form-item label="电离势">
            <el-input v-model="form.vea" style="width: 370px;" />
          </el-form-item>
          <el-form-item label="电子亲和势">
            <el-input v-model="form.vip" style="width: 370px;" />
          </el-form-item>
          <el-form-item label="基本能隙">
            <el-input v-model="form.fundamentalGap" style="width: 370px;" />
          </el-form-item>
          <el-form-item label="偶极矩">
            <el-input v-model="form.dipoleMoment" style="width: 370px;" />
          </el-form-item>
          <el-form-item label="更新时间">
            <el-input v-model="form.updateTime" style="width: 370px;" />
          </el-form-item>
        </el-form>
        <div slot="footer" class="dialog-footer">
          <el-button type="text" style="margin-right: 15px" @click="crud.cancelCU">取消</el-button>
          <el-button :loading="crud.status.cu === 2" type="primary" @click="crud.submitCU">确认</el-button>
        </div>
      </el-dialog>
      <!--数据详情-->
      <el-dialog :close-on-click-modal="false" :visible.sync="detailFormVisible" width="950px">
        <el-descriptions title="矿物结构详细信息" direction="vertical" :column="4" border>
          <el-descriptions-item label="浮选试剂名称">{{ detailFormData.name }}</el-descriptions-item>
          <el-descriptions-item label="浮选药剂使用方法或工艺">{{ detailFormData.method }}</el-descriptions-item>
          <el-descriptions-item label="矿物种类" :span="2">
            <el-tag size="small">{{ getKindById(detailFormData.kindId) }}</el-tag>
          </el-descriptions-item>
          <el-descriptions-item label="真空中能量">{{ detailFormData.energyVacuum }}</el-descriptions-item>
          <el-descriptions-item label="SMD能量">{{ detailFormData.energySmd }}</el-descriptions-item>
          <el-descriptions-item label="溶剂自由能">{{ detailFormData.solvationFreeEnergy }}</el-descriptions-item>
          <el-descriptions-item label="最高占据分子轨道的能量（HOMO-1）">{{ detailFormData.homoMinus1 }}</el-descriptions-item>
          <el-descriptions-item label="最高占据分子轨道的能量（HOMO）">{{ detailFormData.homo }}</el-descriptions-item>
          <el-descriptions-item label="最低未占据分子轨道的能量（LUMO）">{{ detailFormData.lumo }}</el-descriptions-item>
          <el-descriptions-item label="最低未占据分子轨道的能量（LUMO+1）">{{ detailFormData.lumoPlus1 }}</el-descriptions-item>
          <el-descriptions-item label="HOMO-LUMO能隙">{{ detailFormData.homoLumoGap }}</el-descriptions-item>
          <el-descriptions-item label="零点修正">{{ detailFormData.zeroPointCorrection }}</el-descriptions-item>
          <el-descriptions-item label="零点振动能">{{ detailFormData.zpve }}</el-descriptions-item>
          <el-descriptions-item label="电离势">{{ detailFormData.vea }}</el-descriptions-item>
          <el-descriptions-item label="电子亲和势">{{ detailFormData.vip }}</el-descriptions-item>
          <el-descriptions-item label="基本能隙">{{ detailFormData.fundamentalGap }}</el-descriptions-item>
          <el-descriptions-item label="偶极矩">{{ detailFormData.dipoleMoment }}</el-descriptions-item>
        </el-descriptions>
        <div slot="footer" class="dialog-footer">
          <el-button type="warning" @click="detailFormVisible = false">关闭</el-button>
        </div>
      </el-dialog>
      <!--表格渲染-->
      <el-table ref="table" v-loading="crud.loading" :data="crud.data" size="small" style="width: 100%;" @selection-change="crud.selectionChangeHandler">
        <el-table-column type="selection" width="55" />
        <el-table-column prop="name" label="试剂名称" width="150" />
        <el-table-column prop="kindId" label="矿物类别">
          <template slot-scope="{ row }">
            <el-tag size="small">{{ getKindById(row.kindId) }}</el-tag>
          </template>
        </el-table-column>
        <el-table-column prop="method" label="使用方法或工艺" width="150" />
        <el-table-column prop="energyVacuum" label="真空中能量" />
        <el-table-column prop="energySmd" label="SMD能量" />
        <el-table-column prop="solvationFreeEnergy" label="溶剂自由能" />
<!--        <el-table-column prop="homoMinus1" label="HOMO-1" />-->
        <el-table-column prop="homo" label="HOMO" />
        <el-table-column prop="lumo" label="LUMO" />
<!--        <el-table-column prop="lumoPlus1" label="LUMO+1" />-->
<!--        <el-table-column prop="homoLumoGap" label="HOMO-LUMO能隙" />-->
<!--        <el-table-column prop="zeroPointCorrection" label="零点修正" />-->
        <el-table-column prop="zpve" label="零点振动能" />
<!--        <el-table-column prop="vea" label="电离势" />-->
<!--        <el-table-column prop="vip" label="电子亲和势" />-->
        <el-table-column prop="fundamentalGap" label="基本能隙" />
        <el-table-column prop="dipoleMoment" label="偶极矩" />
        <el-table-column
          v-if="checkPer(['admin','reagent:edit','reagent:del'])"
          label="操作"
          width="180px"
          align="center"
          fixed="right"
        >
          <template slot-scope="scope">
            <el-tooltip content="矿物详情" placement="top" effect="light">
              <el-button size="mini" type="info" icon="el-icon-message" @click="handleDetailClick(scope.row)" />
            </el-tooltip>
            <udOperation
              :data="scope.row"
              :permission="permission"
            />
          </template>
        </el-table-column>
      </el-table>
      <!--分页组件-->
      <pagination />
    </div>
  </div>
</template>

<script>
import crudReagent from '@/api/reagent'
import CRUD, { presenter, header, form, crud } from '@crud/crud'
import rrOperation from '@crud/RR.operation'
import crudOperation from '@crud/CRUD.operation'
import udOperation from '@crud/UD.operation'
import pagination from '@crud/Pagination'
import DateRangePicker from '@/components/DateRangePicker'
import { getKinds } from '@/api/kind'

const defaultForm = { reagentId: null, name: null, kindId: null, method: null, energyVacuum: null, energySmd: null, solvationFreeEnergy: null, homoMinus1: null, homo: null, lumo: null, lumoPlus1: null, homoLumoGap: null, zeroPointCorrection: null, zpve: null, vea: null, vip: null, fundamentalGap: null, dipoleMoment: null, createTime: null, updateTime: null }
export default {
  name: 'Reagent',
  components: { pagination, crudOperation, rrOperation, udOperation, DateRangePicker },
  mixins: [presenter(), header(), form(defaultForm), crud()],
  cruds() {
    return CRUD({ title: '浮选试剂', url: 'api/reagent', idField: 'reagentId', sort: 'reagentId,desc', crudMethod: { ...crudReagent }})
  },
  data() {
    return {
      permission: {
        add: ['admin', 'reagent:add'],
        edit: ['admin', 'reagent:edit'],
        del: ['admin', 'reagent:del']
      },
      kindDatas: [],
      detailFormData: {},
      rules: {
        reagentId: [
          { required: true, message: 'ID不能为空', trigger: 'blur' }
        ],
        name: [
          { required: true, message: '浮选试剂名称不能为空', trigger: 'blur' }
        ],
        kindId: [
          { required: true, message: '浮选矿物类别不能为空', trigger: 'blur' }
        ]
      },
      queryTypeOptions: [
        { key: 'name', display_name: '浮选试剂名称' }
      ],
      detailFormVisible: false
    }
  },
  methods: {
    // 钩子：在获取表格数据之前执行，false 则代表不获取数据
    [CRUD.HOOK.beforeRefresh]() {
      this.getKinds()
      return true
    },
    // 获取详情做的操作
    handleDetailClick(row) {
      this.detailFormData = row
      this.detailFormVisible = true
    },
    // 获取弹窗内类别数据
    getKinds() {
      getKinds({ enabled: true }).then(res => {
        this.kindDatas = res.content
      })
    },
    // 根据KindId来获取kind
    getKindById(kindId) {
      const kind = this.kindDatas.find(k => k.id === kindId)
      return kind ? kind.kind : '未知种类'
    }
  }
}
</script>

<style rel="stylesheet/scss" lang="scss" scoped>
::v-deep .vue-treeselect__control,::v-deep .vue-treeselect__placeholder,::v-deep .vue-treeselect__single-value {
  height: 30px;
  line-height: 30px;
}
.el-table td.el-table__cell div {
  display: inline-block;
}
</style>
