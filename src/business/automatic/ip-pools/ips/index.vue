<template>
  <layout-content v-loading="loading" :header="$t('automatic.ip_pool.ip_list')" :back-to="{ name: 'IpPoolList' }">
    <complex-table
            :data="data"
            :pagination-config="paginationConfig"
            :search-config="searchConfig"
            :selects.sync="selects"
            @search="search">
      <template #header>
        <div class="ko-toolbar-actions">
          <el-button size="small" type="primary" icon="el-icon-plus" @click="create()">
            {{ $t("commons.button.create") }}
          </el-button>
          <el-button size="small" icon="el-icon-refresh" @click="sync()">
            {{ $t("commons.button.sync") }}
          </el-button>
          <el-button size="small" type="danger" plain icon="el-icon-delete" :disabled="selects.length === 0" @click="del()">
            {{ $t("commons.button.delete") }}
          </el-button>
        </div>
      </template>
      <el-table-column type="selection" width="44" fix></el-table-column>
      <el-table-column sortable :label="$t('automatic.ip_pool.address')" prop="address" min-width="130">
        <template v-slot:default="{ row }"><span class="ko-mono">{{ row.address }}</span></template>
      </el-table-column>
      <el-table-column sortable prop="gateway" :label="$t('automatic.ip_pool.gateway')" min-width="130">
        <template v-slot:default="{ row }"><span class="ko-mono">{{ row.gateway }}</span></template>
      </el-table-column>
      <el-table-column sortable prop="dns1" :label="$t('automatic.ip_pool.dns1')" min-width="120">
        <template v-slot:default="{ row }"><span class="ko-mono">{{ row.dns1 }}</span></template>
      </el-table-column>
      <el-table-column sortable prop="dns2" :label="$t('automatic.ip_pool.dns2')" min-width="120">
        <template v-slot:default="{ row }"><span class="ko-mono">{{ row.dns2 }}</span></template>
      </el-table-column>
      <el-table-column sortable :label="$t('automatic.ip_pool.status')" prop="status" width="120">
        <template v-slot:default="{ row }">
          <span v-if="row.status === 'IP_AVAILABLE'" class="ko-status-pill is-success">
            <span class="ko-status-dot" aria-hidden="true"></span>
            <span>{{ $t("automatic.ip_pool.ip_available") }}</span>
          </span>
          <span v-else-if="row.status === 'IP_USED'" class="ko-status-pill is-running">
            <span class="ko-status-dot" aria-hidden="true"></span>
            <span>{{ $t("automatic.ip_pool.ip_used") }}</span>
          </span>
          <span v-else-if="row.status === 'IP_REACHABLE'" class="ko-status-pill is-warning">
            <span class="ko-status-dot" aria-hidden="true"></span>
            <span>{{ $t("automatic.ip_pool.ip_reachable") }}</span>
          </span>
          <span v-else-if="row.status === 'IP_LOCK'" class="ko-status-pill is-neutral">
            <span class="ko-status-dot" aria-hidden="true"></span>
            <span>{{ $t("automatic.ip_pool.ip_lock") }}</span>
          </span>
        </template>
      </el-table-column>
      <el-table-column sortable :label="$t('commons.table.create_time')" prop="createdAt" width="154">
        <template v-slot:default="{ row }"><span class="ko-time-cell">{{ row.createdAt | datetimeFormat }}</span></template>
      </el-table-column>
      <fu-table-operations :buttons="buttons" :label="$t('commons.table.action')" width="110" />
    </complex-table>
  </layout-content>

</template>

<script>
import LayoutContent from "@/components/layout/LayoutContent"
import ComplexTable from "@/components/complex-table"
import {deleteIpBy, syncIp, searchIp, updateIp} from "@/api/ip-pool"

export default {
  name: "IpList",
  components: { ComplexTable, LayoutContent },
  props: ["name", "subnet"],
  data () {
    return {
      buttons: [
        {
          label: this.$t("commons.button.lock"), icon: "el-icon-lock", click: (row) => {
            this.update(row)
          }
        },
        {
          label: this.$t("commons.button.delete"),
          icon: "el-icon-delete",
          click: (row) => {
            this.del(row.address)
          }
        },
      ],
      searchConfig: {
        quickPlaceholder: this.$t("commons.search.quickSearch"),
        components: [
          {
            field: "address",
            label: this.$t("automatic.ip_pool.address"),
            component: "FuComplexInput",
            defaultOperator: "eq"
          },
          {
            field: "status",
            label: this.$t("commons.table.status"),
            component: "FuComplexSelect",
            options: [
              { label: this.$t("automatic.ip_pool.ip_available"), value: "IP_AVAILABLE" },
              { label: this.$t("automatic.ip_pool.ip_lock"), value: "IP_LOCK" },
              { label: this.$t("automatic.ip_pool.ip_used"), value: "IP_USED" },
              { label: this.$t("automatic.ip_pool.ip_reachable"), value: "IP_REACHABLE" }
            ],
            multiple: true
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
      selects: []
    }
  },
  methods: {
    search (condition) {
      this.loading = true
      const { currentPage, pageSize } = this.paginationConfig
      searchIp(currentPage, pageSize, this.name, condition).then(data => {
        this.data = data.items
        this.paginationConfig.total = data.total
        this.loading = false
      })
    },
    create () {
      this.$router.push({ name: "IpCreate", params: { name: this.name, subnet: this.subnet } })
    },
    del (address) {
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
          if (address) {
            ps.push(deleteIpBy(this.name, address))
          } else {
            for (const item of this.selects) {
              ps.push(deleteIpBy(this.name, item.address))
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
    sync () {
      this.loading = true
      syncIp(this.name).then(() => {
        this.loading = false
        this.$message({
          type: "success",
          message: this.$t("commons.msg.sync_success")
        })
        this.search()
      })
    },
    update (row) {
      let operation = "LOCK"
      if (row.status === "IP_LOCK") {
        operation = "UNLOCK"
      }
      updateIp(this.name, row.address, {
        operation: operation
      }).then(() => {
        this.search()
        this.$message({
          type: "success",
          message: this.$t("commons.msg.update_success")
        })
      })
    }
  },
  created () {
    this.search()
  }
}
</script>

<style scoped>

</style>