<template>
  <layout-content :header="$t('cluster.cluster')">
    <complex-table
      ref="clusterData"
      :row-key="getRowKeys"
      :selects.sync="clusterSelection"
      @selection-change="selectChange"
      :search-config="searchConfig"
      :data="data"
      :pagination-config="paginationConfig"
      @search="search"
      v-loading="loading"
    >
      <template #header>
        <div class="cluster-toolbar">
          <el-button
            type="primary"
            size="small"
            icon="el-icon-plus"
            @click="onCreate()"
            v-permission="['ADMIN','PROJECT_MANAGER']"
          >
            {{ $t("commons.button.create") }}
          </el-button>
          <el-button
            size="small"
            icon="el-icon-download"
            @click="onImport()"
            v-permission="['ADMIN','PROJECT_MANAGER']"
          >
            {{ $t("commons.button.import") }}
          </el-button>
          <el-button-group class="cluster-toolbar__context">
            <el-button
              size="small"
              icon="el-icon-upload2"
              :disabled="clusterSelection.length !== 1 || isDeleteButtonDisable"
              @click="onUpgrade()"
            >
              {{ $t("commons.button.upgrade") }}
            </el-button>
            <el-button
              size="small"
              icon="el-icon-data-line"
              :disabled="clusterSelection.length !== 1 || isDeleteButtonDisable"
              @click="onHealthCheck()"
            >
              {{ $t("commons.button.check") }}
            </el-button>
          </el-button-group>
        </div>
      </template>

      <el-table-column type="selection" :reserve-selection="true" width="44" fix></el-table-column>
      <el-table-column sortable :label="$t('commons.table.name')" min-width="104" prop="name" show-overflow-tooltip fix>
        <template v-slot:default="{row}">
          <el-link v-if="row.status === 'Running'" type="info" class="cluster-name-link" @click="goForDetail(row)">
            {{ row.name }}
          </el-link>
          <span v-else class="cluster-name-text">{{ row.name }}</span>
        </template>
      </el-table-column>
      <el-table-column sortable :label="$t('cluster.project')" v-if="isAdmin" min-width="78" prop="projectName" show-overflow-tooltip fix />
      <el-table-column sortable :label="$t('cluster.version')" width="120" prop="version" fix>
        <template v-slot:default="{row}">
          <span class="ko-mono version-badge">{{ row.version }}</span>
        </template>
      </el-table-column>
      <el-table-column sortable :label="$t('cluster.node_size')" width="102" prop="nodeSize">
        <template v-slot:default="{row}">
          <span class="ko-mono">{{ row.nodeSize }}</span>
        </template>
      </el-table-column>
      <el-table-column sortable :label="$t('commons.table.status')" width="114" prop="status">
        <template v-slot:default="{row}">
          <ko-status :status="row.status" :other="row.provider" @detail="getStatus(row)" />
        </template>
      </el-table-column>
      <el-table-column width="148" sortable :label="$t('commons.table.create_time')" prop="createdAt">
        <template v-slot:default="{row}">
          <span class="ko-mono time-cell">{{ row.createdAt | datetimeFormat }}</span>
        </template>
      </el-table-column>
      <el-table-column width="120" fix>
        <template v-slot:default="{row}">
          <el-button
            class="dashboard-btn"
            :disabled="row.status !== 'Running'"
            type="primary"
            plain
            size="mini"
            icon="el-icon-monitor"
            @click="getDashboardUrl(row)"
          >
            Dashboard
          </el-button>
        </template>
      </el-table-column>
      <fu-table-operations width="116" :buttons="buttons" :label="$t('commons.table.action')" fix />
    </complex-table>

    <el-dialog
      @close="searchForPolling()"
      :title="$t('task.condition_detail')"
      destroy-on-close
      width="720px"
      :visible.sync="dialogLogVisible"
    >
      <ko-logs
        :key="isRefresh"
        :operation="operationType"
        :clusterName="clusterName"
        :errMsg="errMsg"
        @retry="onRetry"
        @cancle="dialogLogVisible = false"
      />
    </el-dialog>

    <el-dialog :title="$t('cluster.delete.delete_cluster')" width="480px" :visible.sync="dialogDeleteVisible">
      <el-alert
        type="error"
        :closable="false"
        show-icon
        :title="$t('cluster.delete.delete_cluster_help', [deleteName])"
        class="delete-alert"
      />
      <el-form ref="delForm" :model="delForm" :rules="rules" label-position="top">
        <div v-if="isUninstallShow" class="delete-option">
          <el-checkbox @change="isForce = false" v-model="isUninstall">{{ $t('cluster.delete.is_uninstall') }}</el-checkbox>
          <div class="input-help">{{ $t('cluster.delete.sure_uninstall') }}</div>
        </div>

        <div v-if="isForceShow" class="delete-option">
          <el-checkbox :disabled="isUninstallShow && !isUninstall" v-model="isForce">{{ $t('cluster.delete.is_force') }}</el-checkbox>
          <div class="input-help">{{ $t('cluster.delete.force_delete') }}</div>
        </div>

        <el-form-item class="delete-confirm-item" :label="$t('cluster.delete.submit_delete_input', [deleteName])" prop="inputName">
          <el-input v-model="delForm.inputName" :placeholder="deleteName" clearable></el-input>
        </el-form-item>
      </el-form>
      <div slot="footer" class="dialog-footer">
        <el-button size="small" @click="dialogDeleteVisible = false">{{ $t("commons.button.cancel") }}</el-button>
        <el-button size="small" type="danger" :disabled="delForm.inputName !== deleteName" @click="submitDelete()" v-preventReClick>
          {{ $t("commons.button.delete") }}
        </el-button>
      </div>
    </el-dialog>

    <el-dialog :title="$t('cluster.health_check.health_check')" width="680px" :visible.sync="dialogCheckVisible" :close-on-click-modal="false">
      <div v-loading="checkLoading">
        <el-table :data="checkData.hooks" v-if="!isRecover" border size="small" style="width: 100%">
          <el-table-column prop="name" :label="$t('commons.table.name')" width="180">
            <template v-slot:default="{row}">
              {{ $tk('cluster.health_check.' + row.name) }}
            </template>
          </el-table-column>
          <el-table-column prop="level" :label="$t('commons.table.status')" width="120">
            <template v-slot:default="{row}">
              <span :class="['ko-status-pill', healthLevelTone(row.level)]">
                <span class="ko-status-dot" aria-hidden="true"></span>
                <span>{{ $tk('cluster.health_check.' + row.level) }}</span>
              </span>
            </template>
          </el-table-column>
          <el-table-column prop="msg" :label="$t('cluster.health_check.message')" />
        </el-table>

        <el-table :data="recoverItems" v-if="isRecover" border size="small" style="width: 100%">
          <el-table-column prop="name" :label="$t('commons.table.name')">
            <template v-slot:default="{row}">
              {{ $tk('cluster.health_check.' + row.name) }}
            </template>
          </el-table-column>
          <el-table-column prop="method" :label="$t('cluster.health_check.method')">
            <template v-slot:default="{row}">
              {{ $tk('cluster.health_check.' + row.method) }}
            </template>
          </el-table-column>
          <el-table-column prop="result" :label="$t('cluster.health_check.result')">
            <template v-slot:default="{row}">
              {{ $tk('cluster.health_check.' + row.result) }}
            </template>
          </el-table-column>
          <el-table-column prop="msg" :label="$t('cluster.health_check.message')" />
        </el-table>
      </div>
      <div slot="footer" class="dialog-footer">
        <el-button size="small" @click="dialogCheckVisible = false">{{ $t("commons.button.close") }}</el-button>
        <el-button size="small" type="primary" v-if="checkData.level === 'STATUS_ERROR'" @click="onRecover()" v-preventReClick>
          {{ $t("cluster.health_check.recover") }}
        </el-button>
      </div>
    </el-dialog>
  </layout-content>
