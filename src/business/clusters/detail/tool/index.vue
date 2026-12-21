<template>
  <div>
    <div class="tool-toolbar ko-toolbar-actions">
      <el-tooltip placement="bottom-start">
        <div slot="content">
          {{$t('cluster.detail.tool.sync_tool_help1')}}<br />
          <li>{{$t('cluster.detail.tool.sync_tool_help2')}}</li>
          <li>{{$t('cluster.detail.tool.sync_tool_help3')}}</li>
        </div>
        <el-button v-if="!syncStatus" size="small" type="primary" plain icon="el-icon-refresh-left" @click="syncToolStatus">{{$t('cluster.detail.tool.sync_tool')}}</el-button>
        <el-button v-else size="small" type="primary" plain icon="el-icon-loading" disabled>{{$t('commons.status.synchronizing')}}...</el-button>
      </el-tooltip>

      <el-tooltip v-if="flexStatus === 'enable'" placement="bottom-start">
        <div slot="content">{{$t('cluster.detail.tool.disable_flex_ip_help')}}</div>
        <el-button size="small" icon="el-icon-video-pause" @click="disableFlexIp">{{$t('host.disable_flex_ip')}}</el-button>
      </el-tooltip>

      <el-tooltip v-if="flexStatus === 'disable'" placement="bottom-start">
        <div slot="content">{{$t('cluster.detail.tool.enable_flex_ip_help')}}</div>
        <el-button size="small" icon="el-icon-video-play" @click="enableFlexIp">{{$t('host.enable_flex_ip')}}</el-button>
      </el-tooltip>
    </div>

    <div class="tool-grid" v-loading="loading">
      <div class="tool-card" v-for="tool in tools" :key="tool.name">
        <div class="tool-card__header">
          <div class="tool-card__identity">
            <div class="tool-card__logo">
              <img :src="require('@/assets/images/tools/' + tool.logo)" :alt="tool.name" />
            </div>
            <div class="tool-card__title-group">
              <div class="tool-card__name">{{tool.name}}</div>
              <span class="ko-code-inline">{{tool.version}}</span>
            </div>
          </div>
          <span v-if="tool.status === 'Running'" class="ko-status-pill is-success">
            <span class="ko-status-dot" aria-hidden="true"></span>
            <span>{{$t('commons.status.running')}}</span>
          </span>
          <span v-else-if="tool.status === 'Failed'" class="ko-status-pill is-danger">
            <span class="ko-status-dot" aria-hidden="true"></span>
            <span>{{$t('commons.status.failed')}}</span>
          </span>
          <span v-else-if="tool.status === 'Initializing'" class="ko-status-pill is-running">
            <i class="el-icon-loading" aria-hidden="true"></i>
            <span>{{$t('commons.status.initializing')}}</span>
          </span>
          <span v-else-if="tool.status === 'Upgrading'" class="ko-status-pill is-running">
            <i class="el-icon-loading" aria-hidden="true"></i>
            <span>{{$t('commons.status.upgrading')}}</span>
          </span>
          <span v-else-if="tool.status === 'Terminating'" class="ko-status-pill is-running">
            <i class="el-icon-loading" aria-hidden="true"></i>
            <span>{{$t('commons.status.terminating')}}</span>
          </span>
          <span v-else class="ko-status-pill is-neutral">
            <span class="ko-status-dot" aria-hidden="true"></span>
            <span>{{$t('commons.button.disable')}}</span>
          </span>
        </div>

        <p class="tool-card__desc">{{tool.describeInfo}}</p>

        <div class="tool-card__footer">
          <template v-if="tool.status === 'Waiting'">
            <el-button size="mini" type="primary" plain icon="el-icon-video-play" @click="onEnable(tool)">{{$t('commons.button.enable')}}</el-button>
          </template>
          <template v-else-if="tool.status === 'Failed'">
            <el-button size="mini" type="danger" plain @click="onErrorShow(tool)">{{$t('commons.button.error_msg')}}</el-button>
            <el-button size="mini" type="primary" plain @click="onEnable(tool)">{{$t('commons.button.enable')}}</el-button>
          </template>
          <template v-else-if="tool.status === 'Running'">
            <el-button v-if="tool.higher_version" size="mini" type="warning" plain @click="onUpgrade(tool)">{{$t('commons.button.upgrade')}}</el-button>
            <el-button size="mini" type="danger" plain @click="onDisable(tool)">{{$t('commons.button.disable')}}</el-button>
            <el-button v-if="tool.frame" size="mini" type="primary" icon="el-icon-top-right" @click="openFrame(tool)">{{$t('commons.button.jump_to')}}</el-button>
          </template>
          <template v-else>
            <span class="tool-card__busy">{{$t('commons.status.' + tool.status.toLowerCase())}}...</span>
          </template>
        </div>
      </div>
    </div>

    <el-dialog :title="$t('cluster.detail.tool.enable_title') + (toolForm.name ? ' — ' + toolForm.name : '')" width="560px" :close-on-click-modal="false" :visible.sync="dialogEnableVisible" append-to-body>
      <el-form label-position="left" :model="toolForm" ref="toolForm" label-width="150px">

        <el-form-item :label="$t('cluster.detail.tag.namespace')" prop="vars.namespace" :rules="requiredRules">
          <el-select style="width: 100%" filterable v-model="toolForm.vars['namespace']" clearable>
            <el-option v-for="item of namespaces" :key="item" :value="item">{{item}}</el-option>
          </el-select>
        </el-form-item>

        <div v-if="toolForm.name === 'chartmuseum'">
          <el-form-item :label="$t('cluster.detail.tool.enable_storage')">
            <el-switch v-model="toolForm.vars['persistence_enabled']" :active-text="$t('commons.button.enable')"
                        :inactive-text="$t('commons.button.disable')"></el-switch>
          </el-form-item>
          <div v-if="toolForm.vars['persistence_enabled']">
            <el-form-item :label="$t('cluster.detail.tool.storage_class')" prop="vars.persistence_storageClass" :rules="requiredRules">
              <el-select style="width: 100%" filterable v-model="toolForm.vars['persistence_storageClass']" clearable>
                <el-option v-for="item of storages" :key="item" :value="item">{{item}}</el-option>
              </el-select>
            </el-form-item>
            <el-form-item :label="$t('cluster.detail.tool.storage_size')" prop="vars.persistence_size" :rules="numberRules">
              <el-input-number :step="1" step-strictly style="width: 100%" v-model="toolForm.vars['persistence_size']" clearable></el-input-number>
            </el-form-item>
            <el-form-item :label="$t('cluster.detail.tag.node')">
              <el-select style="width: 100%" filterable v-model="toolForm.vars['nodeSelector_kubernetes\\_io/hostname']" clearable>
                <el-option v-for="item of nodes" :key="item" :value="item">{{item}}</el-option>
              </el-select>
            </el-form-item>
          </div>
        </div>

        <div v-if="toolForm.name === 'prometheus'">
          <el-form-item :label="$t('cluster.detail.tool.data_retention')" prop="vars.server_retention" :rules="numberRules">
            <el-input-number :step="1" step-strictly style="width: 100%" v-model="toolForm.vars['server_retention']" clearable></el-input-number>
          </el-form-item>
          <el-form-item :label="$t('cluster.detail.tool.enable_storage')">
            <el-switch v-model="toolForm.vars['server_persistentVolume_enabled']" :active-text="$t('commons.button.enable')"
                        :inactive-text="$t('commons.button.disable')"></el-switch>
          </el-form-item>
          <div v-if="toolForm.vars['server_persistentVolume_enabled']">
            <el-form-item :label="$t('cluster.detail.tool.storage_class')" prop="vars.server_persistentVolume_storageClass" :rules="requiredRules">
              <el-select style="width: 100%" filterable v-model="toolForm.vars['server_persistentVolume_storageClass']" clearable>
                <el-option v-for="item of storages" :key="item" :value="item">{{item}}</el-option>
              </el-select>
            </el-form-item>
            <el-form-item :label="$t('cluster.detail.tool.storage_size')" prop="vars.server_persistentVolume_size" :rules="numberRules">
              <el-input-number :step="1" step-strictly style="width: 100%" v-model="toolForm.vars['server_persistentVolume_size']" clearable></el-input-number>
            </el-form-item>
            <el-form-item :label="$t('cluster.detail.tag.node')">
              <el-select style="width: 100%" filterable v-model="toolForm.vars['server_nodeSelector_kubernetes\\_io/hostname']" clearable>
                <el-option v-for="item of nodes" :key="item" :value="item">{{item}}</el-option>
              </el-select>
            </el-form-item>
          </div>
        </div>

        <div v-if="toolForm.name === 'logging'">
          <el-form-item :label="$t('cluster.detail.tool.search_index')" prop="vars.fluentd__elasticsearch_elasticsearch_logstashPrefix" :rules="requiredRules">
            <el-input v-model="toolForm.vars['fluentd__elasticsearch_elasticsearch_logstashPrefix']" clearable></el-input>
            <div class="input-help">{{$t('cluster.detail.tool.search_index_help')}}</div>
          </el-form-item>
          <el-form-item :label="$t('cluster.detail.tool.replicas')" prop="vars.elasticsearch_replicas" :rules="numberRules">
            <el-input-number :min="0" :max="nodeNum" :step="1" step-strictly style="width: 100%" @blur="checkReplicas" v-model="toolForm.vars['elasticsearch_replicas']" clearable></el-input-number>
            <div v-if="isReplicasValid" class="input-help">{{$t('cluster.detail.tool.max_replicas_num')}} : {{nodeNum}}</div>
            <div v-if="!isReplicasValid"><span class="input-error">{{$t('cluster.detail.tool.max_replicas_num')}} : {{nodeNum}}</span></div>
          </el-form-item>
          <el-form-item :label="$t('cluster.detail.tool.hip_memory')" prop="vars.elasticsearch_esJavaOpts_item" :rules="numberRules">
            <el-input-number :step="1" step-strictly style="width: 100%" v-model="toolForm.vars['elasticsearch_esJavaOpts_item']" clearable></el-input-number>
            <div class="input-help">{{$t('cluster.detail.tool.default_hip_memory')}}</div>
          </el-form-item>
          <el-form-item :label="$t('cluster.detail.tool.enable_storage')">
            <el-switch v-model="toolForm.vars['elasticsearch_persistence_enabled']" :active-text="$t('commons.button.enable')"
                        :inactive-text="$t('commons.button.disable')"></el-switch>
          </el-form-item>
          <div v-if="toolForm.vars['elasticsearch_persistence_enabled']">
            <el-form-item :label="$t('cluster.detail.tool.storage_class')" prop="vars.elasticsearch_volumeClaimTemplate_storageClassName" :rules="requiredRules">
              <el-select style="width: 100%" filterable v-model="toolForm.vars['elasticsearch_volumeClaimTemplate_storageClassName']" clearable>
                <el-option v-for="item of storages" :key="item" :value="item">{{item}}</el-option>
              </el-select>
            </el-form-item>
            <el-form-item :label="$t('cluster.detail.tool.storage_size')" prop="vars.elasticsearch_volumeClaimTemplate_resources_requests_storage" :rules="numberRules">
              <el-input-number :step="1" step-strictly style="width: 100%" v-model="toolForm.vars['elasticsearch_volumeClaimTemplate_resources_requests_storage']" clearable></el-input-number>
            </el-form-item>
          </div>
        </div>

        <div v-if="toolForm.name === 'loki'">
          <el-form-item :label="$t('cluster.detail.tool.enable_storage')">
            <el-switch v-model="toolForm.vars['loki_persistence_enabled']" :active-text="$t('commons.button.enable')"
                        :inactive-text="$t('commons.button.disable')"></el-switch>
          </el-form-item>
          <div v-if="toolForm.vars['loki_persistence_enabled']">
            <el-form-item :label="$t('cluster.detail.tool.storage_class')" prop="vars.loki_persistence_storageClassName" :rules="requiredRules">
              <el-select style="width: 100%" filterable v-model="toolForm.vars['loki_persistence_storageClassName']" clearable>
                <el-option v-for="item of storages" :key="item" :value="item">{{item}}</el-option>
              </el-select>
            </el-form-item>
            <el-form-item :label="$t('cluster.detail.tool.storage_size')" prop="vars.loki_persistence_size" :rules="numberRules">
              <el-input-number :step="1" step-strictly style="width: 100%" v-model="toolForm.vars['loki_persistence_size']" clearable></el-input-number>
            </el-form-item>
            <el-form-item :label="$t('cluster.detail.tag.node')">
              <el-select style="width: 100%" filterable v-model="toolForm.vars['loki_nodeSelector_kubernetes\\_io/hostname']" clearable>
                <el-option v-for="item of nodes" :key="item" :value="item">{{item}}</el-option>
              </el-select>
            </el-form-item>
          </div>
        </div>

        <div v-if="toolForm.name === 'grafana'">
          <el-form-item :label="$t('cluster.detail.tool.password')" prop="vars.adminPassword" :rules="passwordRules">
            <el-input @blur="checkPassword" type="password" show-password v-model="toolForm.vars['adminPassword']" clearable></el-input>
          </el-form-item>
          <el-form-item :label="$t('cluster.detail.tool.password_re')" prop="vars.adminPasswordRe" :rules="passwordRules">
            <el-input @blur="checkPassword" type="password" show-password v-model="toolForm.vars['adminPasswordRe']" clearable></el-input>
            <div v-if="!isPasswordValid"><span class="input-error">{{$t('cluster.detail.tool.grafana_password_help')}}</span></div>
          </el-form-item>
          <el-form-item :label="$t('cluster.detail.tool.enable_storage')">
            <el-switch v-model="toolForm.vars['persistence_enabled']" :active-text="$t('commons.button.enable')"
                        :inactive-text="$t('commons.button.disable')"></el-switch>
          </el-form-item>
          <div v-if="toolForm.vars['persistence_enabled']">
            <el-form-item :label="$t('cluster.detail.tool.storage_class')" prop="vars.persistence_storageClassName" :rules="requiredRules">
              <el-select style="width: 100%" filterable v-model="toolForm.vars['persistence_storageClassName']" clearable>
                <el-option v-for="item of storages" :key="item" :value="item">{{item}}</el-option>
              </el-select>
            </el-form-item>
            <el-form-item :label="$t('cluster.detail.tool.storage_size')" prop="vars.persistence_size" :rules="numberRules">
              <el-input-number :step="1" step-strictly style="width: 100%" v-model="toolForm.vars['persistence_size']" clearable></el-input-number>
            </el-form-item>
            <el-form-item :label="$t('cluster.detail.tag.node')">
              <el-select style="width: 100%" filterable v-model="toolForm.vars['nodeSelector_kubernetes\\_io/hostname']" clearable>
                <el-option v-for="item of nodes" :key="item" :value="item">{{item}}</el-option>
              </el-select>
            </el-form-item>
          </div>
        </div>

        <div v-if="toolForm.name === 'registry'">
          <el-form-item :label="$t('cluster.detail.tool.enable_storage')">
            <el-switch v-model="toolForm.vars['persistence_enabled']" :active-text="$t('commons.button.enable')"
                        :inactive-text="$t('commons.button.disable')"></el-switch>
          </el-form-item>
          <div v-if="toolForm.vars['persistence_enabled']">
            <el-form-item :label="$t('cluster.detail.tool.storage_class')" prop="vars.persistence_storageClass" :rules="requiredRules">
              <el-select style="width: 100%" filterable v-model="toolForm.vars['persistence_storageClass']" clearable>
                <el-option v-for="item of storages" :key="item" :value="item">{{item}}</el-option>
              </el-select>
            </el-form-item>
            <el-form-item :label="$t('cluster.detail.tool.storage_size')" prop="vars.persistence_size" :rules="numberRules">
              <el-input-number :step="1" step-strictly style="width: 100%" v-model="toolForm.vars['persistence_size']" clearable></el-input-number>
            </el-form-item>
            <el-form-item :label="$t('cluster.detail.tag.node')">
              <el-select style="width: 100%" filterable v-model="toolForm.vars['nodeSelector_kubernetes\\_io/hostname']" clearable>
                <el-option v-for="item of nodes" :key="item" :value="item">{{item}}</el-option>
              </el-select>
            </el-form-item>
          </div>
        </div>

        <div v-if="toolForm.name === 'kubeapps'">
          <el-form-item :label="$t('cluster.detail.tool.enable_storage')">
            <el-switch v-model="toolForm.vars['postgresql_persistence_enabled']" :active-text="$t('commons.button.enable')"
                        :inactive-text="$t('commons.button.disable')"></el-switch>
          </el-form-item>
          <div v-if="toolForm.vars['postgresql_persistence_enabled']">
            <el-form-item :label="$t('cluster.detail.tool.storage_class')" prop="vars.global_storageClass" :rules="requiredRules">
              <el-select style="width: 100%" filterable v-model="toolForm.vars['global_storageClass']" clearable>
                <el-option v-for="item of storages" :key="item" :value="item">{{item}}</el-option>
              </el-select>
            </el-form-item>
            <el-form-item :label="$t('cluster.detail.tool.storage_size')" prop="vars.postgresql_persistence_size" :rules="numberRules">
              <el-input-number :step="1" step-strictly style="width: 100%" v-model="toolForm.vars['postgresql_persistence_size']" clearable></el-input-number>
            </el-form-item>
            <el-form-item :label="$t('cluster.detail.tag.node')">
              <el-select style="width: 100%" filterable v-model="toolForm.vars['nodeSelector']" clearable>
                <el-option v-for="item of nodes" :key="item" :value="item">{{item}}</el-option>
              </el-select>
            </el-form-item>
          </div>
        </div>
      </el-form>
      <div slot="footer" class="dialog-footer">
        <el-button @click="dialogEnableVisible = false">{{$t('commons.button.cancel')}}</el-button>
        <el-button type="primary" @click="enable()" v-preventReClick>{{$t('commons.button.ok')}}</el-button>
      </div>
    </el-dialog>

    <el-dialog :title="$t('cluster.detail.tool.err_title')" width="620px" :visible.sync="dialogErrorVisible" append-to-body>
      <pre class="ko-log-block">{{ conditions | errorFormat }}</pre>
      <div slot="footer" class="dialog-footer">
        <el-button v-if="toolForm.status == 'Failed'" type="danger" plain @click="disable(toolForm, 'Failed')" v-preventReClick>{{$t('commons.button.disable')}}</el-button>
        <el-button @click="dialogErrorVisible = false">{{$t('commons.button.close')}}</el-button>
      </div>
    </el-dialog>

    <el-dialog :title="$t('cluster.detail.tool.info_title')" width="440px" :visible.sync="dialogDisableVisible" append-to-body>
      <el-alert :title="$t('cluster.detail.tool.disable_show_msg')" type="warning" show-icon :closable="false" />
      <div slot="footer" class="dialog-footer">
        <el-button @click="dialogDisableVisible = false">{{$t('commons.button.cancel')}}</el-button>
        <el-button type="danger" @click="disable(toolForm, 'Running')">{{$t('commons.button.ok')}}</el-button>
      </div>
    </el-dialog>

    <el-dialog :title="$t('cluster.detail.tool.upgrade_title')" width="440px" :visible.sync="dialogUpgradeVisible" append-to-body>
      <div class="upgrade-preview">
        <span class="upgrade-preview__name">{{toolForm.name}}</span>
        <span class="ko-code-inline">{{toolForm.version}}</span>
        <i class="el-icon-right upgrade-preview__arrow" aria-hidden="true"></i>
        <el-tag size="small" type="success">{{toolForm.higher_version}}</el-tag>
      </div>
      <div slot="footer" class="dialog-footer">
        <el-button @click="dialogUpgradeVisible = false">{{$t('commons.button.cancel')}}</el-button>
        <el-button type="primary" @click="upgrade(toolForm)" v-preventReClick>{{$t('commons.button.ok')}}</el-button>
      </div>
    </el-dialog>
  </div>
