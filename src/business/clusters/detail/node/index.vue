<template>
  <div>
    <el-alert v-if="source === 'external'" :title="$t('cluster.detail.node.operator_help')" type="info" show-icon :closable="false" class="node-alert" />
    <div v-if="missingNodes.length > 0" class="missing-nodes-banner" role="status">
      <div class="missing-nodes-banner__content">
        <i class="el-icon-warning missing-nodes-banner__icon" aria-hidden="true"></i>
        <span>{{ $t('cluster.detail.node.missing_nodes_alert', [missingNodes.length]) }}</span>
      </div>
      <el-button
        size="mini"
        type="warning"
        plain
        icon="el-icon-delete"
        :disabled="hasActiveTask"
        @click="openSyncDialog()"
      >
        {{ $t('cluster.detail.node.clean_missing_nodes') }} ({{ missingNodes.length }})
      </el-button>
    </div>

    <complex-table ref="nodeData" :row-key="getRowKeys" :selects.sync="selects" @search="search" :data="data" v-loading="loading" :pagination-config="paginationConfig">
      <template #header>
        <div class="ko-toolbar-actions">
          <el-button size="small" type="primary" icon="el-icon-plus" :disabled="source === 'external' || buttonDisabled()" @click="create()">{{$t('commons.button.create')}}</el-button>
          <el-button size="small" icon="el-icon-video-pause" :disabled="!canCordonSelection" @click="onCordon('cordon')">{{$t('commons.button.cordon')}}</el-button>
          <el-button size="small" icon="el-icon-video-play" :disabled="!canUncordonSelection" @click="onCordon('uncordon')">{{$t('commons.button.active')}}</el-button>
          <el-button size="small" type="danger" plain icon="el-icon-delete" :disabled="!canDeleteSelection" @click="onDelete()">{{$t('commons.button.delete')}}</el-button>
        </div>
      </template>

      <el-table-column type="selection" :reserve-selection="true" width="44" fix></el-table-column>
      <el-table-column sortable :label="$t('commons.table.name')" show-overflow-tooltip min-width="115" prop="name" fix>
        <template v-slot:default="{row}">
          <el-link v-if="row.status.indexOf('Running') !== -1" type="info" @click="onDetailInfo(row)">{{ row.name }}</el-link>
          <span v-else class="node-name-muted">{{row.name}}</span>
        </template>
      </el-table-column>
      <el-table-column sortable prop="ip" :label="$t('host.ip')" width="122" fix>
        <template v-slot:default="{row}">
          <span class="ko-mono">{{getInternalIp(row)}}</span>
        </template>
      </el-table-column>
      <el-table-column sortable prop="version" :label="$t('cluster.version')" width="92" fix>
        <template v-slot:default="{row}">
          <span class="ko-code-inline">{{getVersion(row)}}</span>
        </template>
      </el-table-column>
      <el-table-column sortable :label="$t('user.role')" min-width="106" prop="roles" fix>
        <template v-slot:default="{row}">
          <div v-if="row.roles" class="role-tags">
            <el-tag v-for="role in row.roles.split(',')" :key="role" size="mini" :type="role === 'master' || role === 'control-plane' ? '' : 'info'">{{ role }}</el-tag>
          </div>
          <span v-else class="text-muted">-</span>
        </template>
      </el-table-column>
      <el-table-column sortable class="ko-status" :label="$t('commons.table.status')" prop="status" min-width="150" fix>
        <template v-slot:default="{row}">
          <div class="node-status-group">
            <span v-if="row.status.indexOf('Terminating') !== -1 && currentCluster.provider !== 'bareMetal'" class="ko-status-pill is-running">
              <i class="el-icon-loading" aria-hidden="true"></i>
              <span>{{ $t("commons.status.terminating") }}</span>
            </span>
            <button v-if="row.status.indexOf('Terminating') !== -1 && currentCluster.provider === 'bareMetal'" type="button" class="ko-status-pill is-running is-clickable" @click="getStatus(row)">
              <i class="el-icon-loading" aria-hidden="true"></i>
              <span>{{ $t("commons.status.terminating") }}</span>
              <i class="el-icon-arrow-right ko-status-action-icon" aria-hidden="true"></i>
            </button>
            <button v-if="row.status === 'Failed'" type="button" class="ko-status-pill is-danger is-clickable" @click="getStatus(row)">
              <span class="ko-status-dot" aria-hidden="true"></span>
              <span>{{ $t("commons.status.failed") }}</span>
              <i class="el-icon-arrow-right ko-status-action-icon" aria-hidden="true"></i>
            </button>
            <span v-if="row.status === 'Lost'" class="ko-status-pill is-danger">
              <span class="ko-status-dot" aria-hidden="true"></span>
              <span>{{ $t("commons.status.lost") }}</span>
            </span>
            <span v-if="row.missingInK8s && row.status !== 'Lost'" class="ko-status-pill is-warning">
              <span class="ko-status-dot" aria-hidden="true"></span>
              <span>{{ $t("cluster.detail.node.missing_in_k8s") }}</span>
            </span>
            <button v-if="row.status === 'Initializing'" type="button" class="ko-status-pill is-running is-clickable" @click="getStatus(row)">
              <i class="el-icon-loading" aria-hidden="true"></i>
              <span>{{ $t("commons.status.initializing") }}</span>
              <i class="el-icon-arrow-right ko-status-action-icon" aria-hidden="true"></i>
            </button>
            <span v-if="row.status.indexOf('Running') !== -1" class="ko-status-pill is-success">
              <span class="ko-status-dot" aria-hidden="true"></span>
              <span>{{ $t("commons.status.running") }}</span>
            </span>
            <span v-if="row.status.indexOf('SchedulingDisabled') !== -1" class="ko-status-pill is-warning">
              <span class="ko-status-dot" aria-hidden="true"></span>
              <span>{{ $t("commons.status.disable_scheduling") }}</span>
            </span>
            <span v-if="row.status === 'Creating'" class="ko-status-pill is-running">
              <i class="el-icon-loading" aria-hidden="true"></i>
              <span>{{ $t("commons.status.creating") }}</span>
            </span>
            <span v-if="row.status === 'Waiting'" class="ko-status-pill is-neutral">
              <i class="el-icon-loading" aria-hidden="true"></i>
              <span>{{ $t("commons.status.waiting") }}</span>
            </span>
            <span v-if="row.status === 'NotReady'" class="ko-status-pill is-danger">
              <span class="ko-status-dot" aria-hidden="true"></span>
              <span>{{ $t("commons.status.not_ready") }}</span>
            </span>
          </div>
        </template>
      </el-table-column>
      <el-table-column sortable :label="$t('commons.table.create_time')" prop="createdAt" width="146">
        <template v-slot:default="{row}">
          <span class="ko-time-cell">{{ row.createdAt | datetimeFormat }}</span>
        </template>
      </el-table-column>
      <fu-table-operations :buttons="buttons" :label="$t('commons.table.action')" width="116" fix />
    </complex-table>

    <el-dialog :title="$t('commons.button.create')" width="500px" :visible.sync="dialogCreateVisible" append-to-body>
      <el-alert v-if="provider === 'bareMetal'" :title="$t('cluster.creation.node_help')" type="info" show-icon :closable="false" class="dialog-alert" />
      <el-form label-position="left" :model="createForm" ref="createForm" :rules="rules" label-width="110px">
        <el-form-item v-if="provider === 'plan'" prop="increase" :label="$t('cluster.detail.node.increment')">
          <el-input-number :max="maxNodeNum" style="width: 100%" v-model.number="createForm.increase" clearable />
          <div class="input-help">{{$t('cluster.detail.node.node_expand_help', [currentCluster.specConf.maxNodeNum - data.length])}}</div>
        </el-form-item>

        <el-form-item v-if="provider === 'bareMetal'" prop="hosts" :label="$t('cluster.detail.node.host')">
          <el-select style="width: 100%" v-model="createForm.hosts" multiple filterable clearable>
            <el-option v-for="item of hosts" :key="item.name" :value="item.name" :label="`${item.name} (${item.ip})`">{{item.name}} ({{item.ip}})</el-option>
          </el-select>
          <div class="input-help">{{$t('cluster.detail.node.node_expand_help', [maxNodeNum])}}</div>
        </el-form-item>
      </el-form>
      <div slot="footer" class="dialog-footer">
        <el-button @click="dialogCreateVisible = false">{{$t('commons.button.cancel')}}</el-button>
        <el-button type="primary" :disabled="provider === '' || submitLoading" :loading="submitLoading" @click="submitCreate()" v-preventReClick>{{$t('commons.button.ok')}}</el-button>
      </div>
    </el-dialog>

    <el-dialog :title="$t('cluster.detail.node.node_detail')" width="760px" :visible.sync="dialogDetailVisible" append-to-body>
      <node-detail :DetaiInfo="currentNode"></node-detail>
      <div slot="footer" class="dialog-footer">
        <el-button @click="dialogDetailVisible = false">{{$t('commons.button.close')}}</el-button>
      </div>
    </el-dialog>

    <div v-if="dialogDeleteVisible">
      <batch-delete
        ref="batchDelete"
        :visiable="dialogDeleteVisible"
        :help-message="deleteHelpMessage"
        @changeVisble="changeVisble"
        :deleteLists="deleteLists"
        @submitDelete="submitDelete"
      />
    </div>

    <el-dialog :title="$t('cluster.detail.node.clean_missing_title')" width="540px" :visible.sync="dialogSyncVisible" append-to-body>
      <el-alert
        :title="$t('cluster.detail.node.clean_missing_help', [missingNodes.length])"
        type="warning"
        show-icon
        :closable="false"
        class="dialog-alert"
      />
      <div class="missing-nodes-list">
        <el-tag v-for="name in missingNodes" :key="name" size="small" type="info" class="ko-mono missing-nodes-list__item">{{ name }}</el-tag>
      </div>
      <div slot="footer" class="dialog-footer">
        <el-button @click="dialogSyncVisible = false" :disabled="syncLoading">{{ $t('commons.button.cancel') }}</el-button>
        <el-button type="danger" :loading="syncLoading" @click="submitSyncMissing()" v-preventReClick>
          {{ $t('cluster.detail.node.clean_missing_nodes') }}
        </el-button>
      </div>
    </el-dialog>

    <el-dialog @close="searchForPolling()" v-if='dialogLogVisible' :title="$t('task.condition_detail')" width="70%" :visible.sync="dialogLogVisible" append-to-body>
      <ko-logs :operation="operationType" :clusterName="clusterName" :nodeName="nodeName" @retry="onRetry" @cancle="cancleLog()" />
    </el-dialog>

    <el-dialog :title="$t('cluster.detail.node.cordon')" width="560px" :visible.sync="dialogCordonVisible" append-to-body>
      <div class="cordon-options">
        <label class="ko-option-card" :class="{ 'is-selected': modeSelect === 'safe' }">
          <el-radio v-model="modeSelect" label="safe">{{$t('cluster.detail.node.safe')}}</el-radio>
          <p class="ko-option-card__desc">{{$t('cluster.detail.node.safe_cordon_help')}}</p>
        </label>
        <label class="ko-option-card" :class="{ 'is-selected': modeSelect === 'force' }">
          <el-radio v-model="modeSelect" label="force">{{$t('cluster.detail.node.force')}}</el-radio>
          <div class="ko-option-card__desc">
            <div>{{$t('cluster.detail.node.force_drain_help1')}}</div>
            <ul class="drain-hints">
              <li>{{$t('cluster.detail.node.force_drain_help2')}}</li>
              <li>{{$t('cluster.detail.node.force_drain_help3')}}</li>
            </ul>
          </div>
        </label>
      </div>
      <div slot="footer" class="dialog-footer">
        <el-button @click="dialogCordonVisible = false">{{$t('commons.button.cancel')}}</el-button>
        <el-button type="primary" :disabled="submitLoading" :loading="submitLoading" @click="submitCordon(true)">{{$t('commons.button.submit')}}</el-button>
      </div>
    </el-dialog>
  </div>
