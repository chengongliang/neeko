<template>
  <layout-content :header="$t('automatic.plan.name')" :description="$t('automatic.plan.description')" v-loading="loading">
    <complex-table
      :data="data"
      :pagination-config="paginationConfig"
      :search-config="searchConfig"
      @search="search"
      :selects.sync="selects"
    >
      <template #header>
        <div class="ko-toolbar-actions">
          <el-button size="small" type="primary" icon="el-icon-plus" @click="create()" v-permission="['ADMIN']">
            {{ $t("commons.button.create") }}
          </el-button>
          <el-button size="small" icon="el-icon-key" @click="onGrant()" v-permission="['ADMIN']">
            {{ $t("commons.button.authorize") }}
          </el-button>
          <el-button size="small" type="danger" plain icon="el-icon-delete" @click="del()" v-permission="['ADMIN']" :disabled="selects.length === 0">
            {{ $t("commons.button.delete") }}
          </el-button>
        </div>
      </template>
      <el-table-column type="selection" width="44" fix></el-table-column>
      <el-table-column sortable prop="name" :label="$t('commons.table.name')" min-width="140" show-overflow-tooltip>
        <template v-slot:default="{ row }">
          <el-link type="info" @click="openDetailPage(row)">{{ row.name }}</el-link>
        </template>
      </el-table-column>
      <el-table-column sortable prop="region" :label="$t('automatic.region.name')" min-width="120" show-overflow-tooltip />
      <el-table-column sortable prop="zones" :label="$t('automatic.zone.name')" min-width="150">
        <template v-slot:default="{ row }">
          <div class="tag-group" v-if="row.zones && row.zones.length">
            <el-tag v-for="zoneName in row.zones" :key="zoneName" size="mini" type="info">{{ zoneName }}</el-tag>
          </div>
          <span v-else>-</span>
        </template>
      </el-table-column>
      <el-table-column sortable prop="projects" v-if="isAdmin" :label="$t('project.project')" min-width="140">
        <template v-slot:default="{ row }">
          <div class="tag-group" v-if="row.projects && row.projects.length">
            <el-tag v-for="name in row.projects" :key="name" size="mini" type="info">{{ name }}</el-tag>
          </div>
          <span v-else>-</span>
        </template>
      </el-table-column>
      <el-table-column sortable prop="createdAt" :label="$t('commons.table.create_time')" width="154">
        <template v-slot:default="{ row }"><span class="ko-time-cell">{{ row.createdAt | datetimeFormat }}</span></template>
      </el-table-column>
      <fu-table-operations v-if="isAdmin" :buttons="buttons" :label="$t('commons.table.action')" width="110" />
    </complex-table>

    <el-dialog :title="$t('automatic.detail')" width="580px" :visible.sync="openDetail" append-to-body>
      <table class="myTable ko-dialog-table">
        <tbody>
          <tr><td>{{ $t("commons.table.name") }}</td><td>{{ item.name }}</td></tr>
          <tr><td>{{ $t("automatic.region.name") }}</td><td>{{ item.region }}</td></tr>
          <tr>
            <td>{{ $t("automatic.zone.name") }}</td>
            <td>{{ (item.zones || []).join(", ") || "-" }}</td>
          </tr>
          <tr>
            <td>{{ $t("automatic.plan.deploy_template") }}</td>
            <td>{{ item.deployTemplate ? $t("automatic.plan." + item.deployTemplate) : "-" }}</td>
          </tr>
          <tr><td>{{ $t("automatic.plan.master_model") }}</td><td>{{ item.planVars.masterModel }}</td></tr>
          <tr><td>{{ $t("automatic.plan.worker_model") }}</td><td>{{ item.planVars.workerModel }}</td></tr>
        </tbody>
      </table>
      <span slot="footer" class="dialog-footer">
        <el-button @click="openDetail = false">{{ $t("commons.button.close") }}</el-button>
      </span>
    </el-dialog>
  </layout-content>
</template>
<script>
import ComplexTable from "@/components/complex-table"
import {searchPlans, deletePlanBy} from "@/api/plan"
import LayoutContent from "@/components/layout/LayoutContent"
import {checkPermission} from "@/utils/permisstion"

export default {
  name: "PlanList",
  components: { ComplexTable, LayoutContent },
  data () {
    return {
      loading: false,
      buttons: [
        {
          label: this.$t("commons.button.edit"),
          icon: "el-icon-edit",
          click: (row) => {
            this.$router.push({ name: "PlanEdit", params: { name: row.name } })
          },
          disabled: !checkPermission("ADMIN")
        },
        {
          label: this.$t("commons.button.delete"),
          icon: "el-icon-delete",
          click: (row) => {
            this.del(row.name)
          },
          disabled: !checkPermission("ADMIN")
        }
      ],
      searchConfig: {
        quickPlaceholder: this.$t("commons.search.quickSearch"),
        components: [
          {
            field: "name",
            label: this.$t("commons.table.name"),
            component: "FuComplexInput",
            defaultOperator: "eq"
          },
          { field: "created_at", label: this.$t("commons.table.create_time"), component: "FuComplexDate", valueFormat: "yyyy-MM-dd" }
        ]
      },
      paginationConfig: {
        currentPage: 1,
        pageSize: 10,
        total: 0
      },
      data: [],
      selects: [],
      item: {
        zones: [],
        planVars: {}
      },
      openDetail: false,
      isAdmin: checkPermission('ADMIN')
    }
  },
  methods: {
    search (condition) {
      this.loading = true
      const { currentPage, pageSize } = this.paginationConfig
      searchPlans(currentPage, pageSize, condition).then(data => {
        this.loading = false
        this.data = data.items
        this.paginationConfig.total = data.total
      })
    },
    create () {
      this.$router.push({ name: "PlanCreate" })
    },
    onGrant() {
      this.$router.push({ name: "ProjectAuthorizationList" })
    },
    del (name) {
      this.$confirm(
        this.$t("commons.confirm_message.delete"),
        this.$t("commons.message_box.prompt"),
        {
          confirmButtonText: this.$t("commons.button.confirm"),
          cancelButtonText: this.$t("commons.button.cancel"),
          type: "warning"
        }
      )
        .then(() => {
          const ps = []
          if (name) {
            ps.push(deletePlanBy(name))
          } else {
            for (const item of this.selects) {
              ps.push(deletePlanBy(item.name))
            }
          }
          Promise.all(ps).then(() => {
            this.search()
            this.$message({
              type: "success",
              message: this.$t("commons.msg.delete_success")
            })
          }).catch(() => {
            this.search()
          })
        })
    },
    openDetailPage (row) {
      this.openDetail = true
      this.item = row
    },
  },
  created () {
    this.search()
  }
}
</script>

<style lang="scss" scoped>
.tag-group {
  display: inline-flex;
  flex-wrap: wrap;
  gap: 4px;
}
</style>

