<template>
  <layout-content :header="$t('backup_account.name')">
    <complex-table
      :data="data"
      v-loading="loading"
      :search-config="searchConfig"
      :selects.sync="selects"
      :pagination-config="paginationConfig"
      @search="search"
    >
      <template #header>
        <div class="ko-toolbar-actions">
          <el-button size="small" type="primary" icon="el-icon-plus" @click="create()" v-permission="['ADMIN']">
            {{ $t("commons.button.create") }}
          </el-button>
          <el-button size="small" icon="el-icon-key" @click="onGrant()">
            {{ $t("commons.button.authorize") }}
          </el-button>
          <el-button size="small" type="danger" plain icon="el-icon-delete" @click="del()" v-permission="['ADMIN']" :disabled="selects.length === 0">
            {{ $t("commons.button.delete") }}
          </el-button>
        </div>
      </template>
      <el-table-column type="selection" width="44" fix></el-table-column>
      <el-table-column sortable :label="$t('commons.table.name')" min-width="130" show-overflow-tooltip fix prop="name" />
      <el-table-column sortable :label="$t('project.project')" min-width="120" show-overflow-tooltip v-if="isAdmin" prop="projects" />
      <el-table-column sortable :label="$t('cluster.cluster')" min-width="120" show-overflow-tooltip v-if="isAdmin" prop="clusters" />
      <el-table-column sortable :label="$t('backup_account.table.bucket')" min-width="130" show-overflow-tooltip prop="bucket">
        <template v-slot:default="{row}">
          <span class="ko-mono">{{ row.bucket }}</span>
        </template>
      </el-table-column>
      <el-table-column sortable :label="$t('commons.table.type')" width="110" prop="credentialVars.type">
        <template v-slot:default="{row}">
          <span class="ko-type-badge">
            <svg v-if="row.type === 'OSS'" class="icon" aria-hidden="true"><use xlink:href="#iconoss"></use></svg>
            <svg v-if="row.type === 'AZURE'" class="icon" aria-hidden="true"><use xlink:href="#iconAzure"></use></svg>
            <svg v-if="row.type === 'SFTP'" class="icon" aria-hidden="true"><use xlink:href="#iconSFTP"></use></svg>
            <svg v-if="row.type === 'S3'" class="icon" aria-hidden="true"><use xlink:href="#icons3"></use></svg>
            <svg v-if="row.type === 'MINIO'" class="icon" aria-hidden="true"><use xlink:href="#iconminio"></use></svg>
            <span>{{ row.type }}</span>
          </span>
        </template>
      </el-table-column>
      <el-table-column sortable :label="$t('commons.table.status')" width="112" prop="status">
        <template v-slot:default="{row}">
          <span v-if="row.status === 'VALID'" class="ko-status-pill is-success">
            <span class="ko-status-dot" aria-hidden="true"></span>
            <span>{{ $t("commons.status.normal") }}</span>
          </span>
          <span v-else class="ko-status-pill is-danger">
            <span class="ko-status-dot" aria-hidden="true"></span>
            <span>{{ $t("commons.status.failure") }}</span>
          </span>
        </template>
      </el-table-column>
      <el-table-column sortable prop="createdAt" :label="$t('commons.table.create_time')" width="154">
        <template v-slot:default="{row}">
          <span class="ko-time-cell">{{ row.createdAt | datetimeFormat }}</span>
        </template>
      </el-table-column>
      <fu-table-operations v-if="isAdmin" :buttons="buttons" :label="$t('commons.table.action')" width="110" fix />
    </complex-table>
  </layout-content>
</template>

<script>
import ComplexTable from "@/components/complex-table"
import LayoutContent from "@/components/layout/LayoutContent"
import {deleteBackupAccounts, searchBackupAccounts} from "@/api/backup-account"
import {checkPermission} from "@/utils/permisstion"

export default {
  name: "BackupAccountList",
  components: {
    LayoutContent,
    ComplexTable
  },
  data () {
    return {
      selects: [],
      loading: false,
      formLabelWidth: "120px",
      buttons: [
        {
          label: this.$t("commons.button.edit"),
          icon: "el-icon-edit",
          disabled: !checkPermission("ADMIN"),
          click: (row) => {
            this.$router.push({ name: "BackupAccountEdit", params: { name: row.name } })
          }
        }, {
          label: this.$t("commons.button.delete"),
          icon: "el-icon-delete",
          disabled: !checkPermission("ADMIN"),
          click: (row) => {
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
            field: "bucket",
            label: this.$t("backup_account.table.bucket"),
            component: "FuComplexInput",
            defaultOperator: "eq",
          },
          {
            field: "type",
            label: this.$t("commons.table.type"),
            component: "FuComplexSelect",
            options: [
              { label: "OSS", value: "OSS" },
              { label: "S3", value: "S3" },
              { label: "SFTP", value: "SFTP" },
              { label: "AZURE", value: "AZURE" },
            ],
            multiple: true
          },
          { field: "created_at", label: this.$t("commons.table.create_time"), component: "FuComplexDate", valueFormat: "yyyy-MM-dd" },
        ]
      },
      paginationConfig: {
        currentPage: 1,
        pageSize: 10,
        total: 0,
      },
      data: [],
      isAdmin: checkPermission('ADMIN')
    }
  },
  methods: {
    search (conditions) {
      this.loading = true
      const { currentPage, pageSize } = this.paginationConfig
      searchBackupAccounts(currentPage, pageSize, conditions).then(data => {
        this.data = data.items
        this.paginationConfig.total = data.total
      }).finally(() => {
        this.loading = false
      })
    },
    create () {
      this.$router.push({ name: "BackupAccountCreate" })
    },
    onGrant() {
      this.$router.push({ name: "ProjectAuthorizationList" })
    },
    del (name) {
      this.$confirm(this.$t("commons.confirm_message.delete"), this.$t("commons.message_box.prompt"), {
        confirmButtonText: this.$t("commons.button.confirm"),
        cancelButtonText: this.$t("commons.button.cancel"),
        type: "warning"
      }).then(() => {
        if (name) {
          deleteBackupAccounts(name).then(() => {
            this.search()
            this.$message({
              type: "success",
              message: `${name}${this.$t("commons.msg.delete_success")}!`
            })
          })
        } else {
          const ps = []
          for (const item of this.selects) {
            ps.push(deleteBackupAccounts(item.name))
          }
          Promise.all(ps).then(() => {
            this.search()
            this.$message({
              type: "success",
              message: this.$t("commons.msg.delete_success"),
            })
          })
        }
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
