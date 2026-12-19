<template>
  <layout-content :header="$t('commons.button.upgrade')" :back-to="{ name: 'ClusterList' }">
    <el-row>
      <el-col :span="2"><br /></el-col>
      <el-col :span="18">
        <div class="grid-content bg-purple-light">
          <el-alert
            v-if="isDockerRuntime"
            :type="preflightResult && preflightResult.needRuntimeMigrate ? 'error' : 'warning'"
            :closable="false"
            show-icon
            style="margin-bottom: 18px"
          >
            <template slot="title">
              {{ $t("cluster.upgrade.docker_runtime_notice_title") }}
            </template>
            <div style="margin-top: 4px">
              <span>{{ $t("cluster.upgrade.docker_runtime_notice_desc") }}</span>
              <el-button
                size="mini"
                type="warning"
                style="margin-left: 12px"
                @click="openMigrateDialog"
              >
                {{ $t("cluster.upgrade.migrate_to_containerd") }}
              </el-button>
            </div>
          </el-alert>

          <el-form :model="form" ref="form" :rules="rules" label-width="150px">
            <el-form-item :label="$t('cluster.upgrade.current_version')">
              <el-tag size="medium">{{ currentCluster.version || "-" }}</el-tag>
              <el-tag size="medium" type="info" style="margin-left: 8px" v-if="currentCluster.specRuntime && currentCluster.specRuntime.runtimeType">
                {{ $t("cluster.creation.runtime_type") }}: {{ currentCluster.specRuntime.runtimeType }}
              </el-tag>
            </el-form-item>

            <el-form-item :label="$t('cluster.version')" prop="version">
              <el-select style="width: 100%" @change="changeUpgradeVersions" v-model="form.version" clearable>
                <el-option v-for="item of upgradeVersions" :key="item" :value="item">{{ item }}</el-option>
              </el-select>
              <div v-if="upgradeVersions.length === 0">
                <span class="input-help">{{ $t("cluster.upgrade.upgrade_help") }}</span>
              </div>
              <div v-else>
                <span class="input-help">{{ $t("cluster.upgrade.minor_step_help") }}</span>
              </div>
            </el-form-item>

            <el-form-item v-if="newManifest.coreVars.length !== 0 && oldManifest.coreVars.length !== 0">
              <table style="width: 100%;" class="myTable">
                <tr>
                  <td style="width: 40%">{{ $t("commons.table.name") }}</td>
                  <td style="width: 30%">{{ $t("cluster.upgrade.current_version") }}</td>
                  <td style="width: 30%">{{ $t("cluster.upgrade.upgrade_version") }}</td>
                </tr>
                <tr>
                  <td style="width: 40%">Kubernetes</td>
                  <td style="width: 30%">{{ getVersion("kubernetes", oldManifest.coreVars) }}</td>
                  <td style="width: 30%">{{ getVersion("kubernetes", newManifest.coreVars) }}</td>
                </tr>
                <tr v-if="getVersion('etcd', oldManifest.coreVars) !== getVersion('etcd', newManifest.coreVars)">
                  <td style="width: 40%">ETCD</td>
                  <td style="width: 30%">{{ getVersion("etcd", oldManifest.coreVars) }}</td>
                  <td style="width: 30%">{{ getVersion("etcd", newManifest.coreVars) }}</td>
                </tr>
                <tr v-if="isDockerRuntime && getVersion('docker', oldManifest.coreVars) !== getVersion('docker', newManifest.coreVars)">
                  <td style="width: 40%">Docker</td>
                  <td style="width: 30%">{{ getVersion("docker", oldManifest.coreVars) }}</td>
                  <td style="width: 30%">{{ getVersion("docker", newManifest.coreVars) || $t("cluster.upgrade.dockershim_removed") }}</td>
                </tr>
                <tr v-if="!isDockerRuntime && getVersion('containerd', oldManifest.coreVars) !== getVersion('containerd', newManifest.coreVars)">
                  <td style="width: 40%">Containerd</td>
                  <td style="width: 30%">{{ getVersion("containerd", oldManifest.coreVars) }}</td>
                  <td style="width: 30%">{{ getVersion("containerd", newManifest.coreVars) }}</td>
                </tr>
              </table>
            </el-form-item>

            <el-form-item :label="$t('cluster.upgrade.strategy')">
              <el-radio-group v-model="form.strategy">
                <el-radio label="rolling">{{ $t("cluster.upgrade.strategy_rolling") }}</el-radio>
                <el-radio label="legacy">{{ $t("cluster.upgrade.strategy_legacy") }}</el-radio>
              </el-radio-group>
              <div>
                <span class="input-help">{{ $t("cluster.upgrade.strategy_help") }}</span>
              </div>
            </el-form-item>

            <template v-if="form.strategy === 'rolling'">
              <el-form-item :label="$t('cluster.upgrade.max_unavailable')">
                <el-input-number v-model="form.maxUnavailable" :min="1" :max="10" size="small" />
                <div class="input-help">{{ $t("cluster.upgrade.max_unavailable_help") }}</div>
              </el-form-item>

              <el-form-item :label="$t('cluster.upgrade.drain_timeout')">
                <el-input-number v-model="form.drainTimeoutSeconds" :min="30" :max="3600" :step="30" size="small" />
                <span style="margin-left: 8px">s</span>
              </el-form-item>

              <el-form-item :label="$t('cluster.upgrade.drain_options')">
                <el-checkbox v-model="form.ignoreDaemonSets">{{ $t("cluster.upgrade.ignore_daemonsets") }}</el-checkbox>
                <el-checkbox v-model="form.deleteEmptyDirData">{{ $t("cluster.upgrade.delete_emptydir") }}</el-checkbox>
                <el-checkbox v-model="form.forceDrain">{{ $t("cluster.upgrade.force_drain") }}</el-checkbox>
              </el-form-item>
            </template>

            <el-form-item :label="$t('cluster.upgrade.preflight')" v-if="form.version">
              <div style="margin-bottom: 10px">
                <el-button size="small" :loading="preflightLoading" @click="runPreflight">
                  {{ $t("cluster.upgrade.run_preflight") }}
                </el-button>
                <el-tag
                  v-if="preflightResult"
                  :type="preflightResult.canUpgrade ? 'success' : 'danger'"
                  size="small"
                  style="margin-left: 10px"
                >
                  {{ preflightResult.canUpgrade ? $t("cluster.upgrade.preflight_pass") : $t("cluster.upgrade.preflight_blocked") }}
                </el-tag>
              </div>
              <el-table
                v-if="preflightResult && preflightResult.items && preflightResult.items.length > 0"
                :data="preflightResult.items"
                border
                size="mini"
                style="width: 100%"
                v-loading="preflightLoading"
              >
                <el-table-column prop="name" :label="$t('commons.table.name')" width="180" />
                <el-table-column prop="level" :label="$t('commons.table.status')" width="95">
                  <template v-slot:default="{ row }">
                    <el-tag :type="preflightTagType(row.level)" size="mini">{{ row.level }}</el-tag>
                  </template>
                </el-table-column>
                <el-table-column prop="message" :label="$t('cluster.health_check.message')" />
              </el-table>
            </el-form-item>

            <el-form-item style="float: right">
              <el-button @click="onCancel()">{{ $t("commons.button.cancel") }}</el-button>
              <el-button
                type="primary"
                :loading="loadding"
                :disabled="isSubmitDisabled"
                @click="onSubmit"
                v-preventReClick
              >
                {{ $t("commons.button.ok") }}
              </el-button>
            </el-form-item>
          </el-form>
        </div>
      </el-col>
    </el-row>

    <el-dialog
      :title="$t('cluster.upgrade.migrate_to_containerd')"
      :visible.sync="migrateDialogVisible"
      width="520px"
      :close-on-click-modal="false"
    >
      <el-alert
        type="warning"
        :closable="false"
        show-icon
        style="margin-bottom: 16px"
        :title="$t('cluster.upgrade.migrate_dialog_help')"
      />
      <el-form :model="migrateForm" label-width="150px" size="small">
        <el-form-item :label="$t('cluster.upgrade.containerd_version')">
          <el-input
            v-model="migrateForm.containerdVersion"
            :placeholder="$t('cluster.upgrade.containerd_version_placeholder')"
            clearable
          />
        </el-form-item>
        <el-form-item :label="$t('cluster.upgrade.max_unavailable')">
          <el-input-number v-model="migrateForm.maxUnavailable" :min="1" :max="10" />
        </el-form-item>
        <el-form-item :label="$t('cluster.upgrade.drain_timeout')">
          <el-input-number v-model="migrateForm.drainTimeoutSeconds" :min="30" :max="3600" :step="30" />
          <span style="margin-left: 8px">s</span>
        </el-form-item>
        <el-form-item :label="$t('cluster.upgrade.drain_options')">
          <el-checkbox v-model="migrateForm.ignoreDaemonSets">{{ $t("cluster.upgrade.ignore_daemonsets") }}</el-checkbox>
          <el-checkbox v-model="migrateForm.deleteEmptyDirData">{{ $t("cluster.upgrade.delete_emptydir") }}</el-checkbox>
          <el-checkbox v-model="migrateForm.forceDrain">{{ $t("cluster.upgrade.force_drain") }}</el-checkbox>
        </el-form-item>
      </el-form>
      <div slot="footer" class="dialog-footer">
        <el-button size="small" @click="migrateDialogVisible = false">{{ $t("commons.button.cancel") }}</el-button>
        <el-button size="small" type="primary" :loading="migrateLoading" @click="submitRuntimeMigrate" v-preventReClick>
          {{ $t("commons.button.ok") }}
        </el-button>
      </div>
    </el-dialog>
  </layout-content>
