<template>
  <layout-content :header="$t('commons.button.upgrade')" :back-to="{ name: 'ClusterList' }">
    <div class="upgrade-page">
      <!-- Cluster Context Summary Bar -->
      <div class="upgrade-summary">
        <div class="summary-item">
          <span class="summary-item__label">{{ $t("cluster.cluster") }}</span>
          <span class="summary-item__value ko-mono">{{ currentCluster.name || "-" }}</span>
        </div>
        <div class="summary-divider" aria-hidden="true"></div>
        <div class="summary-item">
          <span class="summary-item__label">{{ $t("cluster.upgrade.current_version") }}</span>
          <el-tag size="small" class="ko-mono">{{ currentCluster.version || "-" }}</el-tag>
        </div>
        <div class="summary-divider" aria-hidden="true"></div>
        <div class="summary-item" v-if="currentCluster.specRuntime && currentCluster.specRuntime.runtimeType">
          <span class="summary-item__label">{{ $t("cluster.creation.runtime_type") }}</span>
          <el-tag
            size="small"
            :type="isDockerRuntime ? 'warning' : 'info'"
            class="ko-mono"
          >
            {{ currentCluster.specRuntime.runtimeType }}
          </el-tag>
        </div>
        <div class="summary-divider" v-if="latestSupportedVersion" aria-hidden="true"></div>
        <div class="summary-item" v-if="latestSupportedVersion">
          <span class="summary-item__label">{{ $t("cluster.upgrade.roadmap_latest_tag") }}</span>
          <el-tag size="small" type="success" class="ko-mono">{{ latestSupportedVersion }}</el-tag>
        </div>
      </div>

      <!-- Critical Prerequisite / Compatibility Banners -->
      <el-alert
        v-if="isDockerRuntime"
        :type="preflightResult && preflightResult.needRuntimeMigrate ? 'error' : 'warning'"
        :closable="false"
        show-icon
        class="upgrade-banner"
      >
        <template slot="title">
          {{ $t("cluster.upgrade.docker_runtime_notice_title") }}
        </template>
        <div class="banner-body">
          <span>{{ $t("cluster.upgrade.docker_runtime_notice_desc") }}</span>
          <el-button
            size="mini"
            :type="preflightResult && preflightResult.needRuntimeMigrate ? 'danger' : 'warning'"
            @click="openMigrateDialog"
          >
            {{ $t("cluster.upgrade.migrate_to_containerd") }}
          </el-button>
        </div>
      </el-alert>

      <el-alert
        v-if="preflightResult && preflightResult.needCgroupV2"
        :type="form.allowCgroupV1 ? 'warning' : 'error'"
        :closable="false"
        show-icon
        class="upgrade-banner"
      >
        <template slot="title">
          {{ $t("cluster.upgrade.cgroup_v2_notice_title") }}
        </template>
        <div class="banner-body">
          <span>{{ $t("cluster.upgrade.cgroup_v2_notice_desc") }}</span>
        </div>
      </el-alert>

      <el-form :model="form" ref="form" :rules="rules" label-position="top" class="upgrade-form">
        <!-- Section 1: Version Selection & Component Diff -->
        <section class="upgrade-section">
          <div class="section-header">
            <h3 class="section-title">{{ $t("cluster.upgrade.upgrade_version") }}</h3>
          </div>

          <el-form-item :label="$t('cluster.version')" prop="version" class="version-select-item">
            <el-select
              style="width: 100%; max-width: 460px"
              @change="changeUpgradeVersions"
              v-model="form.version"
              :placeholder="$t('commons.validate.select')"
              clearable
            >
              <el-option v-for="item of upgradeVersions" :key="item" :value="item" :label="item">
                <span class="ko-mono">{{ item }}</span>
              </el-option>
            </el-select>
            <div class="input-help">
              {{ upgradeVersions.length === 0 ? $t("cluster.upgrade.upgrade_help") : $t("cluster.upgrade.minor_step_help") }}
            </div>
          </el-form-item>

          <div v-if="componentDiffRows.length > 0" class="diff-block">
            <div class="sub-label">{{ $t("cluster.upgrade.component_changes") }}</div>
            <table class="myTable diff-table">
              <thead>
                <tr>
                  <th style="width: 30%">{{ $t("commons.table.name") }}</th>
                  <th style="width: 35%">{{ $t("cluster.upgrade.current_version") }}</th>
                  <th style="width: 35%">{{ $t("cluster.upgrade.upgrade_version") }}</th>
                </tr>
              </thead>
              <tbody>
                <tr v-for="row in componentDiffRows" :key="row.name">
                  <td class="diff-comp-name">{{ row.name }}</td>
                  <td class="ko-mono diff-old">{{ row.from || "-" }}</td>
                  <td class="ko-mono diff-new" :class="{ 'is-removed': row.removed }">
                    <i class="el-icon-right diff-arrow" aria-hidden="true"></i>
                    <span>{{ row.to }}</span>
                  </td>
                </tr>
              </tbody>
            </table>
          </div>

          <!-- Upgrade Roadmap to Latest -->
          <div v-if="roadmapSteps.length > 0" class="roadmap-block">
            <div v-if="roadmapSteps.length === 1 && roadmapSteps[0].isCurrent" class="roadmap-latest">
              <span class="ko-status-pill is-success">
                <span class="ko-status-dot" aria-hidden="true"></span>
                <span>{{ $t("cluster.upgrade.roadmap_already_latest") }}</span>
              </span>
            </div>
            <el-collapse v-else v-model="roadmapCollapse" class="roadmap-collapse">
              <el-collapse-item name="roadmap">
                <template slot="title">
                  <div class="roadmap-title-row">
                    <span class="roadmap-title-row__name">{{ $t("cluster.upgrade.roadmap_title") }}</span>
                    <span class="roadmap-title-row__path ko-mono">
                      {{ currentCluster.version }} &rarr; {{ latestSupportedVersion }}
                    </span>
                    <el-tag size="mini" type="info">
                      {{ $t("cluster.upgrade.roadmap_steps_count", [roadmapSteps.length - 1]) }}
                    </el-tag>
                  </div>
                </template>
                <el-table :data="roadmapSteps" border size="mini" style="width: 100%">
                  <el-table-column :label="$t('cluster.version')" width="235">
                    <template v-slot:default="{ row }">
                      <div class="roadmap-ver-cell">
                        <span class="ko-mono">{{ row.version }}</span>
                        <el-tag v-if="row.isCurrent" size="mini">{{ $t("cluster.upgrade.roadmap_step_current") }}</el-tag>
                        <el-tag v-else-if="row.isNext" size="mini" type="success">{{ $t("cluster.upgrade.roadmap_step_next") }}</el-tag>
                        <el-button
                          v-if="row.isNext && row.isActive && upgradeVersions.includes(row.version) && form.version !== row.version"
                          type="text"
                          size="mini"
                          @click="selectRoadmapVersion(row.version)"
                        >
                          {{ $t("cluster.upgrade.select_this_version") }}
                        </el-button>
                      </div>
                    </template>
                  </el-table-column>
                  <el-table-column :label="$t('commons.table.status')" width="96">
                    <template v-slot:default="{ row }">
                      <el-tag v-if="!row.isCurrent" :type="row.isActive ? 'success' : 'info'" size="mini">
                        {{ row.isActive ? $t("cluster.upgrade.roadmap_step_active") : $t("cluster.upgrade.roadmap_step_inactive") }}
                      </el-tag>
                      <span v-else class="muted-dash">-</span>
                    </template>
                  </el-table-column>
                  <el-table-column :label="$t('cluster.upgrade.roadmap_components')" width="260">
                    <template v-slot:default="{ row }">
                      <div class="roadmap-comp ko-mono">
                        <span v-if="row.etcdVersion" class="roadmap-comp__item">etcd {{ row.etcdVersion }}</span>
                        <span v-if="row.containerdVersion" class="roadmap-comp__item">containerd {{ row.containerdVersion }}</span>
                        <span v-if="row.corednsVersion" class="roadmap-comp__item">CoreDNS {{ row.corednsVersion }}</span>
                      </div>
                    </template>
                  </el-table-column>
                  <el-table-column :label="$t('cluster.upgrade.roadmap_milestones')">
                    <template v-slot:default="{ row }">
                      <div class="milestone-list" v-if="row.milestones && row.milestones.length > 0">
                        <el-tag
                          v-for="(m, idx) in row.milestones"
                          :key="idx"
                          size="mini"
                          type="warning"
                        >
                          {{ m }}
                        </el-tag>
                      </div>
                      <span v-else class="muted-dash">-</span>
                    </template>
                  </el-table-column>
                </el-table>
              </el-collapse-item>
            </el-collapse>
          </div>
        </section>

        <!-- Section 2: Upgrade Strategy & Drain Settings -->
        <section class="upgrade-section">
          <div class="section-header">
            <h3 class="section-title">{{ $t("cluster.upgrade.strategy") }}</h3>
          </div>

          <el-radio-group v-model="form.strategy" class="strategy-grid">
            <label class="strategy-card" :class="{ 'is-selected': form.strategy === 'rolling' }">
              <el-radio label="rolling">{{ $t("cluster.upgrade.strategy_rolling") }}</el-radio>
              <p class="strategy-card__desc">{{ $t("cluster.upgrade.strategy_help") }}</p>
            </label>
            <label class="strategy-card" :class="{ 'is-selected': form.strategy === 'legacy' }">
              <el-radio label="legacy">{{ $t("cluster.upgrade.strategy_legacy") }}</el-radio>
              <p class="strategy-card__desc">{{ $t("cluster.upgrade.strategy_legacy_help") }}</p>
            </label>
          </el-radio-group>

          <div v-if="form.strategy === 'rolling'" class="rolling-config">
            <div class="config-grid">
              <el-form-item :label="$t('cluster.upgrade.max_unavailable')">
                <el-input-number v-model="form.maxUnavailable" :min="1" :max="10" size="small" />
                <div class="input-help">{{ $t("cluster.upgrade.max_unavailable_help") }}</div>
              </el-form-item>

              <el-form-item :label="$t('cluster.upgrade.drain_timeout')">
                <div class="timeout-input">
                  <el-input-number v-model="form.drainTimeoutSeconds" :min="30" :max="3600" :step="30" size="small" />
                  <span class="unit-label ko-mono">s</span>
                </div>
              </el-form-item>
            </div>

            <el-form-item :label="$t('cluster.upgrade.drain_options')" class="checkbox-group-item">
              <div class="checkbox-row">
                <el-checkbox v-model="form.ignoreDaemonSets">{{ $t("cluster.upgrade.ignore_daemonsets") }}</el-checkbox>
                <el-checkbox v-model="form.deleteEmptyDirData">{{ $t("cluster.upgrade.delete_emptydir") }}</el-checkbox>
                <el-checkbox v-model="form.forceDrain">{{ $t("cluster.upgrade.force_drain") }}</el-checkbox>
              </div>
            </el-form-item>

            <el-form-item :label="$t('cluster.upgrade.compatibility_options')" class="checkbox-group-item">
              <div class="checkbox-stack">
                <el-checkbox v-model="form.skipRuntimeUpgrade">{{ $t("cluster.upgrade.skip_runtime_upgrade") }}</el-checkbox>
                <el-checkbox
                  v-if="isTargetGte135 || (preflightResult && preflightResult.needCgroupV2)"
                  v-model="form.allowCgroupV1"
                  @change="runPreflight"
                >
                  {{ $t("cluster.upgrade.allow_cgroup_v1") }}
                </el-checkbox>
              </div>
            </el-form-item>
          </div>
        </section>

        <!-- Section 3: Pre-flight Verification -->
        <section class="upgrade-section">
          <div class="section-header">
            <div class="section-header__left">
              <h3 class="section-title">{{ $t("cluster.upgrade.preflight") }}</h3>
              <span v-if="preflightLoading" class="ko-status-pill is-running">
                <i class="el-icon-loading" aria-hidden="true"></i>
                <span>{{ $t("cluster.upgrade.preflight_running") }}</span>
              </span>
              <span
                v-else-if="preflightResult"
                :class="['ko-status-pill', preflightResult.canUpgrade ? 'is-success' : 'is-danger']"
              >
                <span class="ko-status-dot" aria-hidden="true"></span>
                <span>{{ preflightResult.canUpgrade ? $t("cluster.upgrade.preflight_pass") : $t("cluster.upgrade.preflight_blocked") }}</span>
              </span>
            </div>
            <el-button
              v-if="form.version"
              size="small"
              icon="el-icon-refresh"
              :loading="preflightLoading"
              @click="runPreflight"
            >
              {{ $t("cluster.upgrade.run_preflight") }}
            </el-button>
          </div>

          <div v-if="!form.version" class="preflight-empty">
            <i class="el-icon-info" aria-hidden="true"></i>
            <span>{{ $t("cluster.upgrade.select_version_hint") }}</span>
          </div>

          <el-table
            v-else-if="preflightResult && preflightResult.items && preflightResult.items.length > 0"
            :data="preflightResult.items"
            border
            size="small"
            style="width: 100%"
            v-loading="preflightLoading"
          >
            <el-table-column prop="name" :label="$t('commons.table.name')" width="220">
              <template v-slot:default="{ row }">
                <span class="ko-mono">{{ row.name }}</span>
              </template>
            </el-table-column>
            <el-table-column prop="level" :label="$t('commons.table.status')" width="110">
              <template v-slot:default="{ row }">
                <span :class="['ko-status-pill', preflightPillTone(row.level)]">
                  <span class="ko-status-dot" aria-hidden="true"></span>
                  <span>{{ row.level }}</span>
                </span>
              </template>
            </el-table-column>
            <el-table-column prop="message" :label="$t('cluster.health_check.message')" />
          </el-table>
        </section>

        <!-- Action Bar with Explicit Disabled Reason -->
        <div class="upgrade-footer">
          <div class="upgrade-footer__status">
            <span v-if="submitDisabledReason" class="submit-reason">
              <i class="el-icon-warning-outline" aria-hidden="true"></i>
              <span>{{ submitDisabledReason }}</span>
            </span>
          </div>
          <div class="upgrade-footer__actions">
            <el-button size="small" @click="onCancel()">{{ $t("commons.button.cancel") }}</el-button>
            <el-button
              size="small"
              type="primary"
              :loading="loadding"
              :disabled="isSubmitDisabled"
              @click="onSubmit"
              v-preventReClick
            >
              {{ $t("cluster.upgrade.start_upgrade") }}
            </el-button>
          </div>
        </div>
      </el-form>
    </div>

    <el-dialog
      :title="$t('cluster.upgrade.migrate_to_containerd')"
      :visible.sync="migrateDialogVisible"
      width="540px"
      :close-on-click-modal="false"
    >
      <el-alert
        type="warning"
        :closable="false"
        show-icon
        style="margin-bottom: 18px"
        :title="$t('cluster.upgrade.migrate_dialog_help')"
      />
      <el-form :model="migrateForm" label-position="top" size="small">
        <el-form-item :label="$t('cluster.upgrade.containerd_version')">
          <el-input
            v-model="migrateForm.containerdVersion"
            :placeholder="$t('cluster.upgrade.containerd_version_placeholder')"
            clearable
          />
        </el-form-item>
        <div class="config-grid">
          <el-form-item :label="$t('cluster.upgrade.max_unavailable')">
            <el-input-number v-model="migrateForm.maxUnavailable" :min="1" :max="10" />
          </el-form-item>
          <el-form-item :label="$t('cluster.upgrade.drain_timeout')">
            <div class="timeout-input">
              <el-input-number v-model="migrateForm.drainTimeoutSeconds" :min="30" :max="3600" :step="30" />
              <span class="unit-label ko-mono">s</span>
            </div>
          </el-form-item>
        </div>
        <el-form-item :label="$t('cluster.upgrade.drain_options')" style="margin-bottom: 0">
          <div class="checkbox-row">
            <el-checkbox v-model="migrateForm.ignoreDaemonSets">{{ $t("cluster.upgrade.ignore_daemonsets") }}</el-checkbox>
            <el-checkbox v-model="migrateForm.deleteEmptyDirData">{{ $t("cluster.upgrade.delete_emptydir") }}</el-checkbox>
            <el-checkbox v-model="migrateForm.forceDrain">{{ $t("cluster.upgrade.force_drain") }}</el-checkbox>
          </div>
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