</template>

<script>
import { listTool, enableTool, disableTool, getFlex, enableFlex, disableFlex, upgradeTool, getNodePort, syncTool } from "@/api/cluster/tool"
import { listNamespace, listNode, listStorageClass } from "@/api/cluster/cluster"
import { getClusterByName, getSecret } from "@/api/cluster"
import { changeUnderLineToPoint } from "@/utils/format_conversion"
import Rule from "@/utils/rules"

export default {
  name: "ClusterTool",
  data() {
    return {
      loading: false,
      clusterName: "",
      currentCluster: {
        name: "",
        spec: {
          architectures: "",
        },
      },
      tools: [],
      dialogEnableVisible: false,
      dialogErrorVisible: false,
      dialogDisableVisible: false,
      dialogUpgradeVisible: false,
      conditions: "",
      isPasswordValid: true,
      isReplicasValid: true,
      toolForm: {
        name: "",
        version: "",
        describe: "",
        status: "",
        message: "",
        logo: "",
        url: "",
        frame: false,
        vars: {},
        higher_version: "",
      },
      numberRules: [Rule.NumberRule],
      requiredRules: [Rule.RequiredRule],
      passwordRules: [Rule.PasswordRule],
      namespaces: [],
      nodes: [],
      nodeNum: 0,
      storages: [],
      syncStatus: false,
      flexStatus: null,
      timer: null,
    }
  },
  methods: {
    search() {
      getClusterByName(this.clusterName).then((data) => {
        this.currentCluster = data
        this.getFlexIp()
      })
      this.loadTool()
    },
    loadTool() {
      this.loading = true
      listTool(this.clusterName)
        .then((data) => {
          const currentLanguage = this.$store.getters.language || "zh-CN"
          this.loading = false
          this.tools = data
          for (const to of this.tools) {
            if (currentLanguage == "en-US") {
              to.describeInfo = to.describe.split("|")[1]
            } else {
              to.describeInfo = to.describe.split("|")[0]
            }
          }
        })
        .catch(() => {
          this.loading = false
        })
    },
    openFrame(item) {
      if (item.proxyType === "nodeport") {
        getNodePort(this.clusterName, item.name).then((endPoint) => {
          window.open(endPoint, "_blank")
        })
      } else {
        getSecret(this.clusterName).then((data) => {
          localStorage.setItem("kubeapps_auth_token_oidc", "false")
          localStorage.setItem("kubeapps_auth_token", data.kubernetesToken)
          window.open("" + item.url.replace("{cluster_name}", this.clusterName), "_blank")
        })
      }
    },
    onEnable(item) {
      this.conditions = ""
      switch (item.name) {
        case "logging":
          for (const tool of this.tools) {
            if (tool.name === "loki") {
              this.conditions = tool.status === "Waiting" ? "" : this.$t("cluster.detail.tool.log_err_msg")
              break
            }
          }
          break
        case "loki":
          if (this.currentCluster.architectures === "amd64") {
            for (const tool of this.tools) {
              if (tool.name === "logging") {
                this.conditions = tool.status === "Waiting" ? "" : this.$t("cluster.detail.tool.log_err_msg")
                break
              }
            }
          }
          break
        case "grafana":
          for (const tool of this.tools) {
            if (tool.name === "prometheus") {
              this.conditions = tool.status === "Running" ? "" : this.$t("cluster.detail.tool.grafana_err_msg")
              break
            }
          }
          break
      }
      this.toolForm = item
      if (this.conditions === "") {
        this.listNamespaces()
        this.listStorages()
        this.setDefaultVars(item)
        this.isPasswordValid = true
        this.isReplicasValid = true
        this.dialogEnableVisible = true
      } else {
        this.dialogErrorVisible = true
      }
    },
    enable() {
      this.$refs["toolForm"].validate((valid) => {
        if (valid && this.isPasswordValid && this.isReplicasValid) {
          changeUnderLineToPoint(this.toolForm.vars)
          enableTool(this.clusterName, this.toolForm).then(() => {
            this.dialogEnableVisible = false
            this.search()
          })
        } else {
          return false
        }
      })
    },
    enableFlexIp() {
      enableFlex(this.clusterName).then(() => {
        this.search()
        this.$message({ type: "success", message: this.$t("commons.msg.op_success") })
      })
    },
    disableFlexIp() {
      disableFlex(this.clusterName).then(() => {
        this.search()
        this.$message({ type: "success", message: this.$t("commons.msg.op_success") })
      })
    },
    getFlexIp() {
      getFlex(this.clusterName).then((res) => {
        this.flexStatus = res === this.currentCluster.specConf.kubeRouter ? "enable" : "disable"
      })
    },
    checkPassword() {
      if (this.toolForm.vars["adminPassword"] && this.toolForm.vars["adminPasswordRe"]) {
        this.isPasswordValid = this.toolForm.vars["adminPassword"] == this.toolForm.vars["adminPasswordRe"]
      }
    },
    checkReplicas() {
      this.isReplicasValid = this.toolForm.vars["elasticsearch_replicas"] <= this.nodeNum
    },
    onErrorShow(item) {
      this.toolForm = item
      this.conditions = item.message
      this.dialogErrorVisible = true
    },
    onDisable(item) {
      this.toolForm = item
      this.dialogDisableVisible = true
    },
    disable(item, status) {
      if (status === "Running") {
        disableTool(this.clusterName, item).then(() => {
          this.dialogDisableVisible = false
          this.search()
        })
      } else {
        disableTool(this.clusterName, item).then(() => {
          this.dialogErrorVisible = false
          this.search()
        })
      }
    },
    onUpgrade(item) {
      this.toolForm = item
      this.dialogUpgradeVisible = true
    },
    upgrade(item) {
      upgradeTool(this.clusterName, item).then(() => {
        this.dialogUpgradeVisible = false
        this.search()
      })
    },
    listNamespaces() {
      listNamespace(this.clusterName).then((data) => {
        this.namespaces = []
        data.items.forEach((item) => {
          this.namespaces.push(item.metadata.name)
        })
      })
    },
    listNodes() {
      listNode(this.clusterName).then((data) => {
        this.nodes = []
        data.items.forEach((item) => {
          if (item.spec["unschedulable"] === undefined) {
            this.nodes.push(item.metadata.name)
          }
        })
        this.nodeNum = this.nodes.length
      })
    },
    listStorages() {
      listStorageClass(this.clusterName).then((data) => {
        this.storages = []
        data.items.forEach((item) => {
          this.storages.push(item.metadata.name)
        })
      })
    },
    syncToolStatus() {
      this.syncStatus = true
      syncTool(this.clusterName)
        .then((data) => {
          const currentLanguage = this.$store.getters.language || "zh-CN"
          this.tools = data
          for (const to of this.tools) {
            if (currentLanguage == "en-US") {
              to.describeInfo = to.describe.split("|")[1]
            } else {
              to.describeInfo = to.describe.split("|")[0]
            }
          }
          this.syncStatus = false
          this.$message({ type: "success", message: this.$t("commons.msg.op_success") })
        })
        .catch(() => {
          this.syncStatus = false
        })
    },
    polling() {
      this.timer = setInterval(() => {
        let flag = false
        const needPolling = ["Initializing", "Terminating", "Upgrading"]
        for (const item of this.tools) {
          if (needPolling.indexOf(item.status) !== -1) {
            flag = true
            break
          }
        }
        if (flag) {
          listTool(this.clusterName).then((data) => {
            const currentLanguage = this.$store.getters.language || "zh-CN"
            this.tools = data
            for (const to of this.tools) {
              if (currentLanguage == "en-US") {
                to.describeInfo = to.describe.split("|")[1]
              } else {
                to.describeInfo = to.describe.split("|")[0]
              }
            }
          })
        }
      }, 10000)
    },
    setDefaultVars(item) {
      switch (item.name) {
        case "prometheus":
          item.vars = {
            namespace: "kube-operator",
            server_retention: 10,
            server_persistentVolume_enabled: false,
            server_persistentVolume_size: 10,
            server_service_type: "NodePort",
            server_persistentVolume_storageClass: "",
          }
          break
        case "chartmuseum":
          item.vars = {
            namespace: "kube-operator",
            persistence_enabled: false,
            env_open_DISABLE_API: false,
            persistence_storageClass: "",
            service_type: "NodePort",
            persistence_size: 10,
          }
          break
        case "registry":
          item.vars = {
            namespace: "kube-operator",
            persistence_enabled: false,
            persistence_storageClass: "",
            service_type: "NodePort",
            persistence_size: 10,
          }
          break
        case "logging":
          item.vars = {
            namespace: "kube-operator",
            elasticsearch_esJavaOpts_item: 1,
            elasticsearch_replicas: 1,
            elasticsearch_persistence_enabled: false,
            elasticsearch_volumeClaimTemplate_resources_requests_storage: 10,
            elasticsearch_volumeClaimTemplate_storageClassName: "",
          }
          break
        case "loki":
          item.vars = {
            namespace: "kube-operator",
            loki_persistence_enabled: false,
            loki_persistence_size: 8,
            loki_persistence_storageClassName: "",
            promtail_dockerPath: this.currentCluster.specRuntime.dockerStorageDir,
          }
          break
        case "grafana":
          item.vars = {
            namespace: "kube-operator",
            persistence_enabled: false,
            persistence_size: 10,
            persistence_storageClassName: "",
            adminPassword: "",
            adminPasswordRe: "",
          }
          break
        case "kubeapps":
          item.vars = {
            namespace: "kube-operator",
            postgresql_persistence_enabled: false,
            postgresql_persistence_size: 10,
            global_storageClass: "",
          }
          break
        case "gatekeeper":
          item.vars = {
            namespace: "kube-operator",
          }
          break
      }
    },
  },
  created() {
    this.clusterName = this.$route.params.name
    this.search()
    this.polling()
    this.listNodes()
  },
  destroyed() {
    clearInterval(this.timer)
    this.timer = null
  },
}
</script>

