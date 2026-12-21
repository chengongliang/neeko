<template>
  <div>
    <el-tabs v-model="activeName" tab-position="left" @tab-click="handleClick()" class="backup-tabs" v-loading="loading">
      <el-tab-pane label="ETCD" :name="$t('cluster.detail.backup.backup_recover')">
        <div class="backup-cards-grid">
          <el-card shadow="never" class="backup-card">
            <div slot="header">{{ $t("cluster.detail.backup.backup_strategy") }}</div>
            <el-form :model="strategyForm" ref="strategyForm" :rules="rules" label-width="136px" label-position="left">
              <el-form-item :label="$t('cluster.detail.backup.backup_interval')" prop="cron">
                <el-input-number style="width: 100%" :step="1" step-strictly :max="300" v-model.number="strategyForm.cron" clearable />
                <div class="input-help">1 - 300</div>
              </el-form-item>
              <el-form-item :label="$t('cluster.detail.backup.retained_number')" prop="saveNum">
                <el-input-number style="width: 100%" :step="1" step-strictly :max="300" v-model.number="strategyForm.saveNum" clearable />
                <div class="input-help">1 - 300 {{ $t("cluster.detail.backup.backup_help") }}</div>
              </el-form-item>
              <el-form-item :label="$t('cluster.detail.backup.backup_account')" prop="backupAccountName">
                <el-select style="width: 100%" size="small" allow-create filterable v-model="strategyForm.backupAccountName">
                  <el-option v-for="b in backupAccounts" :key="b.name" :label="`${b.name} (${b.bucket})`" :value="b.name">
                    {{ b.name }} ({{ b.bucket }})
                  </el-option>
                </el-select>
                <div class="input-help">{{ $t("cluster.detail.backup.backup_account_help") }}</div>
              </el-form-item>
              <el-form-item :label="$t('cluster.detail.backup.status')" prop="status">
                <el-select style="width: 100%" size="small" v-model="strategyForm.status">
                  <el-option :label="$t('commons.button.enable')" value="ENABLE">{{ $t("commons.button.enable") }}</el-option>
                  <el-option :label="$t('commons.button.disable')" value="DISABLE">{{ $t("commons.button.disable") }}</el-option>
                </el-select>
              </el-form-item>
              <div class="backup-card__actions">
                <el-button size="small" :disabled="strategyForm.id == '' || submitLoading" @click="backupNow('strategyForm')">
                  {{ $t("cluster.detail.backup.backup_now") }}
                </el-button>
                <el-button size="small" type="primary" :disabled="submitLoading" :loading="submitLoading" @click="onSubmit('strategyForm')" v-preventReClick>
                  {{ $t("commons.button.submit") }}
                </el-button>
              </div>
            </el-form>
          </el-card>

          <el-card shadow="never" class="backup-card">
            <div slot="header">{{ $t("cluster.detail.backup.local_recover") }}</div>
            <div class="local-recover-body">
              <el-upload :on-change="onUploadChange" action="" :auto-upload="false" class="backup-upload" drag>
                <i class="el-icon-upload"></i>
                <div class="el-upload__text">{{ $t("commons.form.file_upload_help") }}</div>
                <div class="el-upload__tip" slot="tip">{{ $t("cluster.detail.backup.local_recover_tips") }}</div>
              </el-upload>
              <div class="backup-card__actions">
                <el-button size="small" type="primary" :disabled="submitLoading" :loading="submitLoading" @click="onUploadFile()">
                  {{ $t("commons.button.submit") }}
                </el-button>
              </div>
            </div>
          </el-card>
        </div>

        <div class="backup-list-section">
          <div class="ko-section-heading">{{ $t('cluster.detail.backup.backup_list') }}</div>
          <complex-table :data="data" @search="search" :pagination-config="paginationConfig" :selects.sync="selects">
            <template #header>
              <div class="ko-toolbar-actions">
                <el-button size="small" type="primary" plain icon="el-icon-refresh-left" :disabled="selects.length !== 1" @click="restoreByFiles(selects[0])">
                  {{ $t("cluster.detail.backup.recover") }}
                </el-button>
                <el-button size="small" type="danger" plain icon="el-icon-delete" @click="deleteBackupFile()" :disabled="selects.length === 0">
                  {{ $t("commons.button.delete") }}
                </el-button>
              </div>
            </template>
            <el-table-column type="selection" width="44" fix></el-table-column>
            <el-table-column sortable :label="$t('commons.table.name')" min-width="180" show-overflow-tooltip prop="name" fix />
            <el-table-column :label="$t('cluster.detail.backup.backup_location')" min-width="160" show-overflow-tooltip prop="folder" fix>
              <template v-slot:default="{row}">
                <span class="ko-mono">{{ row.folder }}</span>
              </template>
            </el-table-column>
            <el-table-column sortable prop="createdAt" :label="$t('cluster.detail.log.time')" width="160">
              <template v-slot:default="{row}">
                <span class="ko-time-cell">{{ row.createdAt | datetimeFormat }}</span>
              </template>
            </el-table-column>
            <fu-table-operations fixed="right" :buttons="buttons" :label="$t('commons.table.action')" width="110" fix />
          </complex-table>
        </div>
      </el-tab-pane>

      <el-tab-pane label="Velero" :name="'Velero ' + $t('cluster.detail.backup.backup_log')">
        <el-card shadow="never" class="velero-config-card">
          <div slot="header">{{ $t("cluster.detail.backup.velero_config") }}</div>
          <velero-config></velero-config>
        </el-card>

        <div class="velero-backup-section">
          <velero-backup></velero-backup>
        </div>
      </el-tab-pane>
    </el-tabs>
  </div>