const MINOR_MILESTONES = {
  24: ["dockershim removed (containerd required)"],
  25: ["PSP removed", "registry.k8s.io", "kubeadm v1beta3"],
  26: ["CRI v1", "pause 3.9"],
  27: ["legacy flags removed", "containerd 1.7"],
  29: ["flowcontrol/v1beta2 removed", "kube-proxy udpIdleTimeout removed"],
  30: ["kubeadm UpgradeConfiguration", "SecurityContextDeny removed"],
  31: ["kubeadm v1beta4", "pause 3.10", "in-tree plugins removed"],
  32: ["containerd 2.0 (config v3 + certs.d)", "flowcontrol/v1beta3 removed"],
  33: ["etcd v3.5.37 bridge (>= 3.5.32 before 3.6)"],
  34: ["etcd 3.6 (v2store removed, etcdutl)", "pause 3.10.1"],
  35: ["cgroup v2 default (failCgroupV1=true)", "containerd 2.3 LTS"],
  36: ["pause 3.10.2", "User Namespaces GA"],
  37: ["kubeadm v1beta3 removed", "etcd 3.7"],
  38: ["latest stable (v1.38.0)", "containerd 2.4", "Pod-level resources GA"],
}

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
      roadmapCollapse: [],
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
        skipRuntimeUpgrade: false,
        allowCgroupV1: false,
      },
      rules: {
        version: [Rule.RequiredRule],
      },
      oldManifest: {
        coreVars: [],
        otherVars: [],
      },
      newManifest: {
        coreVars: [],
        otherVars: [],
      },
      upgradeVersions: [],
      manifestList: [],
      localRoadmap: [],
      localLatestVersion: "",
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
    isTargetGte135() {
      const p = parseKoVersion(this.form.version)
      return Boolean(p && (p.major > 1 || (p.major === 1 && p.minor >= 35)))
    },
    roadmapSteps() {
      if (this.preflightResult && this.preflightResult.upgradeRoadmap && this.preflightResult.upgradeRoadmap.length > 0) {
        return this.preflightResult.upgradeRoadmap
      }
      return this.localRoadmap
    },
    latestSupportedVersion() {
      if (this.preflightResult && this.preflightResult.latestVersion) {
        return this.preflightResult.latestVersion
      }
      return this.localLatestVersion
    },
    componentDiffRows() {
      if (!this.newManifest.coreVars.length || !this.oldManifest.coreVars.length) {
        return []
      }
      const rows = [
        {
          name: "Kubernetes",
          from: this.getVersion("kubernetes", this.oldManifest.coreVars),
          to: this.getVersion("kubernetes", this.newManifest.coreVars),
        },
      ]
      const oldEtcd = this.getVersion("etcd", this.oldManifest.coreVars)
      const newEtcd = this.getVersion("etcd", this.newManifest.coreVars)
      if (oldEtcd !== newEtcd) {
        rows.push({ name: "ETCD", from: oldEtcd, to: newEtcd })
      }
      if (this.isDockerRuntime) {
        const oldDocker = this.getVersion("docker", this.oldManifest.coreVars)
        const newDocker = this.getVersion("docker", this.newManifest.coreVars)
        if (oldDocker !== newDocker) {
          rows.push({
            name: "Docker",
            from: oldDocker,
            to: newDocker || this.$t("cluster.upgrade.dockershim_removed"),
            removed: !newDocker,
          })
        }
      } else {
        const oldCtd = this.getVersion("containerd", this.oldManifest.coreVars)
        const newCtd = this.getVersion("containerd", this.newManifest.coreVars)
        if (oldCtd !== newCtd) {
          rows.push({ name: "Containerd", from: oldCtd, to: newCtd })
        }
      }
      const oldDns = this.getVersion("coredns", this.oldManifest.otherVars)
      const newDns = this.getVersion("coredns", this.newManifest.otherVars)
      if (oldDns !== newDns) {
        rows.push({ name: "CoreDNS", from: oldDns, to: newDns })
      }
      return rows
    },
    isSubmitDisabled() {
      if (!this.form.version || this.preflightLoading) {
        return true
      }
      if (this.preflightResult && !this.preflightResult.canUpgrade) {
        return true
      }
      return false
    },
    submitDisabledReason() {
      if (!this.form.version) {
        return this.$t("cluster.upgrade.select_version_hint")
      }
      if (this.preflightLoading) {
        return this.$t("cluster.upgrade.preflight_running")
      }
      if (this.preflightResult && !this.preflightResult.canUpgrade) {
        return this.$t("cluster.upgrade.preflight_blocked")
      }
      return ""
    },
  },
  methods: {
    preflightPillTone(level) {
      if (level === "PASS") return "is-success"
      if (level === "WARN") return "is-warning"
      if (level === "ERROR") return "is-danger"
      return "is-neutral"
    },
    selectRoadmapVersion(version) {
      this.form.version = version
      this.changeUpgradeVersions()
    },
    buildLocalRoadmap(currentVersion, manifests) {
      const currentParsed = parseKoVersion(currentVersion)
      if (!currentParsed || !manifests || manifests.length === 0) {
        this.localRoadmap = []
        this.localLatestVersion = ""
        return
      }
      const bestByMinor = {}
      let latest = null
      let currentManifest = null
      for (const m of manifests) {
        const parsed = parseKoVersion(m.name)
        if (!parsed || parsed.major !== currentParsed.major) {
          continue
        }
        if (!latest || compareParsedVersion(parsed, latest.parsed) > 0) {
          latest = { name: m.name, parsed }
        }
        if (m.name === currentVersion) {
          currentManifest = m
        }
        if (parsed.minor < currentParsed.minor) {
          continue
        }
        if (parsed.minor === currentParsed.minor && compareParsedVersion(parsed, currentParsed) <= 0) {
          continue
        }
        const prev = bestByMinor[parsed.minor]
        if (!prev || compareParsedVersion(parsed, prev.parsed) > 0) {
          bestByMinor[parsed.minor] = { manifest: m, parsed }
        }
      }
      this.localLatestVersion = latest ? latest.name : ""
      const steps = [
        {
          version: currentVersion,
          isActive: currentManifest ? currentManifest.isActive : true,
          isCurrent: true,
          isNext: false,
          etcdVersion: currentManifest ? this.getVersion("etcd", currentManifest.coreVars) : "",
          containerdVersion: currentManifest ? this.getVersion("containerd", currentManifest.coreVars) : "",
          corednsVersion: currentManifest ? this.getVersion("coredns", currentManifest.otherVars) : "",
          milestones: [],
        },
      ]
      const minors = Object.keys(bestByMinor)
        .map((k) => Number(k))
        .sort((a, b) => a - b)
      for (const minor of minors) {
        const entry = bestByMinor[minor]
        const m = entry.manifest
        const isNext = (minor === currentParsed.minor && compareParsedVersion(entry.parsed, currentParsed) > 0) || minor === currentParsed.minor + 1
        steps.push({
          version: m.name,
          isActive: Boolean(m.isActive),
          isCurrent: false,
          isNext,
          etcdVersion: this.getVersion("etcd", m.coreVars),
          containerdVersion: this.getVersion("containerd", m.coreVars),
          corednsVersion: this.getVersion("coredns", m.otherVars),
          milestones: MINOR_MILESTONES[minor] || [],
        })
      }
      this.localRoadmap = steps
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
            skipRuntimeUpgrade: this.form.skipRuntimeUpgrade,
            allowCgroupV1: this.form.allowCgroupV1,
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
        allowCgroupV1: this.form.allowCgroupV1,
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
            const sameMinorNewer = candidate.minor === currentParsed.minor && compareParsedVersion(candidate, currentParsed) > 0
            const nextMinor = candidate.minor === currentParsed.minor + 1
            if (sameMinorNewer || nextMinor) {
              matched.push({ name: manifest.name, parsed: candidate })
            }
          }
          matched.sort((a, b) => compareParsedVersion(a.parsed, b.parsed))
          this.upgradeVersions = matched.map((item) => item.name)
          this.buildLocalRoadmap(this.currentCluster.version, this.manifestList)
        })
      })
    },
    changeUpgradeVersions() {
      this.newManifest = { coreVars: [], otherVars: [] }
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

<style lang="scss" scoped>
.upgrade-page {
  max-width: 1020px;
}

.upgrade-summary {
  display: flex;
  align-items: center;
  flex-wrap: wrap;
  gap: 16px;
  padding: 14px 18px;
  margin-bottom: 18px;
  border-radius: var(--ko-radius-lg);
  background-color: var(--ko-surface-subtle);
  border: 1px solid var(--ko-border);
}

.summary-item {
  display: flex;
  align-items: center;
  gap: 8px;

  &__label {
    font-size: 12.5px;
    color: var(--ko-ink-3);
  }

  &__value {
    font-size: 14px;
    font-weight: 600;
    color: var(--ko-ink-1);
  }
}

.summary-divider {
  width: 1px;
  height: 18px;
  background-color: var(--ko-border);
}

.upgrade-banner {
  margin-bottom: 16px;
}

.banner-body {
  display: flex;
  align-items: center;
  justify-content: space-between;
  flex-wrap: wrap;
  gap: 12px;
  margin-top: 4px;
}

.upgrade-section {
  padding: 20px 0;
  border-bottom: 1px solid var(--ko-border);

  &:first-child {
    padding-top: 4px;
  }

  &:last-of-type {
    border-bottom: none;
  }
}

.section-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 12px;
  margin-bottom: 14px;

  &__left {
    display: flex;
    align-items: center;
    gap: 10px;
    flex-wrap: wrap;
  }
}

