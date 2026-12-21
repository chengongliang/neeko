<template>
  <div v-loading="loading">
    <el-alert :title="$t('cluster.detail.component.operator_help')" type="info" show-icon :closable="false" class="component-alert" />
    <complex-table ref="nsData" :row-key="getRowKeys" :selects.sync="selects" :data="data">
      <template #header>
        <div class="ko-toolbar-actions">
          <el-button size="small" type="primary" plain icon="el-icon-refresh" @click="onSync()">{{$t('commons.button.sync')}}</el-button>
        </div>
      </template>

      <el-table-column type="selection" :reserve-selection="true" width="44" fix></el-table-column>
      <el-table-column sortable :label="$t('commons.table.name')" prop="name" width="150" fix>
        <template v-slot:default="{row}">
          <span v-if="row.name !== 'istio' || row.status !== 'enable'" class="component-name">{{ row.name }}</span>
          <el-link v-else type="info" @click="showIstioDetail(row)">{{ row.name }}</el-link>
        </template>
      </el-table-column>
      <el-table-column :label="$t('cluster.version')" prop="version" width="126" fix>
        <template v-slot:default="{row}">
          <span class="ko-code-inline">{{ row.version }}</span>
        </template>
      </el-table-column>
      <el-table-column :label="$t('commons.table.description')" min-width="260" prop="describe" fix>
        <template v-slot:default="{row}">{{ $t('cluster.detail.component.' + row.describe) }}</template>
      </el-table-column>
      <el-table-column :label="$t('commons.table.status')" width="144" prop="status" fix>
        <template v-slot:default="{row}">
          <span v-if="row.status === 'enable'" class="ko-status-pill is-success">
            <span class="ko-status-dot" aria-hidden="true"></span>
            <span>{{ $t("commons.button.enable") }}</span>
          </span>
          <span v-else-if="row.status === 'disable'" class="ko-status-pill is-neutral">
            <span class="ko-status-dot" aria-hidden="true"></span>
            <span>{{ $t("commons.button.disable") }}</span>
          </span>
          <span v-else-if="row.status === 'Waiting'" class="ko-status-pill is-neutral">
            <i class="el-icon-loading" aria-hidden="true"></i>
            <span>{{ $t("commons.status.waiting") }}</span>
          </span>
          <button v-else-if="row.status === 'Failed'" type="button" class="ko-status-pill is-danger is-clickable" @click="getStatus(row)">
            <span class="ko-status-dot" aria-hidden="true"></span>
            <span>{{ $t("commons.status.failed") }}</span>
            <i class="el-icon-arrow-right ko-status-action-icon" aria-hidden="true"></i>
          </button>
          <button v-else-if="row.status === 'NotReady'" type="button" class="ko-status-pill is-danger is-clickable" @click="openXterm(row)">
            <span class="ko-status-dot" aria-hidden="true"></span>
            <span>{{ $t("commons.status.not_ready") }}</span>
            <i class="el-icon-arrow-right ko-status-action-icon" aria-hidden="true"></i>
          </button>
          <button v-else-if="row.status === 'Initializing'" type="button" class="ko-status-pill is-running is-clickable" @click="openXterm(row)">
            <i class="el-icon-loading" aria-hidden="true"></i>
            <span>{{ $t("commons.status.initializing") }}</span>
            <i class="el-icon-arrow-right ko-status-action-icon" aria-hidden="true"></i>
          </button>
          <button v-else-if="row.status === 'Terminating'" type="button" class="ko-status-pill is-running is-clickable" @click="openXterm(row)">
            <i class="el-icon-loading" aria-hidden="true"></i>
            <span>{{ $t("commons.status.terminating") }}</span>
            <i class="el-icon-arrow-right ko-status-action-icon" aria-hidden="true"></i>
          </button>
          <span v-else-if="row.status === 'Synchronizing'" class="ko-status-pill is-running">
            <i class="el-icon-loading" aria-hidden="true"></i>
            <span>{{ $t("commons.status.synchronizing") }}</span>
          </span>
          <span v-else class="ko-status-pill is-neutral">{{ row.status }}</span>
        </template>
      </el-table-column>
      <el-table-column :label="$t('commons.table.action')" width="124" prop="status.phase" fix>
        <template v-slot:default="{row}">
          <el-button v-if="row.status === 'enable'" size="mini" type="danger" plain icon="el-icon-video-pause" @click="stopComponent(row, false)">{{ $t("commons.button.disable") }}</el-button>
          <el-button v-else-if="row.status === 'disable'" size="mini" type="primary" plain :disabled="row.disabled" icon="el-icon-video-play" @click="startComponent(row, false)">{{ $t("commons.button.enable") }}</el-button>
          <el-button v-else-if="row.status === 'Failed'" size="mini" type="danger" plain @click="stopComponent(row, true)">{{ $t("commons.button.disable") }}</el-button>
          <span v-else class="text-muted">-</span>
        </template>
      </el-table-column>
    </complex-table>

    <el-dialog title="Istio" width="600px" :visible.sync="dialogIstioVisible" append-to-body>
      <istio-component ref="istio_component"></istio-component>
      <div slot="footer" class="dialog-footer">
        <el-button size="small" @click="dialogIstioVisible = false">{{ $t("commons.button.cancel") }}</el-button>
        <el-button size="small" type="primary" @click="submitIstio">{{ $t("commons.button.submit") }}</el-button>
      </div>
    </el-dialog>

    <el-dialog title="Istio" width="600px" :visible.sync="dialogIstioDetailVisible" append-to-body>
      <istio-detail :istioVars="istioVars"></istio-detail>
      <div slot="footer" class="dialog-footer">
        <el-button size="small" @click="dialogIstioDetailVisible = false">{{ $t("commons.button.close") }}</el-button>
      </div>
    </el-dialog>

    <el-dialog :title="$t('commons.button.sync')" width="460px" :visible.sync="dialogSyncVisible" append-to-body>
      <p class="sync-desc">{{ $t("cluster.detail.component.ensure_component_sync") }}</p>
      <ul class="sync-list">
        <li :key="component.name" v-for="component of selects">
          <span class="component-name">{{ component.name }}</span>
          <span class="ko-code-inline">{{ component.version }}</span>
        </li>
      </ul>
      <div slot="footer" class="dialog-footer">
        <el-button @click="dialogSyncVisible = false">{{ $t("commons.button.cancel") }}</el-button>
        <el-button type="primary" @click="submitSync()">{{ $t("commons.button.ok") }}</el-button>
      </div>
    </el-dialog>

    <metallb-component @search="search" ref="metallb_component"></metallb-component>

    <el-dialog :title="$t('commons.button.error_msg')" width="680px" :visible.sync="dialogVisible" append-to-body>
      <template slot="title">
        <span class="el-dialog__title">{{ formatMsgs.failed ? formatMsgs.name : $t('commons.button.error_msg') }}</span>
      </template>
      <div v-if="formatMsgs.type !== 'unFormat'">
        <el-collapse v-model="activeNames">
          <el-collapse-item v-if="formatMsgs.info.msg" title="message" name="1">
            <pre class="ko-log-block">{{ formatMsgs.info.msg }}</pre>
          </el-collapse-item>
          <el-collapse-item v-if="formatMsgs.info.stderr" title="stderr" name="2">
            <pre class="ko-log-block">{{ formatMsgs.info.stderr }}</pre>
          </el-collapse-item>
          <el-collapse-item v-if="formatMsgs.info.stdout" title="stdout" name="3">
            <pre class="ko-log-block">{{ formatMsgs.info.stdout }}</pre>
          </el-collapse-item>
        </el-collapse>
      </div>
      <div v-else>
        <pre class="ko-log-block">{{ formatMsgs.info | errorFormat }}</pre>
      </div>
      <div slot="footer" class="dialog-footer">
        <el-button size="small" @click="dialogVisible = false">{{ $t("commons.button.close") }}</el-button>
        <el-button size="small" type="danger" plain v-preventReClick @click="stopComponent(component, true)">{{ $t("commons.button.disable") }}</el-button>
      </div>
    </el-dialog>
  </div>
