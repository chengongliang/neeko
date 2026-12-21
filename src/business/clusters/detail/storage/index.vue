<template>
  <div v-loading="loading">
    <el-alert v-if="source === 'external'" :title="$t('cluster.detail.storage.operator_help')" type="info" show-icon :closable="false" class="storage-alert" />
    <el-tabs v-model="activeName" tab-position="left" @tab-click="handleClick()" class="storage-tabs">
      <el-tab-pane :label="$t('cluster.detail.storage.storage_class')" name="storage_class">
        <complex-table v-if="!classOnCreate" :selects.sync="classSelection" :data="storageClassDatas">
          <template #header>
            <div class="ko-toolbar-actions">
              <el-button size="small" type="primary" icon="el-icon-plus" @click="classOnCreate = true">{{$t('commons.button.create')}}</el-button>
              <el-button size="small" type="danger" plain icon="el-icon-delete" :disabled="classSelection.length < 1" @click="onBatchDelete('class')">{{$t('commons.button.delete')}}</el-button>
            </div>
          </template>
          <el-table-column type="selection" width="44" fix></el-table-column>
          <el-table-column sortable :label="$t('commons.table.name')" min-width="130" show-overflow-tooltip prop="metadata.name" fix />
          <el-table-column sortable :label="$t('cluster.detail.storage.provisioner_short')" min-width="150" show-overflow-tooltip prop="provisioner" fix>
            <template v-slot:default="{row}">
              <span class="ko-mono">{{ row.provisioner }}</span>
            </template>
          </el-table-column>
          <el-table-column sortable :label="$t('cluster.detail.storage.reclaim_policy')" width="120" prop="reclaimPolicy" fix>
            <template v-slot:default="{row}">
              <el-tag size="mini" type="info">{{ row.reclaimPolicy }}</el-tag>
            </template>
          </el-table-column>
          <el-table-column sortable :label="$t('cluster.detail.storage.volume_binding_mode')" min-width="150" prop="volumeBindingMode" fix />
          <el-table-column sortable :label="$t('commons.table.create_time')" width="154">
            <template v-slot:default="{row}">
              <span class="ko-time-cell">{{ row.metadata.creationTimestamp | datetimeFormat }}</span>
            </template>
          </el-table-column>
          <fu-table-operations :buttons="buttons_class" :label="$t('commons.table.action')" width="84" fix />
        </complex-table>
        <class-create v-if="classOnCreate" @backTo="backTo" />
      </el-tab-pane>
      <el-tab-pane v-if="source !== 'external'" :label="$t('cluster.detail.storage.provisioner')" name="provisioner">
        <complex-table v-if="!provisionerOnCreate" ref="provisionerData" :row-key="getRowKeys" :selects.sync="provisionerSelection" @selection-change="selectChange()" :data="provisionerDatas">
          <template #header>
            <div class="ko-toolbar-actions">
              <el-button size="small" type="primary" icon="el-icon-plus" @click="provisionerCreate('create')">{{$t('commons.button.create')}}</el-button>
              <el-tooltip :content="$t('cluster.detail.storage.provisioner_exist_help')" placement="top-start">
                <el-button size="small" icon="el-icon-download" @click="provisionerCreate('import')">{{$t('commons.button.import')}}</el-button>
              </el-tooltip>
              <el-button size="small" icon="el-icon-refresh" :disabled="isDeleteButtonDisable" @click="onSync()">{{$t('commons.button.sync')}}</el-button>
              <el-button size="small" type="danger" plain icon="el-icon-delete" :disabled="isDeleteButtonDisable" @click="onBatchDelete('provisioner')">{{$t('commons.button.delete')}}</el-button>
            </div>
          </template>
          <el-table-column type="selection" :reserve-selection="true" width="44" fix></el-table-column>
          <el-table-column sortable :label="$t('commons.table.name')" min-width="140" show-overflow-tooltip prop="name">
            <template v-slot:default="{row}">
              <el-link v-if="detailShow(row)" type="info" @click="getDetailInfo(row)">{{ row.name }}</el-link>
              <span v-else>{{ row.name }}</span>
            </template>
          </el-table-column>
          <el-table-column sortable :label="$t('commons.table.type')" width="130" prop="type" fix>
            <template v-slot:default="{row}">
              <el-tag size="mini" type="info">{{ row.type }}</el-tag>
            </template>
          </el-table-column>
          <el-table-column sortable :label="$t('commons.table.status')" min-width="130" prop="status" fix>
            <template v-slot:default="{row}">
              <button v-if="row.status === 'Initializing'" type="button" class="ko-status-pill is-running is-clickable" @click="openXterm(row)">
                <i class="el-icon-loading" aria-hidden="true"></i>
                <span>{{ $t("commons.status.initializing") }}</span>
                <i class="el-icon-arrow-right ko-status-action-icon" aria-hidden="true"></i>
              </button>
              <button v-else-if="row.status === 'Terminating'" type="button" class="ko-status-pill is-running is-clickable" @click="openXterm(row)">
                <i class="el-icon-loading" aria-hidden="true"></i>
                <span>{{ $t("commons.status.terminating") }}</span>
                <i class="el-icon-arrow-right ko-status-action-icon" aria-hidden="true"></i>
              </button>
              <button v-else-if="row.status === 'Failed'" type="button" class="ko-status-pill is-danger is-clickable" @click="getErrorInfo(row)">
                <span class="ko-status-dot" aria-hidden="true"></span>
                <span>{{ $t("commons.status.failed") }}</span>
                <i class="el-icon-arrow-right ko-status-action-icon" aria-hidden="true"></i>
              </button>
              <span v-else-if="row.status == 'Running'" class="ko-status-pill is-success">
                <span class="ko-status-dot" aria-hidden="true"></span>
                <span>{{ $t("commons.status.running") }}</span>
              </span>
              <button v-else-if="row.status == 'NotReady'" type="button" class="ko-status-pill is-danger is-clickable" @click="openXterm(row)">
                <span class="ko-status-dot" aria-hidden="true"></span>
                <span>{{ $t("commons.status.not_ready") }}</span>
                <i class="el-icon-arrow-right ko-status-action-icon" aria-hidden="true"></i>
              </button>
              <span v-else-if="row.status === 'Synchronizing'" class="ko-status-pill is-running">
                <i class="el-icon-loading" aria-hidden="true"></i>
                <span>{{ $t("commons.status.synchronizing") }}</span>
              </span>
              <span v-else-if="row.status === 'Creating'" class="ko-status-pill is-running">
                <i class="el-icon-loading" aria-hidden="true"></i>
                <span>{{ $t("commons.status.creating") }}</span>
              </span>
              <span v-else-if="row.status === 'Waiting'" class="ko-status-pill is-neutral">
                <i class="el-icon-loading" aria-hidden="true"></i>
                <span>{{ $t("commons.status.waiting") }}</span>
              </span>
              <span v-else class="ko-status-pill is-neutral">{{ row.status }}</span>
            </template>
          </el-table-column>
          <el-table-column sortable prop="createAt" :label="$t('commons.table.create_time')" width="154">
            <template v-slot:default="{row}">
              <span class="ko-time-cell">{{ row.createdAt | datetimeFormat }}</span>
            </template>
          </el-table-column>
          <fu-table-operations :buttons="buttons_provisioner" :label="$t('commons.table.action')" width="84" fix />
        </complex-table>
        <provisioner-create @backTo="backTo" :operation="operation" v-if="provisionerOnCreate" />
      </el-tab-pane>
    </el-tabs>

    <div v-if="dialogDetailVisible">
      <provisioner-detail :provioner="currentProvisioner" @changeVisble="changeVisble" :visible="dialogDetailVisible" />
    </div>

    <el-dialog :title="$t('commons.button.sync')" width="460px" :visible.sync="dialogSyncVisible" append-to-body>
      <p class="sync-desc">{{$t('cluster.detail.storage.ensure_provisioner_sync')}}</p>
      <ul class="sync-list">
        <li :key="pro.name" v-for="pro of provisionerSelection">
          <span class="ko-mono">{{pro.name}}</span>
          <el-tag size="mini" type="info">{{pro.type}}</el-tag>
        </li>
      </ul>
      <div slot="footer" class="dialog-footer">
        <el-button @click="dialogSyncVisible = false">{{$t('commons.button.cancel')}}</el-button>
        <el-button type="primary" @click="submitSync()">{{$t('commons.button.ok')}}</el-button>
      </div>
    </el-dialog>

    <el-dialog :title="$t('cluster.detail.tool.err_title')" width="620px" :visible.sync="dialogErrorVisible" append-to-body>
      <pre class="ko-log-block">{{ errMsg | errorFormat }}</pre>
      <div slot="footer" class="dialog-footer">
        <el-button @click="dialogErrorVisible = false">{{$t('commons.button.close')}}</el-button>
      </div>
    </el-dialog>
  </div>
