<template>
  <div class="app-container">
    <!--工具栏-->
    <div class="head-container">
      <div v-if="crud.props.searchToggle">
        <!-- 搜索 -->
        <label class="el-form-item-label">矿物名称</label>
        <el-input v-model="query.name" clearable placeholder="矿物名称" style="width: 185px;" class="filter-item" @keyup.enter.native="crud.toQuery" />
        <label class="el-form-item-label">矿物化学式</label>
        <el-input v-model="query.chemicalFormula" clearable placeholder="矿物化学式" style="width: 185px;" class="filter-item" @keyup.enter.native="crud.toQuery" />
        <rrOperation :crud="crud" />
      </div>
      <!--如果想在工具栏加入更多按钮，可以使用插槽方式， slot = 'left' or 'right'-->
      <crudOperation :permission="permission" />
      <!--表单组件-->
      <el-dialog :close-on-click-modal="false" :before-close="crud.cancelCU" :visible.sync="crud.status.cu > 0" :title="crud.status.title" width="800px">
        <el-form ref="form" :model="form" :rules="rules" size="small" label-width="150px">
          <el-form-item label="矿物名称" prop="name">
            <el-input v-model="form.name" :style="formItemWidth" />
          </el-form-item>
          <el-form-item label="矿物种类" prop="kindId">
            <el-select
              v-model="form.kindId"
              :load-options="getKinds"
              style="width: 178px"
              placeholder="选择类别"
            >
              <el-option
                v-for="item in kindDatas"
                :key="item.kind"
                :label="item.kind"
                :value="item.id"
              />
            </el-select>
          </el-form-item>
          <el-form-item label="矿物中所含元素组成">
            <el-input v-model="form.elementComposition" :style="formItemWidth" />
          </el-form-item>
          <el-form-item label="矿物化学式">
            <el-input v-model="form.chemicalFormula" :style="formItemWidth" />
          </el-form-item>
          <el-form-item label="矿物晶体结构图">
            <el-input v-model="form.crystalStructure" :rows="3" type="textarea" :style="formItemWidth" />
          </el-form-item>
          <el-form-item label="矿物晶体空间群">
            <el-input v-model="form.crystalSpaceGroup" :style="formItemWidth" />
          </el-form-item>
          <el-form-item label="主要理解面">
            <el-input v-model="form.mainCleavagePlane1" :style="formItemWidth" />
          </el-form-item>
          <el-form-item label="主要理解面1侧视图">
            <el-input v-model="form.mainCleavagePlane1Sideview" :rows="3" type="textarea" :style="formItemWidth" />
          </el-form-item>
          <el-form-item label="主要理解面1俯视图">
            <el-input v-model="form.mainCleavagePlane1Topview" :rows="3" type="textarea" :style="formItemWidth" />
          </el-form-item>
          <el-form-item label="更新时间">
            <el-input v-model="form.updateTime" :style="formItemWidth" />
          </el-form-item>
          <el-form-item label="用于计算矿物性质的计算方法">
            <el-input v-model="form.calculationMethod1" :style="formItemWidth" />
          </el-form-item>
          <el-form-item label="电子能级能量">
            <el-input v-model="form.electionEnergyEv1" :style="formItemWidth" />
          </el-form-item>
          <el-form-item label="电荷分布情况">
            <el-input v-model="form.chargeDistribution1" :style="formItemWidth" />
          </el-form-item>
          <el-form-item label="能带间隙">
            <el-input v-model="form.bandGap1" :style="formItemWidth" />
          </el-form-item>
          <el-form-item label="能带分布情况图">
            <el-input v-model="form.energyBand1" :style="formItemWidth" />
          </el-form-item>
          <el-form-item label="态密度分布情况图">
            <el-input v-model="form.densityOfState1" :style="formItemWidth" />
          </el-form-item>
          <el-form-item label="用于计算表面性质的计算方法">
            <el-input v-model="form.calculationMethod2" :style="formItemWidth" />
          </el-form-item>
          <el-form-item label="表面原子层数">
            <el-input v-model="form.numberOfAtomicLayers1" :style="formItemWidth" />
          </el-form-item>
          <el-form-item label="表面能量">
            <el-input v-model="form.surfaceEnergyJm21" :style="formItemWidth" />
          </el-form-item>
          <el-form-item label="表面电荷分布情况图">
            <el-input v-model="form.chargeDistribution2" :style="formItemWidth" />
          </el-form-item>
          <el-form-item label="表面能带间隙">
            <el-input v-model="form.bandGapEv2" :style="formItemWidth" />
          </el-form-item>
          <el-form-item label="表面能带分布情况图">
            <el-input v-model="form.energyBand2" :style="formItemWidth" />
          </el-form-item>
          <el-form-item label="表面电子态密度分布情况图">
            <el-input v-model="form.densityOfState2" :style="formItemWidth" />
          </el-form-item>
        </el-form>
        <div slot="footer" class="dialog-footer">
          <el-button type="text" @click="crud.cancelCU">取消</el-button>
          <el-button :loading="crud.status.cu === 2" type="primary" @click="crud.submitCU">确认</el-button>
        </div>
      </el-dialog>
      <!--数据详情-->
      <el-dialog :close-on-click-modal="false" :visible.sync="detailFormVisible" :title="crud.status.title" width="800px">
        <el-descriptions title="矿物结构详细信息" :model="form" direction="vertical" :column="4" border>
          <el-descriptions-item label="矿物名称">{{ form.name }}</el-descriptions-item>
          <el-descriptions-item label="矿物种类">
            <el-tag size="small">氧化物</el-tag>
          </el-descriptions-item>
          <el-descriptions-item label="元素组成">{{ form.name }}</el-descriptions-item>
          <el-descriptions-item label="化学式">Fe,O</el-descriptions-item>
          <el-descriptions-item label="晶体结构" :span="2">Fe,O</el-descriptions-item>
          <el-descriptions-item label="晶体空间群">Fe,O</el-descriptions-item>
          <el-descriptions-item label="主要理解面">Fe,O</el-descriptions-item>
          <el-descriptions-item label="主要理解面侧视图" :span="2">Fe,O</el-descriptions-item>
          <el-descriptions-item label="主要理解面俯视图" :span="2">Fe,O</el-descriptions-item>
          <el-descriptions-item label="矿物性质计算方法" :span="2">Fe,O</el-descriptions-item>
          <el-descriptions-item label="电子能级能量">Fe,O</el-descriptions-item>
          <el-descriptions-item label="电荷分布">Fe,O</el-descriptions-item>
          <el-descriptions-item label="能带间隙">Fe,O</el-descriptions-item>
          <el-descriptions-item label="态密度分布">Fe,O</el-descriptions-item>
          <el-descriptions-item label="表面性质计算方法" :span="2">Fe,O</el-descriptions-item>
          <el-descriptions-item label="表面原子层数">Fe,O</el-descriptions-item>
          <el-descriptions-item label="表面能量">Fe,O</el-descriptions-item>
          <el-descriptions-item label="表面电荷分布">Fe,O</el-descriptions-item>
          <el-descriptions-item label="表面能带间隙">Fe,O</el-descriptions-item>
          <el-descriptions-item label="表面能带分布">Fe,O</el-descriptions-item>
          <el-descriptions-item label="表面电子态密度">江苏省苏州市吴中区吴中大道 1188 号</el-descriptions-item>
        </el-descriptions>
        <div slot="footer" class="dialog-footer">
          <el-button type="warning" @click="detailFormVisible = false">关闭</el-button>
        </div>
      </el-dialog>
      <!--表格渲染-->
      <el-table ref="table" v-loading="crud.loading" :data="crud.data" size="small" style="width: 100%;" @selection-change="crud.selectionChangeHandler">
        <el-table-column type="selection" width="55" />
        <el-table-column prop="name" label="矿物名称" />
        <el-table-column prop="kindId" label="矿物种类">
          <template slot-scope="{ row }">
            {{ getKindById(row.kindId) }}
          </template>
        </el-table-column>
        <el-table-column prop="elementComposition" label="元素组成" />
        <el-table-column prop="chemicalFormula" label="化学式" />
        <el-table-column prop="crystalStructure" label="晶体结构">
          <template slot-scope="{ row }">
            <el-image
              :src=" row.crystalStructure "
              :preview-src-list="[row.crystalStructure]"
              fit="contain"
              lazy
              class="el-avatar"
            >
              <div slot="error">
                <i class="el-icon-document" />
              </div>
            </el-image>
          </template>
        </el-table-column>
        <el-table-column prop="crystalSpaceGroup" label="晶体空间群" />
        <el-table-column prop="mainCleavagePlane1" label="主要理解面" />
        <el-table-column prop="mainCleavagePlane1Sideview" label="侧视图">
          <template slot-scope="{ row }">
            <el-image
              :src=" row.mainCleavagePlane1Sideview "
              :preview-src-list="[row.mainCleavagePlane1Sideview]"
              fit="contain"
              lazy
              class="el-avatar"
            >
              <div slot="error">
                <i class="el-icon-document" />
              </div>
            </el-image>
          </template>
        </el-table-column>
        <el-table-column prop="mainCleavagePlane1Topview" label="俯视图">
          <template slot-scope="{ row }">
            <el-image
              :src=" row.mainCleavagePlane1Topview "
              :preview-src-list="[row.mainCleavagePlane1Topview]"
              fit="contain"
              lazy
              class="el-avatar"
            >
              <div slot="error">
                <i class="el-icon-document" />
              </div>
            </el-image>
          </template>
        </el-table-column>
        <el-table-column prop="calculationMethod1" label="矿物性质计算方法" />
        <el-table-column prop="electionEnergyEv1" label="电子能级能量" />
        <el-table-column prop="chargeDistribution1" label="电荷分布" />
        <el-table-column prop="bandGap1" label="能带间隙" />
        <el-table-column prop="energyBand1" label="能带分布">
          <template slot-scope="{ row }">
            <el-image
              :src=" row.energyBand1 "
              :preview-src-list="[row.energyBand1]"
              fit="contain"
              lazy
              class="el-avatar"
            >
              <div slot="error">
                <i class="el-icon-document" />
              </div>
            </el-image>
          </template>
        </el-table-column>
        <el-table-column prop="densityOfState1" label="态密度分布">
          <template slot-scope="{ row }">
            <el-image
              :src=" row.densityOfState1 "
              :preview-src-list="[row.densityOfState1]"
              fit="contain"
              lazy
              class="el-avatar"
            >
              <div slot="error">
                <i class="el-icon-document" />
              </div>
            </el-image>
          </template>
        </el-table-column>
        <el-table-column prop="calculationMethod2" label="表面性质计算方法" />
        <el-table-column prop="numberOfAtomicLayers1" label="表面原子层数" />
        <el-table-column prop="surfaceEnergyJm21" label="表面能量" />
        <el-table-column prop="chargeDistribution2" label="表面电荷分布">
          <template slot-scope="{ row }">
            <el-image
              :src=" row.chargeDistribution2 "
              :preview-src-list="[row.chargeDistribution2]"
              fit="contain"
              lazy
              class="el-avatar"
            >
              <div slot="error">
                <i class="el-icon-document" />
              </div>
            </el-image>
          </template>
        </el-table-column>
        <el-table-column prop="bandGapEv2" label="表面能带间隙" />
        <el-table-column prop="energyBand2" label="表面能带分布">
          <template slot-scope="{ row }">
            <el-image
              :src=" row.energyBand2 "
              :preview-src-list="[row.energyBand2]"
              fit="contain"
              lazy
              class="el-avatar"
            >
              <div slot="error">
                <i class="el-icon-document" />
              </div>
            </el-image>
          </template>
        </el-table-column>
        <el-table-column prop="densityOfState2" label="表面电子态密度">
          <template slot-scope="{ row }">
            <el-image
              :src=" row.densityOfState2 "
              :preview-src-list="[row.densityOfState2]"
              fit="contain"
              lazy
              class="el-avatar"
            >
              <div slot="error">
                <i class="el-icon-document" />
              </div>
            </el-image>
          </template>
        </el-table-column>
        <el-table-column v-if="checkPer(['admin','crystal:edit','crystal:del'])" label="操作" width="180px" align="center">
          <template slot-scope="scope">
            <el-button size="mini" type="info" icon="el-icon-message" @click="handleDetailClick"/>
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
import crudCrystal from '@/api/crystal'
import CRUD, { presenter, header, form, crud } from '@crud/crud'
import rrOperation from '@crud/RR.operation'
import crudOperation from '@crud/CRUD.operation'
import udOperation from '@crud/UD.operation'
import pagination from '@crud/Pagination'
import '@riophae/vue-treeselect/dist/vue-treeselect.css'
import { getKinds } from '@/api/kind'

