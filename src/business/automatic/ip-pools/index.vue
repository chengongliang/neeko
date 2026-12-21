<template>
  <layout-content :header="$t('automatic.ip_pool.name')" v-loading="loading">
    <complex-table
      :data="data"
      :pagination-config="paginationConfig"
      :search-config="searchConfig"
      @search="search"
      :selects.sync="selects"
    >
      <template #header>
        <div class="ko-toolbar-actions">
          <el-button size="small" type="primary" icon="el-icon-plus" @click="create()">
            {{ $t("commons.button.create") }}
          </el-button>
          <el-button size="small" type="danger" plain icon="el-icon-delete" :disabled="selects.length === 0" @click="del()">
            {{ $t("commons.button.delete") }}
          </el-button>
        </div>
      </template>
      <el-table-column type="selection" width="44" fix></el-table-column>
      <el-table-column sortable prop="name" :label="$t('commons.table.name')" min-width="140" show-overflow-tooltip />
      <el-table-column sortable prop="subnet" :label="$t('automatic.ip_pool.subnet')" min-width="160">
        <template v-slot:default="{ row }"><span class="ko-code-inline">{{ row.subnet }}</span></template>
      </el-table-column>
      <el-table-column sortable prop="ipUsed" :label="$t('automatic.ip_pool.ip_usage')" width="130">
        <template v-slot:default="{ row }">
          <el-link class="ko-mono" type="info" @click="openIpList(row)">{{ row.ipUsed }} / {{ row.ips.length }}</el-link>
        </template>
      </el-table-column>
      <el-table-column sortable prop="createdAt" :label="$t('commons.table.create_time')" width="154">
        <template v-slot:default="{ row }"><span class="ko-time-cell">{{ row.createdAt | datetimeFormat }}</span></template>
      </el-table-column>
      <fu-table-operations :buttons="buttons" :label="$t('commons.table.action')" width="84" />
    </complex-table>
  </layout-content>
</template>

<script>
import LayoutContent from "@/components/layout/LayoutContent"
import ComplexTable from "@/components/complex-table"
import {searchIpPool, deleteIpPoolBy} from "@/api/ip-pool"

export default {
  name: "IpPoolList",
  components: { LayoutContent, ComplexTable },
  data () {
    return {
      buttons: [
        {
          label: this.$t("commons.button.delete"), icon: "el-icon-delete",  click: (row) => {
            this.del(row.name)
          }
        },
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
          {
            field: "subnet",
            label: this.$t("automatic.ip_pool.subnet"),
            component: "FuComplexInput",
            defaultOperator: "eq"
          },
          { field: "created_at", label: this.$t("commons.table.create_time"), component: "FuComplexDate", valueFormat: "yyyy-MM-dd" },
        ]
      },
      paginationConfig: {
        currentPage: 1,
        pageSize: 10,
        total: 0
      },
      data: [],
      loading: false,
      selects: [],
    }
  },
  methods: {
    search (condition) {
      this.loading = true
      const { currentPage, pageSize } = this.paginationConfig
      searchIpPool(currentPage, pageSize, condition).then(data => {
        this.data = data.items
        this.paginationConfig.total = data.total
        this.loading = false
      })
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
            ps.push(deleteIpPoolBy(name))
          } else {
            for (const item of this.selects) {
              ps.push(deleteIpPoolBy(item.name))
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
    create () {
      this.$router.push({ name: "IpPoolCreate" })
    },
    openIpList (row) {
      this.$router.push({ name: "IpList", params: { name: row.name, subnet: row.subnet } })
    }
  },
  created () {
    this.search()
  }
}
</script>

<style scoped>

</style>