</template>

<script>
import LayoutContent from "@/components/layout/LayoutContent"
import ComplexTable from "@/components/complex-table"
import KoStatus from "@/components/ko-status"
import { initCluster, upgradeCluster, migrateClusterRuntime, deleteCluster, healthCheck, clusterRecover, searchClusters } from "@/api/cluster"
import KoLogs from "@/components/ko-logs/index.vue"
import { listRegistryAll } from "@/api/system-setting"
import { checkPermission } from "@/utils/permisstion"
import { jumpTo } from "../../api/system-setting"
import Rule from "@/utils/rules"
import { openLoggerWithName } from "@/api/cluster/tasks"

export default {
  name: "ClusterList",
  components: { ComplexTable, LayoutContent, KoLogs, KoStatus },
  data() {
    return {
      buttons: [
        {
          label: this.$t("commons.button.upgrade"),
          icon: "el-icon-upload2",
          click: (row) => {
            this.onUpgrade(row)
          },
          disabled: (row) => {
            return row.status !== "Running"
          },
        },
        {
          label: this.$t("commons.button.check"),
          icon: "el-icon-data-line",
          click: (row) => {
            this.onHealthCheck(row)
          },
          disabled: (row) => {
            return row.status !== "Running" && row.status !== "Failed" && row.status !== "NotReady"
          },
        },
        {
          label: this.$t("commons.button.delete"),
          icon: "el-icon-delete",
          click: (row) => {
            this.onDelete(row)
          },
          disabled: (row) => {
            return row.status !== "Running" && row.status !== "Failed" && row.status !== "NotReady"
          },
        },
      ],
      isAdmin: checkPermission("ADMIN"),
      paginationConfig: {
        currentPage: 1,
        pageSize: 10,
        total: 0,
      },
      clusterName: "",
      errMsg: "",
      currentCluster: {
        spec: {},
      },
      clusterSelection: [],
      data: [],

      dialogCheckVisible: false,
      checkLoading: true,
      isRecover: false,
      recoverItems: [],
      checkData: {},

      dialogLogVisible: false,
      operationType: "",
      isRefresh: false,

      isForce: false,
      isUninstall: false,
      isForceShow: false,
      isUninstallShow: false,
      dialogDeleteVisible: false,
      isDeleteButtonDisable: false,
      deleteName: "",
      delForm: {
        inputName: "",
      },
      rules: {
        inputName: [Rule.RequiredRule],
      },

      searchConfig: {
        quickPlaceholder: this.$t("commons.search.quickSearch"),
        components: [
          { field: "name", label: this.$t("commons.table.name"), component: "FuComplexInput", defaultOperator: "eq" },
          {
            field: "created_at",
            label: this.$t("commons.table.create_time"),
            component: "FuComplexDate",
            valueFormat: "yyyy-MM-dd",
          },
        ],
      },
      loading: false,
      timer: null,
    }
  },
  methods: {
    healthLevelTone(level) {
      if (level === "STATUS_OK") return "is-success"
      if (level === "STATUS_ERROR") return "is-danger"
      if (level === "STATUS_WARN") return "is-warning"
      return "is-neutral"
    },
    getDashboardUrl(row) {
      jumpTo(row.projectName, row.name).then((data) => {
        window.open(data.url, "_blank")
      })
    },
    getRowKeys(row) {
      return row.name
    },
    search(condition) {
      this.loading = true
      this.$refs.clusterData?.clearSelection()
      const { currentPage, pageSize } = this.paginationConfig
      searchClusters(currentPage, pageSize, condition, false).then((data) => {
        this.loading = false
        this.data = data.items || []
        this.paginationConfig.total = data.total
      })
    },
    searchForPolling(condition) {
      const { currentPage, pageSize } = this.paginationConfig
      searchClusters(currentPage, pageSize, condition, true).then((data) => {
        this.data = data.items || []
        this.paginationConfig.total = data.total
      })
    },
    onCreate() {
      this.$router.push({ name: "ClusterCreate" })
    },
    onImport() {
      this.$router.push({ name: "ClusterImport" })
    },
    onUpgrade(row) {
      if (!row) {
        row = this.clusterSelection[0]
      }
      this.$router.push({ name: "ClusterUpgrade", params: { name: row.name } })
    },
    goForDetail(row) {
      listRegistryAll().then((data) => {
        let repoList = data.items === null ? [] : data.items
        let isExit = false
        let isAmdExit = false
        let isArmExit = false
        switch (row.architectures) {
          case "amd64":
            for (const repo of repoList) {
              if (repo.architecture === "x86_64") {
                isExit = true
                break
              }
            }
            break
          case "arm64":
            for (const repo of repoList) {
              if (repo.architecture === "aarch64") {
                isExit = true
                break
              }
            }
            break
          case "all":
            for (const repo of repoList) {
              if (repo.architecture === "x86_64") {
                isAmdExit = true
                continue
              }
              if (repo.architecture === "aarch64") {
                isArmExit = true
                continue
              }
            }
            isExit = isAmdExit && isArmExit
            break
        }
        if (isExit) {
          this.$router.push({ name: "ClusterOverview", params: { project: row.projectName, name: row.name } })
        } else {
          this.$message({ type: "info", message: this.$t("cluster.creation.repo_err") })
        }
      })
    },
    selectChange() {
      let isOk = true
      if (this.clusterSelection.length === 0) {
        this.isDeleteButtonDisable = true
        return
      }
      for (const item of this.clusterSelection) {
        if (item.status !== "Running" && item.status !== "Failed" && item.status !== "NotReady") {
          isOk = false
          break
        }
      }
      this.isDeleteButtonDisable = !isOk
    },
    onDelete(row) {
      this.isForce = false
      this.isUninstall = false
      this.dialogDeleteVisible = true
      this.deleteName = row.name
      this.delForm.inputName = ""
      switch (row.source) {
        case "local":
          this.isForceShow = true
          this.isUninstallShow = false
          break
        case "ko-external":
          this.isForceShow = true
          this.isUninstallShow = true
          break
        case "external":
          this.isForceShow = false
          this.isUninstallShow = false
          break
      }
    },
    submitDelete() {
      this.$refs["delForm"].validate((valid) => {
        if (valid) {
          deleteCluster(this.deleteName, this.isForce, this.isUninstall)
            .then(() => {
              this.search()
              if (this.isUninstall) {
                this.$message({
                  type: "success",
                  message: this.$t("commons.msg.restart_after_delete"),
                })
              }
              this.dialogDeleteVisible = false
            })
            .catch(() => {
              this.search()
              this.dialogDeleteVisible = false
            })
        }
      })
    },

    onHealthCheck(row) {
      this.checkData = {}
      if (!row) {
        row = this.clusterSelection[0]
      }
      this.currentCluster = row
      this.dialogCheckVisible = true
      this.checkLoading = true
      this.isRecover = false
      healthCheck(this.currentCluster.name).then((data) => {
        this.checkData = data
        this.checkLoading = false
      })
    },
    onRecover() {
      this.recoverItems = []
      this.checkLoading = true
      this.isRecover = true
      clusterRecover(this.currentCluster.name, this.checkData).then((data) => {
        this.checkData = { hooks: [], level: "" }
        this.recoverItems = data
        this.checkLoading = false
      })
    },

    getStatus(row) {
      if (row.status === "Terminating") {
        openLoggerWithName(row.name, row.currentTaskID)
        return
      }
      this.isRefresh = !this.isRefresh
      this.operationType = row.status.indexOf("NotReady") !== -1 ? "not-ready" : "waiting-poll"
      this.dialogLogVisible = true
      this.currentCluster = row
      this.clusterName = row.name
      this.errMsg = row.message
    },
    onRetry(operation) {
      switch (operation) {
        case "CLUSTER_UPGRADE":
          upgradeCluster(this.clusterName, this.currentCluster.upgradeVersion)
          break
        case "CLUSTER_RUNTIME_MIGRATE":
          migrateClusterRuntime({ clusterName: this.clusterName, targetRuntime: "containerd" })
          break
        case "CLUSTER_CREATE":
          initCluster(this.clusterName)
          break
        case "CLUSTER_DELEDE":
          deleteCluster(this.clusterName, true, this.isUninstall)
          break
      }
    },

    polling() {
      this.timer = setInterval(() => {
        let flag = false
        const needPolling = ["Initializing", "Terminating", "Creating", "Waiting", "Upgrading"]
        for (const item of this.data) {
          if (needPolling.indexOf(item.status) !== -1) {
            flag = true
            break
          }
        }
        if (flag) {
          this.searchForPolling()
        }
      }, 10000)
    },
  },
  mounted() {
    this.search()
    this.polling()
  },
  destroyed() {
    clearInterval(this.timer)
    this.timer = null
  },
}
</script>

<style lang="scss" scoped>
.cluster-toolbar {
  display: flex;
  align-items: center;
  flex-wrap: wrap;
  gap: 8px;

  &__context {
    margin-left: 4px;
  }
}

.cluster-name-link {
  font-weight: 600;
}

.cluster-name-text {
  font-weight: 500;
  color: var(--ko-ink-2);
}

.version-badge {
  display: inline-block;
  padding: 2px 8px;
  border-radius: var(--ko-radius-sm);
  background-color: var(--ko-surface-subtle);
  border: 1px solid var(--ko-border);
  font-size: 12px;
  color: var(--ko-ink-1);
  white-space: nowrap;
}

.time-cell {
  font-size: 11.5px;
  color: var(--ko-ink-3);
  white-space: nowrap;
}

.dashboard-btn {
  padding: 5px 10px;
  white-space: nowrap;
}

.delete-alert {
  margin-bottom: 16px;
}

.delete-option {
  margin-bottom: 14px;
}

.delete-confirm-item {
  margin-top: 16px;
  margin-bottom: 0;
}
</style>
