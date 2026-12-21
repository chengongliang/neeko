<template>
  <div class="cluster-overview">
    <div class="overview-grid">
      <!-- Basic Info -->
      <el-card shadow="never" class="overview-card">
        <div slot="header" class="card-head">
          <span>{{ $t('cluster.detail.overview.base_info') }}</span>
          <el-button icon="el-icon-info" type="text" size="mini" @click="onOpenDetail">
            {{ $t('commons.button.more_info') }}
          </el-button>
        </div>
        <dl class="kv-list">
          <div class="kv-row">
            <dt>{{ $t('cluster.creation.name') }}</dt>
            <dd class="ko-mono">{{ currentCluster.name || '-' }}</dd>
          </div>
          <div class="kv-row">
            <dt>{{ $t('cluster.version') }}</dt>
            <dd class="ko-mono">{{ currentCluster.version || '-' }}</dd>
          </div>
          <div class="kv-row">
            <dt>{{ $t('cluster.creation.arch') }}</dt>
            <dd class="ko-mono">{{ currentCluster.architectures || '-' }}</dd>
          </div>
          <div class="kv-row">
            <dt>{{ $t('cluster.creation.network_type') }}</dt>
            <dd>{{ currentCluster.specNetwork.networkType || '-' }}</dd>
          </div>
          <template v-if="currentCluster.source === 'local'">
            <div class="kv-row">
              <dt>{{ $t('cluster.creation.flannel_backend') }}</dt>
              <dd>{{ networkBackendLabel }}</dd>
            </div>
            <div class="kv-row">
              <dt>{{ $t('cluster.creation.proxy_mode') }}</dt>
              <dd class="ko-mono">{{ currentCluster.specConf.kubeProxyMode || '-' }}</dd>
            </div>
          </template>
          <div class="kv-row">
            <dt>{{ $t('cluster.creation.runtime_type') }}</dt>
            <dd class="ko-mono">{{ currentCluster.specRuntime.runtimeType || '-' }}</dd>
          </div>
          <div class="kv-row">
            <dt>{{ $t('cluster.detail.overview.source') }}</dt>
            <dd>{{ currentCluster.source || '-' }}</dd>
          </div>
        </dl>
      </el-card>

      <!-- Capacity Info -->
      <el-card shadow="never" class="overview-card overview-card--wide">
        <div slot="header" class="card-head">
          <span>{{ $t('cluster.detail.overview.capacity_info') }}</span>
        </div>
        <div class="capacity-grid">
          <div class="gauge-item">
            <el-progress
              :stroke-width="11"
              type="circle"
              :width="108"
              :color="gaugeColor(cpuUsagePercent)"
              :percentage="safePercent(cpuUsagePercent)"
            ></el-progress>
            <div class="gauge-item__title">{{ $t('cluster.detail.overview.cpu') }}</div>
            <div class="gauge-item__meta ko-mono">{{ cpuUsage.toFixed(2) }} / {{ cpuTotal.toFixed(2) }} Core</div>
          </div>

          <div class="gauge-item">
            <el-progress
              :stroke-width="11"
              type="circle"
              :width="108"
              :color="gaugeColor(memUsagePercent)"
              :percentage="safePercent(memUsagePercent)"
            ></el-progress>
            <div class="gauge-item__title">{{ $t('cluster.detail.overview.memory') }}</div>
            <div class="gauge-item__meta ko-mono">{{ (memUsage / 1048576).toFixed(2) }} / {{ (memTotal / 1048576).toFixed(2) }} GiB</div>
          </div>

          <div class="gauge-item">
            <el-progress
              :stroke-width="11"
              type="circle"
              :width="108"
              :color="gaugeColor(podUsagePercent)"
              :percentage="safePercent(podUsagePercent)"
            ></el-progress>
            <div class="gauge-item__title">{{ $t('cluster.detail.overview.docker') }}</div>
            <div class="gauge-item__meta ko-mono">{{ podLength }} / {{ podLimit }}</div>
          </div>
        </div>
      </el-card>

      <!-- Resource Counts -->
      <el-card shadow="never" class="overview-card">
        <div slot="header" class="card-head">
          <span>{{ $t('cluster.detail.overview.statistical_info') }}</span>
        </div>
        <div class="stat-list">
          <div class="stat-row">
            <span class="stat-row__label">Nodes</span>
            <span class="stat-row__value ko-mono">{{ overViewData.nodes }}</span>
          </div>
          <div class="stat-row">
            <span class="stat-row__label">Namespaces</span>
            <span class="stat-row__value ko-mono">{{ overViewData.namespaces }}</span>
          </div>
          <div class="stat-row">
            <span class="stat-row__label">Deployments</span>
            <span class="stat-row__value ko-mono">{{ overViewData.deployments }}</span>
          </div>
          <div class="stat-row">
            <span class="stat-row__label">Pods</span>
            <span class="stat-row__value ko-mono">{{ overViewData.pods }}</span>
          </div>
          <div class="stat-row">
            <span class="stat-row__label">Containers</span>
            <span class="stat-row__value ko-mono">{{ overViewData.containers }}</span>
          </div>
        </div>
      </el-card>
    </div>

    <div v-if="dialogDetailVisible">
      <ko-detail :clusterDetailInfo="currentCluster" @changeVisble="changeVisble" :visible="dialogDetailVisible" />
    </div>

    <!-- WebKubectl Terminal Card -->
    <el-card shadow="never" class="terminal-card" v-loading="loading_xterm">
      <div slot="header" class="card-head">
        <span class="ko-mono">WebKubectl</span>
        <div class="card-head__actions">
          <el-button
            v-if="currentCluster.source !== 'external'"
            size="small"
            icon="el-icon-document"
            @click="downloadKubeConfig()"
          >
            {{ $t('cluster.detail.overview.download_kube_config') }}
          </el-button>
          <el-button
            v-if="!opened"
            size="small"
            type="primary"
            icon="el-icon-s-platform"
            @click="onOpen()"
          >
            {{ $t('cluster.detail.overview.connect') }}
          </el-button>
          <el-tooltip v-if="opened" effect="dark" :content="$t('cluster.detail.overview.open_in_new_windows')" placement="bottom">
            <el-button
              size="small"
              :aria-label="$t('cluster.detail.overview.open_in_new_windows')"
              @click="newWindow()"
            >
              <svg class="icon" aria-hidden="true">
                <use xlink:href="#iconchuangkou"></use>
              </svg>
            </el-button>
          </el-tooltip>
        </div>
      </div>

      <div v-if="opened">
        <iframe ref="iframe" class="terminal-frame" :src="url"></iframe>
      </div>
      <div v-else class="terminal-placeholder">
        <i class="el-icon-monitor" aria-hidden="true"></i>
        <span>{{ $t('cluster.detail.overview.connect') }}</span>
      </div>
    </el-card>
  </div>