</template>

<script>
import ComplexTable from "@/components/complex-table"

import { listNodesByPage, nodeBatchOperation, cordonNode, evictionNode, nodeReCreate, syncMissingNodes } from "@/api/cluster/node"
import { listClusterResourcesAll } from "@/api/cluster-resource"
import { getClusterByName } from "@/api/cluster"
import KoLogs from "@/components/ko-logs/index.vue"
import NodeDetail from "./detail"
import BatchDelete from "@/components/batch-delete"
import { listPod } from "@/api/cluster/cluster"
import Rule from "@/utils/rules"
import { openLoggerWithName } from "@/api/cluster/tasks"

export default {
  name: "ClusterNode",
  components: { ComplexTable, KoLogs, NodeDetail, BatchDelete },
  data() {
    return {
      buttons: [
        {
          label: this.$t("commons.button.cordon"),
          icon: "el-icon-video-pause",
          click: (row) => {
            this.selects = [row]
            this.onCordon("cordon")
          },
          disabled: (row) => {
            return row.missingInK8s || row.status !== "Running" || this.buttonDisabled(row)
          },
        },
        {
          label: this.$t("commons.button.active"),
          icon: "el-icon-video-play",
          click: (row) => {
            this.selects = [row]
            this.onCordon("active")
          },
          disabled: (row) => {
            return row.missingInK8s || row.status !== "Running, SchedulingDisabled" || this.buttonDisabled(row)
          },
        },
        {
          label: this.$t("commons.button.delete"),
          icon: "el-icon-delete",
          click: (row) => {
            this.onDelete(row)
          },
          disabled: (row) => {
            return (this.source === "external" && !row.missingInK8s) || this.buttonDisabled(row)
          },
        },
      ],
      loading: false,
      submitLoading: false,
      syncLoading: false,
      paginationConfig: {
        currentPage: 1,
        pageSize: 10,
        total: 0,
      },
      dialogCreateVisible: false,
      dialogSyncVisible: false,
      clusterName: "",
      selects: [],
      data: [],
      missingNodes: [],
      createForm: {
        hosts: [],
        nodes: [],
        increase: 1,
        statusId: "",
      },
      deleteForm: {
        nodes: "",
      },
      rules: {
        increase: [Rule.NumberRule],
        hosts: [Rule.RequiredRule],
      },
      dialogDetailVisible: false,
      detaiInfo: {
        metadata: {
          name: "",
          labels: [],
          labelsItem: [],
        },
        status: {
          nodeInfo: {},
          conditions: {},
        },
        spec: {},
      },
      // cluster logs
      dialogLogVisible: false,
      nodeName: "",
      operationType: "",
      dialogDeleteVisible: false,
      deleteLists: [],
      deleteHelpMessage: "",
      deleteLoadding: false,

      currentNode: {},
      currentCluster: {},
      maxNodeNum: 256,
      hosts: [],
      provider: null,
      source: null,
      dialogCordonVisible: false,
      modeSelect: "safe",
      timer: null,
    }
  },
  computed: {
    hasActiveTask() {
      const active = ["Initializing", "Terminating", "Waiting", "Terminating, SchedulingDisabled", "Creating"]
      return this.data.some((item) => active.indexOf(item.status) !== -1)
    },
    canCordonSelection() {
      return this.selects.length > 0 && this.selects.every((item) => !item.missingInK8s && item.status === "Running")
    },
    canUncordonSelection() {
      return this.selects.length > 0 && this.selects.every((item) => !item.missingInK8s && item.status === "Running, SchedulingDisabled")
    },
    canDeleteSelection() {
      if (this.selects.length < 1 || this.buttonDisabled()) {
        return false
      }
      if (this.source === "external") {
        return this.selects.every((item) => item.missingInK8s)
      }
      return true
    },
  },
  methods: {
    getRowKeys(row) {
      return row.name
    },
    normalizeNodeItems(items) {
      return (items || []).map((item) => {
        item.roles = this.getNodeRoles(item)
        if (item.info && item.info.spec && item.info.spec["unschedulable"]) {
          item.status += ", SchedulingDisabled"
        }
        return item
      })
    },
    search() {
      this.loading = true
      this.$refs.nodeData?.clearSelection()
      const { currentPage, pageSize } = this.paginationConfig
      listNodesByPage(this.clusterName, currentPage, pageSize, false)
        .then((data) => {
          this.loading = false
          const items = this.normalizeNodeItems(data.items)
          this.missingNodes = data.missingNodes || []
          if (items.length === 0 && currentPage > 1 && data.total > 0) {
            this.paginationConfig.currentPage = 1
            this.search()
            return
          }
          this.data = items
          this.paginationConfig.total = data.total
        })
        .catch(() => {
          this.loading = false
        })
    },
    searchForPolling() {
      const { currentPage, pageSize } = this.paginationConfig
      listNodesByPage(this.clusterName, currentPage, pageSize, true).then((data) => {
        const items = this.normalizeNodeItems(data.items)
        this.missingNodes = data.missingNodes || []
        if (items.length === 0 && currentPage > 1 && data.total > 0) {
          this.paginationConfig.currentPage = 1
          this.searchForPolling()
          return
        }
        this.data = items
        this.paginationConfig.total = data.total
      })
    },
    buttonDisabled(row) {
      const onPolling = ["Initializing", "Terminating", "Waiting", "Terminating, SchedulingDisabled", "Creating"]
      if (row) {
        return onPolling.indexOf(row.status) !== -1
      } else {
        for (const node of this.selects) {
          if (onPolling.indexOf(node.status) !== -1) {
            return true
          }
        }
        return false
      }
    },
    create() {
      this.dialogCreateVisible = true
      if (this.provider === "bareMetal") {
        listClusterResourcesAll(this.projectName, this.clusterName, "HOST").then((data) => {
          this.hosts = []
          data.items.forEach((item) => {
            if (item.status === "Running" && item.clusterId === "") {
              this.hosts.push(item)
            }
          })
        })
      }
      this.maxNodeNum = this.currentCluster.specConf.maxNodeNum - this.data.length
    },
    onDetailInfo(row) {
      this.currentNode = row.info
      this.dialogDetailVisible = true
    },
    submitCreate() {
      if (this.createForm.nodes > this.maxNodeNum) {
        this.$message({ type: "info", message: this.$t("cluster.detail.node.node_expand_help", [this.maxNodeNum]) })
        return
      }
      this.$refs["createForm"].validate((valid) => {
        if (valid) {
          this.submitLoading = true
          this.createForm.operation = "create"
          nodeBatchOperation(this.clusterName, this.createForm)
            .then(() => {
              this.$message({ type: "success", message: this.$t("commons.msg.create_success") })
              this.resetForm("createForm")
              this.dialogCreateVisible = false
              this.search()
              this.submitLoading = false
            })
            .catch(() => {
              this.submitLoading = false
              this.resetForm("createForm")
              this.dialogCreateVisible = false
            })
        } else {
          return false
        }
      })
    },
    resetForm(formName) {
      this.$refs[formName].resetFields()
    },
    changeVisble(val) {
      this.dialogDeleteVisible = val
    },
    isLiveMaster(row) {
      const roleStr = row.roles || row.role || ""
      const isMaster = roleStr.indexOf("master") !== -1 || roleStr.indexOf("control-plane") !== -1
      return isMaster && !row.missingInK8s
    },
    onDelete(row) {
      this.deleteLists = []
      let hasMissing = false
      if (row) {
        if (this.isLiveMaster(row)) {
          this.$message({ type: "info", message: this.$t("cluster.detail.node.is_master_node") })
          return
        }
        hasMissing = Boolean(row.missingInK8s)
        this.deleteLists.push(row.name)
      } else {
        if (this.selects.length === 0) {
          return
        }
        for (const r of this.selects) {
          if (this.isLiveMaster(r)) {
            this.$message({ type: "info", message: this.$t("cluster.detail.node.is_master_node") })
            return
          }
          if (r.missingInK8s) {
            hasMissing = true
          }
          this.deleteLists.push(r.name)
        }
      }
      this.deleteHelpMessage = hasMissing ? this.$t("cluster.detail.node.delete_missing_help") : ""
      this.dialogDeleteVisible = true
    },
    submitDelete(selects, force) {
      this.deleteLoadding = true
      const delForm = { operation: "delete", isForce: force, nodes: selects }
      nodeBatchOperation(this.clusterName, delForm)
        .then(() => {
          this.$message({ type: "success", message: this.$t("commons.msg.restart_after_delete") })
          this.selects = []
          this.search()
          this.dialogDeleteVisible = false
          this.deleteLoadding = false
        })
        .catch(() => {
          this.search()
          this.dialogDeleteVisible = false
          this.selects = []
          this.deleteLoadding = false
        })
    },
    openSyncDialog() {
      if (this.missingNodes.length === 0) {
        this.$message({ type: "info", message: this.$t("cluster.detail.node.clean_missing_empty") })
        return
      }
      this.dialogSyncVisible = true
    },
    submitSyncMissing() {
      this.syncLoading = true
      syncMissingNodes(this.clusterName)
        .then((res) => {
          const removed = (res && res.removedNodes) ? res.removedNodes.length : 0
          this.$message({
            type: "success",
            message: removed > 0
              ? this.$t("cluster.detail.node.clean_missing_success", [removed])
              : this.$t("cluster.detail.node.clean_missing_empty"),
          })
          this.dialogSyncVisible = false
          this.syncLoading = false
          this.selects = []
          this.search()
        })
        .catch(() => {
          this.syncLoading = false
        })
    },
    onCordon(operation) {
      if (operation === "cordon") {
        for (const item of this.selects) {
          if (item.status !== "Running") {
            this.$message({ type: "info", message: this.$t("cluster.detail.node.existing_cordoned") })
            return
          }
        }
        this.dialogCordonVisible = true
      } else {
        for (const item of this.selects) {
          if (item.status !== "Running, SchedulingDisabled") {
            this.$message({ type: "info", message: this.$t("cluster.detail.node.existing_actived") })
            return
          }
        }
        this.$confirm(this.$t("commons.confirm_message.uncordon"), this.$t("commons.message_box.prompt"), {
          confirmButtonText: this.$t("commons.button.confirm"),
          cancelButtonText: this.$t("commons.button.cancel"),
          type: "warning",
        }).then(() => {
          this.submitCordon(false)
        })
      }
    },
    submitCordon(isCordon) {
      this.submitLoading = true
      const ps = []
      for (const item of this.selects) {
        let nodeInfo = {
          name: item.name,
          cluster: this.clusterName,
          setUnschedulable: isCordon
        }
        ps.push(
          cordonNode(nodeInfo).then(() => {
            if (this.modeSelect === "force" && isCordon) {
              listPod(this.clusterName, "").then((data) => {
                this.bacthDeletePod(data.items, item.name)
              })
            }
          })
        )
      }
      Promise.all(ps)
        .then(() => {
          this.search()
          this.dialogCordonVisible = false
          this.submitLoading = false
          this.$message({ type: "success", message: this.$t("commons.msg.op_success") })
          this.selects = []
        })
        .catch(() => {
          this.submitLoading = false
          this.dialogCordonVisible = false
          this.search()
          this.selects = []
        })
    },
    bacthDeletePod(datas, nodeName) {
      const ps = []
      for (const pod of datas) {
        if (pod.spec.nodeName === nodeName) {
          if (pod.metadata.ownerReferences && pod.metadata.ownerReferences[0].kind === "DaemonSet") {
            return
          }
          let evict = {
            name: pod.metadata.name,
            cluster: this.clusterName,
            namespace: pod.metadata.namespace,
          }
          ps.push(evictionNode(evict))
        }
      }
      Promise.all(ps)
        .then(() => {
          this.search()
          this.$message({
            type: "success",
            message: this.$t("cluster.detail.node.drain_success"),
          })
        })
        .catch(() => {
          this.search()
        })
    },

    getInternalIp(item) {
      return item.ip ? item.ip : "N/a"
    },
    getVersion(item) {
      let result = "N/A"
      if (item.status.indexOf("Running") !== -1 && item.info && item.info.status && item.info.status.nodeInfo) {
        result = item.info.status.nodeInfo.kubeletVersion
      }
      return result
    },
    getNodeRoles(item) {
      let roles = []
      const labels = item.info && item.info.metadata && item.info.metadata.labels
      if (labels) {
        for (const key in labels) {
          if (key) {
            switch (key) {
              case "node-role.kubernetes.io/master":
                roles.push("master")
                break
              case "node-role.kubernetes.io/etcd":
                roles.push("etcd")
                break
              case "node-role.kubernetes.io/worker":
                roles.push("worker")
                break
              case "node-role.kubernetes.io/control-plane":
                roles.push("control-plane")
                break
            }
          }
        }
      }
      if (roles.length === 0 && item.role) {
        roles.push(item.role)
      }
      return roles.join(",")
    },
    getCluster() {
      getClusterByName(this.clusterName).then((data) => {
        this.currentCluster = data
        this.provider = this.currentCluster.provider
        this.source = this.currentCluster.source
      })
    },

    // cluster logs
    getStatus(row) {
      if (row.status.indexOf("Terminating") !== -1) {
        openLoggerWithName(this.clusterName, row.currentTaskID || this.currentCluster.currentTaskID)
        return
      }
      this.operationType = "waiting-poll"
      this.dialogLogVisible = true
      this.currentNode = row
      this.nodeName = row.name
    },
    onRetry(operation, id) {
      switch (operation) {
        case "CLUSTER_NODE_EXTEND":
          nodeReCreate(this.clusterName, { statusID: id })
          break
        case "CLUSTER_NODE_SHRINK":
          nodeBatchOperation(this.clusterName, { operation: "delete", nodes: [this.currentNode.name] })
          break
      }
    },
    cancleLog() {
      this.searchForPolling()
      this.dialogLogVisible = false
    },

    polling() {
      this.timer = setInterval(() => {
        let flag = false
        const needPolling = ["Initializing", "Terminating", "Waiting", "Terminating, SchedulingDisabled", "Creating"]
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
  created() {
    this.clusterName = this.$route.params.name
    this.projectName = this.$route.params.project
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
.node-alert {
  margin-bottom: 16px;
}

.missing-nodes-banner {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  justify-content: space-between;
  gap: 12px;
  padding: 10px 14px;
  margin-bottom: 16px;
  border-radius: var(--ko-radius-md);
  background-color: #FFFBEB;
  border: 1px solid #FDE68A;
  color: #92400E;
  font-size: 13px;

  &__content {
    display: flex;
    align-items: center;
    gap: 8px;
    line-height: 1.5;
    flex: 1 1 260px;
  }

  &__icon {
    color: #D97706;
    font-size: 16px;
    flex-shrink: 0;
  }
}

.missing-nodes-list {
  display: flex;
  flex-wrap: wrap;
  gap: 6px;
  max-height: 220px;
  overflow-y: auto;
  padding: 10px;
  border-radius: var(--ko-radius-md);
  background-color: var(--ko-surface-subtle);
  border: 1px solid var(--ko-border);

  &__item {
    margin: 0;
  }
}

.node-name-muted {
  color: var(--ko-ink-2);
  font-weight: 500;
}

.role-tags {
  display: inline-flex;
  flex-wrap: wrap;
  gap: 4px;
}

.node-status-group {
  display: inline-flex;
  flex-wrap: wrap;
  align-items: center;
  gap: 6px;
}

.text-muted {
  color: var(--ko-ink-3);
}

.dialog-alert {
  margin-bottom: 16px;
}

.drain-hints {
  margin: 6px 0 0;
  padding-left: 18px;

  li + li {
    margin-top: 2px;
  }
}

.dialog {
  height: 480px;
  ::v-deep .el-scrollbar__wrap {
    height: 100%;
    overflow-x: hidden;
  }
}
</style>
