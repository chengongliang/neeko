<template>
  <layout-content :header="$t('automatic.zone.name')" :description="$t('automatic.zone.description')" v-loading="loading">
    <complex-table
      ref="zoneData"
      :row-key="getRowKeys"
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
      <el-table-column type="selection" :reserve-selection="true" width="44" fix></el-table-column>
      <el-table-column sortable prop="name" :label="$t('commons.table.name')" min-width="140" show-overflow-tooltip>
        <template v-slot:default="{row}">
          <el-link type="info" @click="openDetailPage(row)">{{ row.name }}</el-link>
        </template>
      </el-table-column>
      <el-table-column sortable prop="regionName" :label="$t('automatic.region.name')" min-width="140" show-overflow-tooltip />
      <el-table-column sortable prop="status" :label="$t('commons.table.status')" width="160">
        <template v-slot:default="{ row }">
          <span v-if="row.status === 'READY'" class="ko-status-pill is-success">
            <span class="ko-status-dot" aria-hidden="true"></span>
            <span>{{ $t("automatic.zone.ready") }}</span>
          </span>
          <span v-else-if="row.status === 'INITIALIZING'" class="ko-status-pill is-running">
            <i class="el-icon-loading" aria-hidden="true"></i>
            <span>{{ $t("automatic.zone.initializing") }}</span>
          </span>
          <button v-else-if="row.status === 'UPLOADIMAGERROR'" type="button" class="ko-status-pill is-danger is-clickable" @click="openErrMsgPage(row)">
            <span class="ko-status-dot" aria-hidden="true"></span>
            <span>{{ $t("automatic.zone.uploadImageError") }}</span>
            <i class="el-icon-arrow-right ko-status-action-icon" aria-hidden="true"></i>
          </button>
          <span v-else class="ko-status-pill is-neutral">{{ row.status }}</span>
        </template>
      </el-table-column>
      <el-table-column sortable prop="createdAt" :label="$t('commons.table.create_time')" width="154">
        <template v-slot:default="{ row }"><span class="ko-time-cell">{{ row.createdAt | datetimeFormat }}</span></template>
      </el-table-column>
      <fu-table-operations :buttons="buttons" :label="$t('commons.table.action')" width="110" />
    </complex-table>

    <el-dialog :title="$t('commons.button.error_msg')" width="580px" :visible.sync="openErrorMsg" append-to-body>
      <pre class="ko-log-block">{{ row.message || '-' }}</pre>
      <span slot="footer" class="dialog-footer">
        <el-button @click="openErrorMsg = false">{{ $t("commons.button.cancel") }}</el-button>
        <el-button type="primary" @click="uploadTemplate(row.name)">{{ $t("commons.button.retry") }}</el-button>
      </span>
    </el-dialog>

    <el-dialog :title="$t('automatic.detail')" width="620px" :visible.sync="openDetail" append-to-body>
      <table class="myTable ko-dialog-table" v-if="item.provider === 'vSphere'">
        <tbody>
          <tr><td>{{ $t("commons.table.name") }}</td><td>{{ item.name }}</td></tr>
          <tr><td>{{ $t("automatic.region.name") }}</td><td>{{ item.regionName }}</td></tr>
          <tr v-if="item.cloudVars.resourceType !== 'host'"><td>{{ $t("automatic.zone.resource_pool") }}</td><td>{{ item.cloudVars.resource }}</td></tr>
          <tr><td>{{ $t("automatic.zone.host") }}</td><td>{{ item.cloudVars.hostSystem }}</td></tr>
          <tr><td>{{ $t("automatic.zone.datastore") }}</td><td>{{ item.cloudVars.datastore }}</td></tr>
          <tr><td>{{ $t("automatic.zone.network") }}</td><td>{{ item.cloudVars.network }}</td></tr>
          <tr v-if="item.cloudVars.templateType === 'customize'"><td>{{ $t("automatic.zone.template") }}</td><td>{{ item.cloudVars.imageName }}</td></tr>
          <tr v-if="item.cloudVars.templateType === 'customize'"><td>{{ $t("automatic.zone.port") }}</td><td class="ko-mono">{{ item.cloudVars.port }}</td></tr>
          <tr v-if="item.cloudVars.templateType === 'customize'"><td>{{ $t("credential.credential") }}</td><td>{{ item.credentialName }}</td></tr>
          <tr><td>{{ $t("automatic.ip_pool.name") }}</td><td>{{ item.ipPool.name }}</td></tr>
        </tbody>
      </table>
      <table class="myTable ko-dialog-table" v-if="item.provider === 'FusionCompute'">
        <tbody>
          <tr><td>{{ $t("commons.table.name") }}</td><td>{{ item.name }}</td></tr>
          <tr><td>{{ $t("automatic.region.name") }}</td><td>{{ item.regionName }}</td></tr>
          <tr><td>{{ $t("automatic.zone.cluster") }}</td><td>{{ item.cloudVars.cluster }}</td></tr>
          <tr><td>{{ $t("automatic.zone.datastore") }}</td><td>{{ item.cloudVars.datastore }}</td></tr>
          <tr><td>{{ $t("automatic.zone.network") }}</td><td>{{ item.cloudVars.portgroup }}</td></tr>
          <tr v-if="item.cloudVars.templateType === 'customize'"><td>{{ $t("automatic.zone.template") }}</td><td>{{ item.cloudVars.imageName }}</td></tr>
          <tr v-if="item.cloudVars.templateType === 'customize'"><td>{{ $t("automatic.zone.port") }}</td><td class="ko-mono">{{ item.cloudVars.port }}</td></tr>
          <tr v-if="item.cloudVars.templateType === 'customize'"><td>{{ $t("credential.credential") }}</td><td>{{ item.credentialName }}</td></tr>
          <tr><td>{{ $t("automatic.ip_pool.name") }}</td><td>{{ item.ipPool.name }}</td></tr>
        </tbody>
      </table>
      <table class="myTable ko-dialog-table" v-if="item.provider === 'OpenStack'">
        <tbody>
          <tr><td>{{ $t("commons.table.name") }}</td><td>{{ item.name }}</td></tr>
          <tr><td>{{ $t("automatic.region.name") }}</td><td>{{ item.regionName }}</td></tr>
          <tr><td>{{ $t("automatic.zone.cluster") }}</td><td>{{ item.cloudVars.cluster }}</td></tr>
          <tr><td>{{ $t("automatic.zone.storageType") }}</td><td>{{ item.cloudVars.storageType }}</td></tr>
          <tr><td>{{ $t("automatic.zone.network") }}</td><td>{{ item.cloudVars.network }}</td></tr>
          <tr><td>{{ $t("automatic.zone.security_group") }}</td><td>{{ item.cloudVars.securityGroup }}</td></tr>
          <tr v-if="item.cloudVars.templateType === 'customize'"><td>{{ $t("automatic.zone.template") }}</td><td>{{ item.cloudVars.template }}</td></tr>
          <tr v-if="item.cloudVars.templateType === 'customize'"><td>{{ $t("automatic.zone.port") }}</td><td class="ko-mono">{{ item.cloudVars.port }}</td></tr>
          <tr v-if="item.cloudVars.templateType === 'customize'"><td>{{ $t("credential.credential") }}</td><td>{{ item.credentialName }}</td></tr>
          <tr><td>{{ $t("automatic.ip_pool.name") }}</td><td>{{ item.ipPool.name }}</td></tr>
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
import {searchZone, deleteZoneBy, uploadImage} from "@/api/zone"
import LayoutContent from "@/components/layout/LayoutContent"
import {listRegistryAll} from "@/api/system-setting"