</template>

<script>
import ComplexTable from "@/components/complex-table"
import { openLoggerWithName, getBackupLogs } from "@/api/cluster/tasks"
import { listBackupByPage, startBackup, createStrategy, getStrategy, localRestore, listBackupAccounts, startRestore, deleteBackupFile } from "@/api/cluster/backup"
import Rule from "@/utils/rules"
import VeleroBackup from "@/business/clusters/detail/backup/velero_backup"
import VeleroConfig from "@/business/clusters/detail/backup/velero_config"

export default {
  name: "ClusterBackup",
  components: { VeleroConfig, VeleroBackup, ComplexTable },
  data() {
    return {
      loading: false,
      logLoading: false,
      submitLoading: false,
      clusterName: "",
      activeName: this.$t("cluster.detail.backup.backup_recover"),
      data: [],
      logs: [],
      strategyForm: {
        id: "",
        cron: 1,
        saveNum: 1,
        backupAccountName: "",
        status: "",
        clusterName: "",
      },
      rules: {
        cron: [Rule.NumberRule],
        saveNum: [Rule.NumberRule],
        backupAccountName: [Rule.RequiredRule],
        status: [Rule.RequiredRule],
      },
      file: {},
      paginationConfig: {
        currentPage: 1,
        pageSize: 10,
        total: 0,
      },
      backupAccounts: [],
      selects: [],
      timer: null,
      buttons: [
        {
          label: this.$t("cluster.detail.backup.recover"),
          icon: "el-icon-refresh-left",
          click: (row) => {
            this.restoreByFiles(row)
          },
        },
        {
          label: this.$t("commons.button.delete"),
          icon: "el-icon-delete",
          click: (row) => {
            this.deleteBackupFile(row.name)
          },
        },
      ],
    }
  },
  methods: {
    search() {
      if (this.activeName === this.$t("cluster.detail.backup.backup_recover")) {
        const { currentPage, pageSize } = this.paginationConfig
        listBackupByPage(this.clusterName, currentPage, pageSize).then((data) => {
          if (data) {
            this.data = data.items
            this.paginationConfig.total = data.total
          }
        })
      } else if (this.activeName === this.$t("cluster.detail.backup.backup_log")) {
        this.logLoading = true
        getBackupLogs(this.clusterName)
          .then((data) => {
            if (data) {
              this.logs = data
              this.logLoading = false
            }
          })
          .catch(() => {
            this.logLoading = false
          })
      }
    },
    openXterm(row) {
      openLoggerWithName(this.clusterName, row.id)
    },
    backupNow() {
      this.$refs["strategyForm"].validate((valid) => {
        if (valid) {
          this.submitLoading = true
          const backupFile = {
            name: "",
            clusterName: this.clusterName,
            clusterBackupStrategyID: this.strategyForm.id,
            folder: "",
          }
          startBackup(backupFile)
            .then(() => {
              this.submitLoading = false
              this.$message({ type: "success", message: this.$t("cluster.detail.backup.backup_start") })
            })
            .finally(() => {
              this.submitLoading = false
            })
        } else {
          return false
        }
      })
    },
    handleClick() {
      localStorage.setItem("backup_active_name", this.activeName)
      this.search()
    },
    onSubmit() {
      this.$refs["strategyForm"].validate((valid) => {
        if (valid) {
          this.submitLoading = true
          this.strategyForm.clusterName = this.clusterName
          createStrategy(this.strategyForm)
            .then(() => {
              this.$message({ type: "success", message: this.$t("commons.msg.op_success") })
              this.getBackupStrategy()
              this.submitLoading = false
            })
            .catch(() => {
              this.submitLoading = false
            })
        } else {
          return false
        }
      })
    },
    getBackupStrategy() {
      this.loading = true
      getStrategy(this.clusterName)
        .then((data) => {
          this.loading = false
          this.strategyForm = data
        })
        .catch(() => {
          this.loading = false
        })
    },
    onUploadChange(file) {
      this.file = file
    },
    onUploadFile() {
      this.submitLoading = true
      const formData = new FormData()
      formData.append("file", this.file.raw)
      formData.append("clusterName", this.clusterName)
      localRestore(formData)
        .then(() => {
          this.submitLoading = false
          this.$message({ type: "success", message: this.$t("cluster.detail.backup.recover_start") })
        })
        .catch(() => {
          this.submitLoading = false
        })
    },
    restoreByFiles(row) {
      this.$confirm(this.$t("cluster.detail.backup.restore_message"), this.$t("cluster.detail.backup.CLUSTER_RESTORE"), {
        confirmButtonText: this.$t("commons.button.confirm"),
        cancelButtonText: this.$t("commons.button.cancel"),
        type: "info",
      }).then(() => {
        startRestore({ name: row.name, clusterName: this.clusterName }).then(() => {
          this.$message({
            type: "success",
            message: this.$t("cluster.detail.backup.recover_success"),
          })
        })
      })
    },
    deleteBackupFile(name) {
      this.$confirm(this.$t("commons.confirm_message.delete"), this.$t("commons.message_box.prompt"), {
        confirmButtonText: this.$t("commons.button.confirm"),
        cancelButtonText: this.$t("commons.button.cancel"),
        type: "warning",
      }).then(() => {
        const ps = []
        if (name) {
          ps.push(deleteBackupFile(name))
        } else {
          for (const item of this.selects) {
            ps.push(deleteBackupFile(item.name))
          }
        }
        Promise.all(ps)
          .then(() => {
            this.search()
            this.$message({
              type: "success",
              message: this.$t("commons.msg.delete_success"),
            })
          })
          .catch(() => {
            this.search()
          })
      })
    },
    polling() {
      this.timer = setInterval(() => {
        let flag = false
        for (const item of this.logs) {
          if (item.status === "Running") {
            flag = true
            break
          }
        }
        if (flag) {
          this.search()
        }
      }, 10000)
    },
  },
  destroyed() {
    clearInterval(this.timer)
    this.timer = null
  },
  mounted() {
    this.clusterName = this.$route.params.name
    listBackupAccounts(this.clusterName).then((res) => {
      this.backupAccounts = res
    })
    if (localStorage.getItem("backup_active_name")) {
      this.activeName = localStorage.getItem("backup_active_name")
    }
    this.search()
    this.getBackupStrategy()
    this.polling()
  },
}
</script>

<style lang="scss" scoped>
.backup-tabs {
  margin-bottom: 20px;
}

.backup-cards-grid {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: 16px;
  align-items: stretch;

  @media (max-width: 1024px) {
    grid-template-columns: 1fr;
  }
}

.backup-card {
  display: flex;
  flex-direction: column;

  ::v-deep .el-card__body {
    flex: 1;
    display: flex;
    flex-direction: column;
  }
}

.local-recover-body {
  flex: 1;
  display: flex;
  flex-direction: column;
  justify-content: space-between;
  align-items: center;
  gap: 16px;
}

.backup-upload {
  width: 100%;
  text-align: center;

  ::v-deep .el-upload {
    width: 100%;
  }

  ::v-deep .el-upload-dragger {
    width: 100%;
    height: auto;
    padding: 28px 16px;
  }
}

.backup-card__actions {
  width: 100%;
  display: flex;
  align-items: center;
  justify-content: flex-end;
  gap: 8px;
  padding-top: 12px;
  border-top: 1px solid var(--ko-border);
}

.backup-list-section {
  margin-top: 20px;
}

.velero-config-card {
  max-width: 680px;
}

.velero-backup-section {
  margin-top: 20px;
}
</style>