</template>

<script>
import ComplexTable from "@/components/complex-table"
import { getClusterByName } from "@/api/cluster"
import { openLoggerWithName } from "@/api/cluster/tasks"
import ProvisionerDetail from "./provisioner-detail"
import ProvisionerCreate from "./provisioner-create"
import ClassCreate from "./class-create"
import { deleteResoure, listStorageClass } from "@/api/cluster/cluster"
import { listProvisioner, syncProvisioner, deleteProvisioner } from "@/api/cluster/storage"

export default {
  name: "ClusterStorage",
  components: { ComplexTable, ProvisionerDetail, ProvisionerCreate, ClassCreate },
  data() {
    return {
      buttons_class: [
        {
          label: this.$t("commons.button.delete"),
          icon: "el-icon-delete",
          click: (row) => {
            this.onDelete(row, "class", false)
          },
        },
      ],
      buttons_provisioner: [
        {
          label: this.$t("commons.button.delete"),
          icon: "el-icon-delete",
          click: (row) => {
            this.onDelete(row, "provisioner", false)
          },
          disabled: (row) => {
            return row.status !== "Running" && row.status !== "Failed" && row.status !== "NotReady"
          },
        },
      ],
      source: null,
      loading: false,
      isDeleteButtonDisable: true,
      provisionerOnCreate: false,
      operation: "",
      classOnCreate: false,
      provisionerDatas: [],
      storageClassDatas: [],
      clusterName: "",
      classSelection: [],
      provisionerSelection: [],
      dialogDeleteVisible: false,
      dialogSyncVisible: false,
      dialogErrorVisible: false,
      errMsg: "",
      activeName: "storage_class",
      timer: null,

      dialogDetailVisible: false,
      currentProvisioner: {},
    }
  },
  methods: {
    getRowKeys(row) {
      return row.name
    },
    search() {
      this.loading = true
      if (this.activeName === "storage_class") {
        listStorageClass(this.clusterName)
          .then((data) => {
            this.loading = false
            this.storageClassDatas = data.items
          })
          .catch(() => {
            this.loading = false
          })
      } else {
        this.$refs.provisionerData?.clearSelection()
        listProvisioner(this.clusterName)
          .then((data) => {
            this.loading = false
            this.provisionerDatas = data || []
          })
          .catch(() => {
            this.loading = false
          })
      }
    },
    backTo(act) {
      this.activeName = act
      this.classOnCreate = false
      this.provisionerOnCreate = false
      this.search()
    },
    changeVisble(val) {
      this.dialogDetailVisible = val
    },
    detailShow(row) {
      return row.type !== "glusterfs" && row.type !== "external-cephfs" && row.type !== "external-ceph-block"
    },
    getDetailInfo(val) {
      this.dialogDetailVisible = true
      this.currentProvisioner = val
    },
    getCluster() {
      getClusterByName(this.clusterName).then((data) => {
        this.source = data.source
      })
    },
    getErrorInfo(row) {
      this.dialogErrorVisible = true
      this.errMsg = row.message
    },
    handleClick() {
      localStorage.setItem("storage_active_name", this.activeName)
      this.provisionerOnCreate = false
      this.classOnCreate = false
      this.search()
    },
    provisionerCreate(operation) {
      this.operation = operation
      this.provisionerOnCreate = true
    },
    selectChange() {
      let isOk = true
      if (this.provisionerSelection.length === 0) {
        this.isDeleteButtonDisable = true
        return
      }
      for (const item of this.provisionerSelection) {
        if (item.status !== "Running" && item.status !== "Failed" && item.status !== "NotReady") {
          isOk = false
          break
        }
      }
      this.isDeleteButtonDisable = !isOk
    },
    onDelete(row, type, isBatchDelete) {
      if (isBatchDelete) {
        this.submitDelete(row, type)
      } else {
        this.$confirm(this.$t("commons.confirm_message.delete"), this.$t("commons.button.delete"), {
          confirmButtonText: this.$t("commons.button.ok"),
          cancelButtonText: this.$t("commons.button.cancel"),
          type: "warning",
        }).then(() => {
          this.dialogDeleteVisible = false
          this.submitDelete(row, type)
        })
      }
    },
    submitDelete(row, type) {
      this.loading = true
      switch (type) {
        case "provisioner":
          listStorageClass(this.clusterName).then((data) => {
            let isClassExist = false
            for (let item of data.items) {
              if (item.provisioner === row.name) {
                isClassExist = true
                break
              }
            }
            if (isClassExist) {
              this.loading = false
              this.$message({ type: "error", message: this.$t("cluster.detail.storage.storage_class_exist") })
            } else {
              deleteProvisioner(this.clusterName, row).then(() => {
                this.search()
                this.loading = false
                this.$message({ type: "success", message: this.$t("commons.msg.op_success") })
              }).catch(() => {
                this.loading = false
              })
            }
          }).catch(() => {
            this.loading = false
          })
          break
        case "class":
          if (row.provisioner === "kubernetes.io/glusterfs") {
            let source = {
              cluster: this.clusterName,
              kind: "storageclass",
              name: row.parameters.secretName,
              namespace: row.parameters.secretNamespace,
            }
            deleteResoure(source).then(() => {
              this.deleteClass(row.metadata.name)
              this.loading = false
            }).catch(() => {
              this.loading = false
            })
          } else {
            this.loading = false
            this.deleteClass(row.metadata.name)
          }
          break
      }
    },
    onBatchDelete(type) {
      this.$confirm(this.$t("commons.confirm_message.delete"), this.$t("commons.button.delete"), {
        confirmButtonText: this.$t("commons.button.ok"),
        cancelButtonText: this.$t("commons.button.cancel"),
        type: "warning",
      }).then(() => {
        switch (type) {
          case "class":
            this.classSelection.forEach((item) => {
              this.onDelete(item, "class", true)
            })
            break
          case "provisioner":
            this.provisionerSelection.forEach((item) => {
              this.onDelete(item, "provisioner", true)
            })
            break
        }
      })
    },
    deleteClass(deleteName) {
      let source = {
        cluster: this.clusterName,
        kind: "storageclass",
        name: deleteName,
      }
      deleteResoure(source).then(() => {
        this.$message({ type: "success", message: this.$t("commons.msg.op_success") })
        this.search()
      })
    },
    openXterm(row) {
      if (row.status === "Terminating") {
        openLoggerWithName(this.clusterName, row.id + " (disable)")
      } else{
        openLoggerWithName(this.clusterName, row.id + " (enable)")
      }
    },
    onSync() {
      this.dialogSyncVisible = true
    },
    submitSync() {
      syncProvisioner(this.clusterName, this.provisionerSelection)
        .then(() => {
          this.search()
          this.$message({ type: "success", message: this.$t("cluster.detail.storage.start_provisioner_sync") })
          this.dialogSyncVisible = false
          this.provisionerSelection = []
        })
        .catch(() => {
          this.provisionerSelection = []
        })
    },
    polling() {
      this.timer = setInterval(() => {
        let flag = false
        const needPolling = ["Initializing", "Terminating", "Synchronizing", "Creating", "Waiting"]
        for (const item of this.provisionerDatas) {
          if (needPolling.indexOf(item.status) !== -1) {
            flag = true
            break
          }
        }
        if (flag) {
          listProvisioner(this.clusterName).then((data) => {
            this.provisionerDatas = data || []
          })
        }
      }, 10000)
    },
  },
  created() {
    this.clusterName = this.$route.params.name
    if (localStorage.getItem("storage_active_name")) {
      this.activeName = localStorage.getItem("storage_active_name")
    }
    this.getCluster()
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
.storage-alert {
  margin-bottom: 16px;
}

.storage-tabs {
  margin-bottom: 20px;
}

.sync-desc {
  margin: 0 0 12px;
  color: var(--ko-ink-2);
}

.sync-list {
  margin: 0;
  padding: 10px 14px;
  list-style: none;
  background-color: var(--ko-surface-subtle);
  border: 1px solid var(--ko-border);
  border-radius: var(--ko-radius-md);

  li {
    display: flex;
    align-items: center;
    justify-content: space-between;
    padding: 4px 0;
  }
}
</style>