<style lang="scss" scoped>
.tool-toolbar {
  margin-bottom: 16px;
}

.tool-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(300px, 1fr));
  gap: 16px;
  min-height: 180px;
}

.tool-card {
  display: flex;
  flex-direction: column;
  background-color: var(--ko-surface);
  border: 1px solid var(--ko-border);
  border-radius: var(--ko-radius-lg);
  padding: 16px;
  box-shadow: var(--ko-shadow-xs);
  transition: border-color 0.15s ease, box-shadow 0.15s ease;

  &:hover {
    border-color: var(--ko-border-strong);
    box-shadow: var(--ko-shadow-sm);
  }
}

.tool-card__header {
  display: flex;
  align-items: flex-start;
  justify-content: space-between;
  gap: 12px;
}

.tool-card__identity {
  display: flex;
  align-items: center;
  gap: 12px;
  min-width: 0;
}

.tool-card__logo {
  width: 44px;
  height: 44px;
  border-radius: var(--ko-radius-md);
  background-color: var(--ko-surface-subtle);
  border: 1px solid var(--ko-border);
  display: flex;
  align-items: center;
  justify-content: center;
  flex-shrink: 0;
  padding: 6px;

  img {
    width: 100%;
    height: 100%;
    object-fit: contain;
  }
}

