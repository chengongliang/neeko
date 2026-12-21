<template>
  <layout-content :header="$t('automatic.region.name')" :description="$t('automatic.region.description')" v-loading="loading">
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
          <el-button size="small" type="danger" plain icon="el-icon-delete" @click="del()" :disabled="selects.length === 0">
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
      <el-table-column sortable prop="regionVars['provider']" :label="$t('automatic.cloud_provider')" min-width="130">
        <template v-slot:default="{row}">
          <cloud-providers :provider="row.regionVars['provider']"></cloud-providers>
        </template>
      </el-table-column>
      <el-table-column sortable prop="datacenter" :label="$t('automatic.datacenter')" min-width="140" show-overflow-tooltip />
      <el-table-column sortable prop="createdAt" :label="$t('commons.table.create_time')" width="154">
        <template v-slot:default="{ row }"><span class="ko-time-cell">{{ row.createdAt | datetimeFormat }}</span></template>
      </el-table-column>
      <fu-table-operations :buttons="buttons" :label="$t('commons.table.action')" width="110" />
    </complex-table>

    <el-dialog :title="$t('automatic.detail')" width="600px" :visible.sync="openDetail" append-to-body>
      <table class="myTable ko-dialog-table" v-if="item.provider === 'vSphere'">
        <tbody>
          <tr><td>{{ $t("commons.table.name") }}</td><td>{{ item.name }}</td></tr>
          <tr><td>{{ $t("automatic.cloud_provider") }}</td><td>{{ item.regionVars.provider }}</td></tr>
          <tr><td>{{ $t("automatic.datacenter") }}</td><td>{{ item.datacenter }}</td></tr>
          <tr><td>{{ $t("automatic.region.vcenter_host") }}</td><td class="ko-mono">{{ item.regionVars.host }}</td></tr>
          <tr><td>{{ $t("automatic.region.vcenter_username") }}</td><td class="ko-mono">{{ item.regionVars.username }}</td></tr>
        </tbody>
      </table>
      <table class="myTable ko-dialog-table" v-if="item.provider === 'FusionCompute'">
        <tbody>
          <tr><td>{{ $t("commons.table.name") }}</td><td>{{ item.name }}</td></tr>
          <tr><td>{{ $t("automatic.cloud_provider") }}</td><td>{{ item.regionVars.provider }}</td></tr>
          <tr><td>{{ $t("automatic.datacenter") }}</td><td>{{ item.datacenter }}</td></tr>
          <tr><td>{{ $t("automatic.region.fusionCompute_server") }}</td><td class="ko-mono">{{ item.regionVars.server }}</td></tr>
          <tr><td>{{ $t("automatic.region.vcenter_username") }}</td><td class="ko-mono">{{ item.regionVars.user }}</td></tr>
        </tbody>
      </table>
      <table class="myTable ko-dialog-table" v-if="item.provider === 'OpenStack'">
        <tbody>
          <tr><td>{{ $t("commons.table.name") }}</td><td>{{ item.name }}</td></tr>
          <tr><td>{{ $t("automatic.cloud_provider") }}</td><td>{{ item.regionVars.provider }}</td></tr>
          <tr><td>{{ $t("automatic.datacenter") }}</td><td>{{ item.datacenter }}</td></tr>
          <tr><td>{{ $t("automatic.region.openstack_identity") }}</td><td class="ko-mono">{{ item.regionVars.identity }}</td></tr>
          <tr><td>{{ $t("automatic.region.vcenter_username") }}</td><td class="ko-mono">{{ item.regionVars.username }}</td></tr>
          <tr><td>{{ $t("automatic.region.openstack_project") }}</td><td class="ko-mono">{{ item.regionVars.projectId }}</td></tr>
          <tr><td>{{ $t("automatic.region.openstack_domain") }}</td><td>{{ item.regionVars.domainName }}</td></tr>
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
import {searchRegion, deleteRegionBy} from "@/api/region"
import LayoutContent from "@/components/layout/LayoutContent"
import CloudProviders from "@/components/cloud-providers"

export default {
  name: "RegionList",
  components: { CloudProviders, ComplexTable, LayoutContent },
  data () {
    return {
      buttons: [
        {
          label: this.$t("commons.button.edit"),
          icon: "el-icon-edit",
          click: (row) => {
            this.$router.push({ name: "RegionEdit", params: { name: row.name } })
          }
        },
        {
          label: this.$t("commons.button.delete"),
          icon: "el-icon-delete",

          click: (row) => {
            this.del(row.name)
          }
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
          {
            field: "created_at",
            label: this.$t("commons.table.create_time"),
            component: "FuComplexDate",
            valueFormat: "yyyy-MM-dd"
          }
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
      openDetail: false,
      item: {
        regionVars:{},
        datacenter: ""
      }
    }
  },
  methods: {
    search (condition) {
      this.loading = true
      const { currentPage, pageSize } = this.paginationConfig
      searchRegion(currentPage, pageSize, condition).then(data => {
        this.loading = false
        this.data = data.items
        this.paginationConfig.total = data.total
      })
    },
    create () {
      this.$router.push({ path: "/automatic/regions/create" })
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
            ps.push(deleteRegionBy(name))
          } else {
            for (const item of this.selects) {
              ps.push(deleteRegionBy(item.name))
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
    }
  },
  created () {
    this.search()
  }
}
</script>