.section-title {
  margin: 0;
  font-size: 15px;
  font-weight: 600;
  color: var(--ko-ink-1);
}

.sub-label {
  font-size: 13px;
  font-weight: 600;
  color: var(--ko-ink-2);
  margin-bottom: 8px;
}

.version-select-item {
  margin-bottom: 14px;
}

.diff-block {
  margin-top: 12px;
  margin-bottom: 16px;
}

.diff-comp-name {
  font-weight: 600;
  color: var(--ko-ink-1);
}

.diff-old {
  color: var(--ko-ink-3);
}

.diff-new {
  color: var(--ko-primary-active);
  font-weight: 600;

  &.is-removed {
    color: var(--ko-danger);
  }

  .diff-arrow {
    margin-right: 6px;
    color: var(--ko-ink-3);
    font-weight: 400;
  }
}

.roadmap-block {
  margin-top: 14px;
}

.roadmap-collapse {
  border: 1px solid var(--ko-border);
  border-radius: var(--ko-radius-lg);
  overflow: hidden;

  ::v-deep .el-collapse-item__header {
    padding: 0 14px;
    height: 44px;
    line-height: 44px;
    background-color: var(--ko-surface-subtle);
    border-bottom: none;
  }

  ::v-deep .el-collapse-item__wrap {
    border-bottom: none;
  }

  ::v-deep .el-collapse-item__content {
    padding: 14px;
    border-top: 1px solid var(--ko-border);
  }
}