export default {
  name: "ZoneList",
  components: { ComplexTable, LayoutContent },
  data () {
    return {
      loading: false,
      buttons: [
        {
          label: this.$t("commons.button.edit"),
          icon: "el-icon-edit",
          click: (row) => {
            this.$router.push({ name: "ZoneEdit", params: { name: row.name } })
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
            field: "status",
            label: this.$t("commons.table.status"),
            component: "FuComplexSelect",
            options: [
              { label: this.$t("automatic.zone.ready"), value: "READY" },
              { label: this.$t("automatic.zone.initializing"), value: "INITIALIZING" },
              { label: this.$t("automatic.zone.uploadImageError"), value: "UPLOADIMAGERROR" }
            ],
            multiple: true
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
      selects: [],
      openDetail: false,
      item: {
        cloudVars: {},
        ipPool: {
          ips: []
        },
        provider: ""
      },
      timer: null,
      openErrorMsg: false,
      row: {},
    }
  },
  methods: {
    getRowKeys (row) {
      return row.name
    },
    search (condition) {
      this.loading = true
      this.$refs.zoneData?.clearSelection()
      const { currentPage, pageSize } = this.paginationConfig
      searchZone(currentPage, pageSize, condition).then(data => {
        this.loading = false
        this.data = data.items
        this.paginationConfig.total = data.total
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
            ps.push(deleteZoneBy(name))
          } else {
            for (const item of this.selects) {
              ps.push(deleteZoneBy(item.name))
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
      listRegistryAll().then((data) => {
        let repoList = data.items === null ? [] : data.items
        let isExit = false
        for (const repo of repoList) {
          if (repo.architecture === "x86_64") {
            isExit = true
            break
          }
        }
        if (isExit) {
          this.$router.push({ name: "ZoneCreate" })
        } else {
          this.$message({ type: "info", message: this.$t("cluster.creation.repo_err") })
        }
      })
    },
    openDetailPage (row) {
      this.openDetail = true
      this.item = row
    },
    onCancel () {
      this.openDetail = false
    },
    polling () {
      this.timer = setInterval(() => {
        let flag = false
        for (const item of this.data) {
          if (item.status === "INITIALIZING") {
            flag = true
            break
          }
        }
        if (flag) {
          const { currentPage, pageSize } = this.paginationConfig
          searchZone(currentPage, pageSize).then((data) => {
            this.data = data.items || []
            this.paginationConfig.total = data.total
          })
        }
      }, 10000)
    },
    uploadTemplate (name) {
      this.openErrorMsg = false
      uploadImage({ name: name }).then(() => {
      }).finally(() => {
        this.search()
      })
    },
    openErrMsgPage(row) {
      this.row = row
      this.openErrorMsg = true
    }
  },
  created () {
    this.search()
    this.polling()
  },
  beforeDestroy () {
    clearInterval(this.timer)
    this.timer = null
  },
}
</script>

<style scoped>
</style>