</template>

<script>
import ComplexTable from "@/components/complex-table"
import { getComponents, createComponent, deleteComponent, syncComponents } from "@/api/cluster"
import { openLoggerWithName } from "@/api/cluster/tasks"
import IstioComponent from "./istio/index.vue"
import MetallbComponent from "./metallb/index.vue"
import IstioDetail from "./istio/detail.vue"
import { ansibleErrFormat } from "@/utils/format_ansible_err"

export default {
  name: "ClusterNamespace",
  components: { ComplexTable, IstioComponent, MetallbComponent, IstioDetail },
  data() {
    return {
      clusterName: "",
      data: [],
      selects: [],
      formatMsgs: {
        name: "",
        info: {},
        failed: false,
      },
      component: {
        name: "",
        clusterName: "",
        type: "",
        version: "",
        vars: {},
      },
      loading: false,
      dialogVisible: false,
      dialogIstioVisible: false,
      dialogIstioDetailVisible: false,
      istioVars: {},
      dialogSyncVisible: false,
      activeNames: ["1", "2", "3"],
    }
  },
  methods: {
    getRowKeys(row) {
      return row.name
    },
    search() {
      getComponents(this.clusterName).then((data) => {
        this.data = data
      })
    },
    openXterm(row) {
      if (row.status === "Terminating") {
        openLoggerWithName(this.clusterName, row.id + " (disable)")
      }
      if (row.status === "Initializing" || row.status === "NotReady") {
        openLoggerWithName(this.clusterName, row.id + " (enable)")
      }
    },
    onSync() {
      if (this.selects.length === 0) {
        this.$confirm(this.$t("commons.confirm_message.enable_component_select"), this.$t("commons.message_box.prompt"), {
          confirmButtonText: this.$t("commons.button.confirm"),
          cancelButtonText: this.$t("commons.button.cancel"),
          type: "warning",
        }).then(() => {
          this.selects = this.data
          this.submitSync()
        })
      } else {
        this.dialogSyncVisible = true
      }
    },
    submitSync() {
      let names = []
      for (const c of this.selects) {
        names.push(c.name)
      }
      let data = {
        clusterName: this.clusterName,
        names: names,
      }
      syncComponents(data).then(() => {
        this.search()
        this.dialogSyncVisible = false
      })
    },
    showIstioDetail(row) {
      this.istioVars = row.vars
      this.dialogIstioDetailVisible = true
    },
    submitIstio() {
      this.component.vars = this.component.vars === "" ? {} : this.component.vars
      var vars = this.$refs.istio_component.gatherVars(this.component.vars)
      if (vars) {
        let data = {
          clusterName: this.clusterName,
          name: this.component.name,
          type: this.component.type,
          version: this.component.version,
          vars: vars,
        }
        createComponent(data).then(() => {
          this.dialogIstioVisible = false
          this.dialogVisible = false
          this.search()
        })
      }
    },
    startComponent(row, force) {
      this.component = row
      if (row.name === "istio") {
        this.dialogIstioVisible = true
        return
      }
      if (row.name === "metallb") {
        row.clusterName = this.clusterName
        this.$refs.metallb_component.acceptParam(row)
        return
      }
      let data = {
        clusterName: this.clusterName,
        name: row.name,
        type: row.type,
        version: row.version,
      }
      if (force) {
        createComponent(data).then(() => {
          this.dialogVisible = false
          this.search()
        })
        return
      }
      this.$confirm(this.$t("commons.confirm_message.enable_component", [row.name]), this.$t("commons.message_box.prompt"), {
        confirmButtonText: this.$t("commons.button.confirm"),
        cancelButtonText: this.$t("commons.button.cancel"),
        type: "warning",
      }).then(() => {
        this.loading = true
        createComponent(data).then(() => {
          this.search()
          this.loading = false
        }).catch(() => {
          this.loading = false
        })
      })
    },
    stopComponent(row, force) {
      if (force) {
        deleteComponent(this.clusterName, row.name).then(() => {
          this.dialogVisible = false
          this.search()
        })
        return
      }
      this.$confirm(this.$t("commons.confirm_message.disable_component", [row.name]), this.$t("commons.message_box.prompt"), {
        confirmButtonText: this.$t("commons.button.confirm"),
        cancelButtonText: this.$t("commons.button.cancel"),
        type: "warning",
      }).then(() => {
        this.loading = true
        deleteComponent(this.clusterName, row.name).then(() => {
          this.search()
          this.loading = false
        }).catch(() => {
          this.loading = false
        })
      })
    },
    getStatus(row) {
      this.component = row
      this.formatMsgs = ansibleErrFormat(row.message)[0]
      this.dialogVisible = true
    },
    polling() {
      this.timer = setInterval(() => {
        let flag = false
        const needPolling = ["Initializing", "Terminating", "Waiting", "Synchronizing"]
        for (const item of this.data) {
          if (needPolling.indexOf(item.status) !== -1) {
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
  created() {
    this.clusterName = this.$route.params.name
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
.component-alert {
  margin-bottom: 16px;
}

.component-name {
  font-weight: 500;
  color: var(--ko-ink-1);
}

.text-muted {
  color: var(--ko-ink-3);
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