.roadmap-title-row {
  display: flex;
  align-items: center;
  gap: 10px;
  flex-wrap: wrap;

  &__name {
    font-weight: 600;
    color: var(--ko-ink-1);
    font-size: 13.5px;
  }

  &__path {
    font-size: 12.5px;
    color: var(--ko-ink-3);
  }
}

.roadmap-ver-cell {
  display: flex;
  align-items: center;
  flex-wrap: wrap;
  gap: 6px;
}

.roadmap-comp {
  display: flex;
  flex-wrap: wrap;
  gap: 2px 10px;
  font-size: 12px;
  line-height: 1.5;
  color: var(--ko-ink-2);
  word-break: normal;

  &__item {
    white-space: nowrap;
  }
}

.milestone-list {
  display: flex;
  flex-wrap: wrap;
  gap: 4px;
}

.muted-dash {
  color: var(--ko-ink-3);
}

.strategy-grid {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: 12px;
  width: 100%;
  margin-bottom: 18px;
}

.strategy-card {
  display: block;
  padding: 14px 16px;
  border-radius: var(--ko-radius-lg);
  border: 1px solid var(--ko-border);
  background-color: var(--ko-surface);
  cursor: pointer;
  transition: border-color 0.15s ease, background-color 0.15s ease;

  &:hover {
    border-color: var(--ko-primary-border);
  }

  &.is-selected {
    border-color: var(--ko-primary);
    background-color: #F8FAFF;
    box-shadow: 0 0 0 1px var(--ko-primary);
  }

  &__desc {
    margin: 8px 0 0 24px;
    font-size: 12.5px;
    line-height: 1.55;
    color: var(--ko-ink-3);
    white-space: normal;
  }
}