.tool-card__title-group {
  display: flex;
  flex-direction: column;
  align-items: flex-start;
  gap: 4px;
  min-width: 0;
}

.tool-card__name {
  font-size: 15px;
  font-weight: 600;
  color: var(--ko-ink-1);
  line-height: 1.3;
  text-transform: capitalize;
}

.tool-card__desc {
  flex: 1;
  margin: 12px 0 16px;
  font-size: 13px;
  line-height: 1.55;
  color: var(--ko-ink-3);
}

.tool-card__footer {
  display: flex;
  align-items: center;
  justify-content: flex-end;
  flex-wrap: wrap;
  gap: 8px;
  padding-top: 12px;
  border-top: 1px solid var(--ko-border);

  .el-button + .el-button {
    margin-left: 0;
  }
}

.tool-card__busy {
  font-size: 12px;
  color: var(--ko-ink-3);
}

.upgrade-preview {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 10px;
  padding: 16px;
  background-color: var(--ko-surface-subtle);
  border: 1px solid var(--ko-border);
  border-radius: var(--ko-radius-md);

  .upgrade-preview__name {
    font-weight: 600;
    color: var(--ko-ink-1);
    text-transform: capitalize;
  }

  .upgrade-preview__arrow {
    color: var(--ko-ink-3);
  }
}
</style>