</template>

<script>
import { listResource, getMetric, getClusterToken } from "@/api/cluster/cluster"
import { getClusterByName } from "@/api/cluster"
import KoDetail from "./ko-detail.vue"

export default {
  name: "ClusterOverview",
  components: { KoDetail },
  data() {
    return {
      loading_xterm: false,
      dialogDetailVisible: false,
      clusterName: "",
      currentCluster: {
        name: "",
        version: "",
        architectures: "",
        specConf: {},
        specNetwork: {
          networkType: "",
          kubeProxyMode: "",
          runtimeType: "",
          flannelBackend: "",
          calicoIpv4PoolIpip: "",
        },
        specRuntime: {
          runtimeType: "",
        },
        source: "",
      },
      overViewData: {
        deployments: 0,
        nodes: 0,
        namespaces: 0,
        pods: 0,
        containers: 0,
      },
      cpuTotal: 0,
      cpuUsage: 0,
      cpuUsagePercent: 0,
      memTotal: 0,
      memUsage: 0,
      memUsagePercent: 0,
      podLength: 0,
      podLimit: 0,
      podUsagePercent: 0,
      opened: false,
      url: "",
    }
  },
  computed: {
    networkBackendLabel() {
      const net = this.currentCluster.specNetwork || {}
      if (net.networkType === "flannel") return net.flannelBackend || "-"
      if (net.networkType === "calico") {
        if (net.calicoIpv4PoolIpip === "off") return "bgp"
        if (net.calicoIpv4PoolIpip === "Always") return "ipip"
      }
      return "-"
    },
  },
  methods: {
    safePercent(val) {
      const n = Number(val)
      if (Number.isNaN(n) || !Number.isFinite(n)) return 0
      return Math.max(0, Math.min(100, Math.round(n)))
    },
    gaugeColor(pct) {
      const n = this.safePercent(pct)
      if (n >= 85) return "#DC2626"
      if (n >= 70) return "#D97706"
      return "#2563EB"
    },
    downloadKubeConfig() {
      window.open(`/api/v1/clusters/kubeconfig/${this.clusterName}`, "_blank")
    },
    search() {
      this.clusterName = this.$route.params.name
      getClusterByName(this.clusterName).then((data) => {
        this.currentCluster = data
      })
      this.loadDatas()
    },
    onOpen() {
      this.loading_xterm = true
      this.opened = true
      getClusterToken(this.clusterName).then((data) => {
        this.url = "/webkubectl/terminal/?token=" + data.token
        this.loading_xterm = false
      })
    },
    changeVisble(val) {
      this.dialogDetailVisible = val
    },
    onOpenDetail() {
      this.dialogDetailVisible = true
    },
    newWindow() {
      this.$refs.iframe.style.display = "none"
      this.opened = false
      getClusterToken(this.clusterName).then((data) => {
        this.url = `/webkubectl/terminal/?token=${data.token}`
        window.open(this.url, "_blank", "weight=300,height=200,alwaysRaised=yes,depended=yes")
      })
    },
    loadNodes() {
      let search = {
        kind: "nodelist",
        cluster: this.clusterName,
        continue: "",
        limit: 0,
        namespace: "",
        name: "",
      }
      listResource(search).then((data) => {
        this.nodes = data.items || []
        this.cpuTotal = 0
        this.memTotal = 0
        this.podLimit = 0
        for (const node of this.nodes) {
          this.cpuTotal = this.cpuTotal + Number(node.status.capacity.cpu)
          const mem = node.status.capacity.memory.replace("Ki", "")
          this.memTotal = this.memTotal + Number(mem)
          this.podLimit = this.podLimit + Number(node.status.capacity.pods)
        }
        this.podUsagePercent = this.podLimit ? Math.round((this.overViewData.pods / this.podLimit) * 100) : 0
        this.loadNodesUsages()
      })
    },
    loadDatas() {
      let search = {
        kind: "overviewdatas",
        cluster: this.clusterName,
        continue: "",
        limit: 0,
        namespace: "",
        name: "",
      }
      listResource(search).then((data) => {
        this.overViewData = data
        this.podLength = data.pods
        this.loadNodes()
      })
    },
    loadNodesUsages() {
      getMetric(this.clusterName).then((data) => {
        let metrics = data.items || []
        this.cpuUsage = 0
        this.memUsage = 0
        for (const me of metrics) {
          const c = me.usage.cpu.replace("n", "")
          this.cpuUsage = this.cpuUsage + Number(c)
          const m = me.usage.memory.replace("Ki", "")
          this.memUsage = this.memUsage + Number(m)
        }
        this.cpuUsage = this.cpuUsage / (1000 * 1000 * 1000)
        this.memUsagePercent = this.memTotal ? Math.round((this.memUsage / this.memTotal) * 100) : 0
        this.cpuUsagePercent = this.cpuTotal ? Math.round((this.cpuUsage / this.cpuTotal) * 100) : 0
      }).catch(() => {
        this.$message({
          type: "info",
          message: this.$t("commons.msg.metric_server_error")
        })
      })
    },
  },
  mounted() {
    this.search()
  },
}
</script>