</template>

<script>
import LayoutContent from "@/components/layout/LayoutContent"
import { upgradeCluster, preflightClusterUpgrade, migrateClusterRuntime, getClusterByName } from "@/api/cluster"
import { manifestGroup } from "@/api/manifest"
import Rule from "@/utils/rules"

function parseKoVersion(raw) {
  if (!raw) return null
  const parts = String(raw).trim().split("-ko")
  const ko = parts.length > 1 ? Number(parts[1]) || 0 : 0
  const ver = parts[0].replace(/^v/i, "").split(".")
  if (ver.length < 3) return null
  const major = Number(ver[0])
  const minor = Number(ver[1])
  const patch = Number(ver[2])
  if (Number.isNaN(major) || Number.isNaN(minor) || Number.isNaN(patch)) return null
  return { major, minor, patch, ko }
}

function compareParsedVersion(a, b) {
  if (a.major !== b.major) return a.major - b.major
  if (a.minor !== b.minor) return a.minor - b.minor
  if (a.patch !== b.patch) return a.patch - b.patch
  return a.ko - b.ko
}

export default {
  name: "ClusterUpgrade",
  props: ["name"],
  components: { LayoutContent },
  data() {
    return {
      loadding: false,
      preflightLoading: false,
      preflightResult: null,
      currentCluster: {
        specRuntime: {},
      },
      form: {
        clusterName: "",
        version: "",
        strategy: "rolling",
        maxUnavailable: 1,
        drainTimeoutSeconds: 300,
        ignoreDaemonSets: true,
        deleteEmptyDirData: true,
        forceDrain: false,
      },
      rules: {
        version: [Rule.RequiredRule],
      },
      oldManifest: {
        coreVars: [],
      },
      newManifest: {
        coreVars: [],
      },
      upgradeVersions: [],
      manifestList: [],
      migrateDialogVisible: false,
      migrateLoading: false,
      migrateForm: {
        containerdVersion: "",
        maxUnavailable: 1,
        drainTimeoutSeconds: 300,
        ignoreDaemonSets: true,
        deleteEmptyDirData: true,
        forceDrain: false,
      },
    }
  },
  computed: {
    isDockerRuntime() {
      return Boolean(this.currentCluster && this.currentCluster.specRuntime && this.currentCluster.specRuntime.runtimeType === "docker")
    },
    isSubmitDisabled() {
      if (this.preflightLoading) {
        return true
      }
      if (this.preflightResult && !this.preflightResult.canUpgrade) {
        return true
      }
      return false
    },
  },
  methods: {
    preflightTagType(level) {
      if (level === "PASS") return "success"
      if (level === "WARN") return "warning"
      if (level === "ERROR") return "danger"
      return "info"
    },
    onSubmit() {
      this.$refs["form"].validate((valid) => {
        if (valid) {
          this.loadding = true
          upgradeCluster(this.form.clusterName, this.form.version, {
            strategy: this.form.strategy,
            maxUnavailable: this.form.maxUnavailable,
            drainTimeoutSeconds: this.form.drainTimeoutSeconds,
            ignoreDaemonSets: this.form.ignoreDaemonSets,
            deleteEmptyDirData: this.form.deleteEmptyDirData,
            forceDrain: this.form.forceDrain,
          })
            .then(() => {
              this.loadding = false
              this.$message({ type: "success", message: this.$t("commons.msg.upgrade_start_success") })
              this.$router.push({ name: "ClusterList" })
            })
            .catch(() => {
              this.loadding = false
            })
        }
      })
    },
    runPreflight() {
      if (!this.form.clusterName || !this.form.version) {
        return
      }
      this.preflightLoading = true
      preflightClusterUpgrade({
        clusterName: this.form.clusterName,
        version: this.form.version,
        strategy: this.form.strategy,
      })
        .then((res) => {
          this.preflightResult = res
          this.preflightLoading = false
        })
        .catch(() => {
          this.preflightLoading = false
        })
    },
    openMigrateDialog() {
      const targetContainerd = this.getVersion("containerd", this.newManifest.coreVars) || this.getVersion("containerd", this.oldManifest.coreVars) || ""
      this.migrateForm = {
        containerdVersion: targetContainerd,
        maxUnavailable: this.form.maxUnavailable || 1,
        drainTimeoutSeconds: this.form.drainTimeoutSeconds || 300,
        ignoreDaemonSets: this.form.ignoreDaemonSets,
        deleteEmptyDirData: this.form.deleteEmptyDirData,
        forceDrain: this.form.forceDrain,
      }
      this.migrateDialogVisible = true
    },
    submitRuntimeMigrate() {
      this.migrateLoading = true
      migrateClusterRuntime({
        clusterName: this.form.clusterName,
        targetRuntime: "containerd",
        containerdVersion: this.migrateForm.containerdVersion,
        maxUnavailable: this.migrateForm.maxUnavailable,
        drainTimeoutSeconds: this.migrateForm.drainTimeoutSeconds,
        ignoreDaemonSets: this.migrateForm.ignoreDaemonSets,
        deleteEmptyDirData: this.migrateForm.deleteEmptyDirData,
        forceDrain: this.migrateForm.forceDrain,
      })
        .then(() => {
          this.migrateLoading = false
          this.migrateDialogVisible = false
          this.$message({ type: "success", message: this.$t("commons.msg.runtime_migrate_start_success") })
          this.$router.push({ name: "ClusterList" })
        })
        .catch(() => {
          this.migrateLoading = false
        })
    },
    loadInfo(clusterName) {
      getClusterByName(clusterName).then((data) => {
        this.currentCluster = data
        this.form.clusterName = data.name
        const currentParsed = parseKoVersion(data.version)
        this.upgradeVersions = []
        this.manifestList = []
        manifestGroup().then((res) => {
          for (const group of res) {
            group.clusterManifests.forEach((item) => {
              this.manifestList.push(item)
            })
          }
          const matched = []
          for (const manifest of this.manifestList) {
            if (manifest.name === this.currentCluster.version) {
              this.oldManifest = manifest
            }
            if (!manifest.isActive || !currentParsed) {
              continue
            }
            const candidate = parseKoVersion(manifest.name)
            if (!candidate || candidate.major !== currentParsed.major) {
              continue
            }
            // Allow same-minor newer patch/ko OR next-minor (+1) sequential upgrade
            const sameMinorNewer = candidate.minor === currentParsed.minor && compareParsedVersion(candidate, currentParsed) > 0
            const nextMinor = candidate.minor === currentParsed.minor + 1
            if (sameMinorNewer || nextMinor) {
              matched.push({ name: manifest.name, parsed: candidate })
            }
          }
          matched.sort((a, b) => compareParsedVersion(a.parsed, b.parsed))
          this.upgradeVersions = matched.map((item) => item.name)
        })
      })
    },
    changeUpgradeVersions() {
      this.newManifest = { coreVars: [] }
      this.preflightResult = null
      for (const m of this.manifestList) {
        if (m.name === this.currentCluster.version || m.name.indexOf(this.currentCluster.version) !== -1) {
          this.oldManifest = m
        }
        if (m.name === this.form.version) {
          this.newManifest = m
        }
      }
      if (this.form.version) {
        this.runPreflight()
      }
    },
    getVersion(component, ns) {
      if (!ns) return ""
      for (const n of ns) {
        if (n.name === component) {
          return n.version
        }
      }
      return ""
    },
    onCancel() {
      this.$router.push({ name: "ClusterList" })
    },
  },
  created() {
    this.loadInfo(this.$route.params.name)
  },
}
</script>

<style scoped>
</style>