.rolling-config {
  padding: 16px 18px 4px;
  border-radius: var(--ko-radius-lg);
  background-color: var(--ko-surface-subtle);
  border: 1px solid var(--ko-border);
}

.config-grid {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: 16px;
}

.timeout-input {
  display: flex;
  align-items: center;
  gap: 8px;

  .unit-label {
    font-size: 13px;
    color: var(--ko-ink-3);
  }
}

.checkbox-group-item {
  margin-bottom: 14px;
}

.checkbox-row {
  display: flex;
  flex-wrap: wrap;
  gap: 8px 20px;
}

.checkbox-stack {
  display: flex;
  flex-direction: column;
  gap: 8px;
}

.preflight-empty {
  display: flex;
  align-items: center;
  gap: 8px;
  padding: 14px 16px;
  border-radius: var(--ko-radius-lg);
  background-color: var(--ko-surface-subtle);
  border: 1px dashed var(--ko-border-strong);
  color: var(--ko-ink-3);
  font-size: 13px;
}

.upgrade-footer {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 16px;
  margin-top: 20px;
  padding-top: 16px;
  border-top: 1px solid var(--ko-border);

  &__actions {
    display: flex;
    align-items: center;
    gap: 10px;
    flex-shrink: 0;
  }
}

.submit-reason {
  display: inline-flex;
  align-items: center;
  gap: 6px;
  font-size: 13px;
  color: var(--ko-warning);
}

@media only screen and (max-width: 780px) {
  .strategy-grid,
  .config-grid {
    grid-template-columns: 1fr;
  }
}
</style>