<style lang="scss" scoped>
.overview-grid {
  display: grid;
  grid-template-columns: 1fr 1.8fr 0.95fr;
  gap: 16px;
}

.overview-card {
  height: 100%;
}

.card-head {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 12px;

  &__actions {
    display: flex;
    align-items: center;
    gap: 8px;
  }
}

.kv-list {
  margin: 0;
  display: flex;
  flex-direction: column;
  gap: 10px;
}

.kv-row {
  display: flex;
  align-items: baseline;
  justify-content: space-between;
  gap: 12px;
  font-size: 13px;
  padding-bottom: 8px;
  border-bottom: 1px solid #F1F5F9;

  &:last-child {
    padding-bottom: 0;
    border-bottom: none;
  }

  dt {
    color: var(--ko-ink-3);
    margin: 0;
    flex-shrink: 0;
  }

  dd {
    color: var(--ko-ink-1);
    font-weight: 500;
    margin: 0;
    text-align: right;
    overflow: hidden;
    text-overflow: ellipsis;
  }
}

.capacity-grid {
  display: grid;
  grid-template-columns: repeat(3, minmax(0, 1fr));
  gap: 16px;
  align-items: center;
  padding: 14px 0;
}

.gauge-item {
  display: flex;
  flex-direction: column;
  align-items: center;
  text-align: center;

  &__title {
    margin-top: 12px;
    font-size: 14px;
    font-weight: 600;
    color: var(--ko-ink-1);
  }

  &__meta {
    margin-top: 4px;
    font-size: 11.5px;
    color: var(--ko-ink-3);
    white-space: nowrap;
  }
}

.stat-list {
  display: flex;
  flex-direction: column;
  gap: 10px;
}

.stat-row {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 8px 12px;
  border-radius: var(--ko-radius-md);
  background-color: var(--ko-surface-subtle);
  border: 1px solid #F1F5F9;

  &__label {
    font-size: 13px;
    color: var(--ko-ink-2);
    font-weight: 500;
  }

  &__value {
    font-size: 16px;
    font-weight: 700;
    color: var(--ko-ink-1);
  }
}

.terminal-card {
  margin-top: 16px;
}

.terminal-frame {
  width: 100%;
  height: 512px;
  border: 1px solid var(--ko-border);
  border-radius: var(--ko-radius-md);
}

.terminal-placeholder {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 8px;
  padding: 28px 16px;
  border-radius: var(--ko-radius-md);
  background-color: var(--ko-surface-subtle);
  border: 1px dashed var(--ko-border-strong);
  color: var(--ko-ink-3);
  font-size: 13px;
}

@media only screen and (max-width: 1120px) {
  .overview-grid {
    grid-template-columns: 1fr;
  }
}
</style>