const defaultForm = { crystalId: null, name: null, kindId: null, elementComposition: null, chemicalFormula: null, crystalStructure: null, crystalSpaceGroup: null, mainCleavagePlane1: null, mainCleavagePlane1Sideview: null, mainCleavagePlane1Topview: null, createTime: null, updateTime: null, calculationMethod1: null, electionEnergyEv1: null, chargeDistribution1: null, bandGap1: null, energyBand1: null, densityOfState1: null, calculationMethod2: null, numberOfAtomicLayers1: null, surfaceEnergyJm21: null, chargeDistribution2: null, bandGapEv2: null, energyBand2: null, densityOfState2: null }
export default {
  name: 'Crystal',
  components: { pagination, crudOperation, rrOperation, udOperation },
  mixins: [presenter(), header(), form(defaultForm), crud()],
  cruds() {
    return CRUD({ title: '矿物结构', url: 'api/crystal', idField: 'crystalId', sort: 'crystalId,desc', crudMethod: { ...crudCrystal }})
  },
  data() {
    return {
      formItemWidth: '400px',
      permission: {
        add: ['admin', 'crystal:add'],
        edit: ['admin', 'crystal:edit'],
        del: ['admin', 'crystal:del']
      },
      kindDatas: [],
      rules: {
        crystalId: [
          { required: true, message: 'ID不能为空', trigger: 'blur' }
        ],
        name: [
          { required: true, message: '矿物名称不能为空', trigger: 'blur' }
        ],
        kindId: [
          { required: true, message: '矿物种类不能为空', trigger: 'blur' }
        ]
      },
      queryTypeOptions: [
        { key: 'name', display_name: '矿物名称' },
        { key: 'chemicalFormula', display_name: '矿物化学式' }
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
    // 新增与编辑前做的操作
    [CRUD.HOOK.afterToCU](crud, form) {
      form.enabled = `${form.enabled}`
    },
    // 获取详情做的操作
    handleDetailClick() {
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
