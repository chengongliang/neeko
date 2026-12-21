<template>
  <layout-content :header="$t('route.manifest')" v-loading="loading">
    <!-- Filter & Search Toolbar -->
    <div class="manifest-toolbar">
      <div class="status-filter" role="tablist" :aria-label="$t('commons.table.status')">
        <button
          type="button"
          role="tab"
          :aria-selected="statusFilter === 'all'"
          :class="['filter-pill', { 'is-active': statusFilter === 'all' }]"
          @click="statusFilter = 'all'"
        >
          <span>{{ $t('manifest.filter_all') }}</span>
          <span class="filter-pill__count ko-mono">{{ allManifests.length }}</span>
        </button>
        <button
          type="button"
          role="tab"
          :aria-selected="statusFilter === 'active'"
          :class="['filter-pill', { 'is-active': statusFilter === 'active' }]"
          @click="statusFilter = 'active'"
        >
          <span class="pill-dot is-success" aria-hidden="true"></span>
          <span>{{ $t('manifest.filter_enabled') }}</span>
          <span class="filter-pill__count ko-mono">{{ activeCount }}</span>
        </button>
        <button
          type="button"
          role="tab"
          :aria-selected="statusFilter === 'inactive'"
          :class="['filter-pill', { 'is-active': statusFilter === 'inactive' }]"
          @click="statusFilter = 'inactive'"
        >
          <span class="pill-dot is-neutral" aria-hidden="true"></span>
          <span>{{ $t('manifest.filter_disabled') }}</span>
          <span class="filter-pill__count ko-mono">{{ inactiveCount }}</span>
        </button>
      </div>

      <div class="manifest-controls">
        <el-select
          v-model="selectedMinor"
          size="small"
          filterable
          clearable
          :placeholder="$t('manifest.all_minor_versions')"
          class="minor-select"
        >
          <el-option
            v-for="group in minorOptions"
            :key="group.largeVersion"
            :label="group.largeVersion"
            :value="group.largeVersion"
          >
            <div class="minor-option">
              <span class="ko-mono minor-option__ver">{{ group.largeVersion }}</span>
              <span class="minor-option__meta ko-mono">
                {{ group.activeCount }}/{{ group.total }}
              </span>
            </div>
          </el-option>
        </el-select>

        <el-input
          v-model="keyword"
          size="small"
          clearable
          prefix-icon="el-icon-search"
          :placeholder="$t('manifest.search_placeholder')"
          class="manifest-search"
        />
      </div>
    </div>

    <!-- Scannable Cross-Version Comparison Table -->
    <div class="manifest-table-wrap">
      <el-table
        :data="pagedManifests"
        size="small"
        style="width: 100%"
        row-key="name"
        :row-class-name="tableRowClassName"
      >
        <el-table-column :label="$t('manifest.version')" min-width="180">
          <template v-slot:default="{ row }">
            <div class="manifest-ver-cell">
              <img class="manifest-ver-cell__icon" src="@/assets/images/tools/kubernetes.png" alt="" aria-hidden="true" />
              <span class="ko-mono manifest-ver-cell__name">{{ row.name }}</span>
              <span class="minor-chip ko-mono">{{ row.largeVersion }}</span>
            </div>
          </template>
        </el-table-column>

        <el-table-column label="Kubernetes" width="106">
          <template v-slot:default="{ row }">
            <span class="ko-mono comp-ver">{{ row.k8sVersion || '-' }}</span>
          </template>
        </el-table-column>

        <el-table-column label="Etcd" width="98">
          <template v-slot:default="{ row }">
            <span class="ko-mono comp-ver">{{ row.etcdVersion || '-' }}</span>
          </template>
        </el-table-column>

        <el-table-column :label="$t('manifest.runtime')" min-width="165">
          <template v-slot:default="{ row }">
            <div class="runtime-cell ko-mono">
              <span v-if="row.containerdVersion" class="runtime-tag">containerd {{ row.containerdVersion }}</span>
              <span v-if="row.dockerVersion" class="runtime-tag is-legacy">docker {{ row.dockerVersion }}</span>
              <span v-if="!row.containerdVersion && !row.dockerVersion" class="muted-dash">-</span>
            </div>
          </template>
        </el-table-column>

        <el-table-column label="CoreDNS" width="92">
          <template v-slot:default="{ row }">
            <span class="ko-mono comp-ver">{{ row.corednsVersion || '-' }}</span>
          </template>
        </el-table-column>

        <el-table-column :label="$t('commons.table.status')" width="98">
          <template v-slot:default="{ row }">
            <span :class="['ko-status-pill', row.isActive ? 'is-success' : 'is-neutral']">
              <span class="ko-status-dot" aria-hidden="true"></span>
              <span>{{ row.isActive ? $t('commons.status.enable') : $t('commons.status.disable') }}</span>
            </span>
          </template>
        </el-table-column>

        <el-table-column :label="$t('commons.table.action')" width="124" align="right">
          <template v-slot:default="{ row }">
            <div class="manifest-action-cell">
              <el-switch
                v-model="row.isActive"
                :disabled="togglingName === row.name"
                @change="changeEnable(row)"
                v-permission="['ADMIN']"
              />
              <el-button type="text" size="small" @click="onDetail(row)">
                {{ $t('manifest.detail') }}
              </el-button>
            </div>
          </template>
        </el-table-column>

        <template slot="empty">
          <div class="manifest-empty">
            <p class="manifest-empty__text">{{ $t('manifest.empty_match') }}</p>
            <el-button
              v-if="hasActiveFilters"
              size="mini"
              @click="resetFilters"
            >
              {{ $t('manifest.reset_filter') }}
            </el-button>
          </div>
        </template>
      </el-table>
    </div>

    <div class="manifest-pagination" v-if="filteredManifests.length > 0">
      <el-pagination
        :current-page.sync="pagination.currentPage"
        :page-size.sync="pagination.pageSize"
        :page-sizes="[10, 20, 50, 100]"
        :total="filteredManifests.length"
        layout="total, sizes, prev, pager, next, jumper"
        @size-change="handleSizeChange"
      />
    </div>

    <el-dialog
      :title="$t('manifest.detail') + (manifestDetail.name ? ' · ' + manifestDetail.name : '')"
      :visible.sync="dialogVisible"
      width="640px"
    >
      <el-tabs v-model="detailTab" size="small">
        <el-tab-pane label="Core" name="core">
          <el-table :data="manifestDetail.coreVars || []" border size="small" style="width: 100%">
            <el-table-column prop="name" :label="$t('manifest.component')" />
            <el-table-column prop="version" :label="$t('manifest.version')">
              <template v-slot:default="{ row }"><span class="ko-mono">{{ row.version }}</span></template>
            </el-table-column>
          </el-table>
        </el-tab-pane>
        <el-tab-pane label="Network" name="network">
          <el-table :data="manifestDetail.networkVars || []" border size="small" style="width: 100%">
            <el-table-column prop="name" :label="$t('manifest.component')" />
            <el-table-column prop="version" :label="$t('manifest.version')">
              <template v-slot:default="{ row }"><span class="ko-mono">{{ row.version }}</span></template>
            </el-table-column>
          </el-table>
        </el-tab-pane>
        <el-tab-pane label="Tool" name="tool">
          <el-table :data="manifestDetail.toolVars || []" border size="small" style="width: 100%">
            <el-table-column prop="name" :label="$t('manifest.component')" />
            <el-table-column prop="version" :label="$t('manifest.version')">
              <template v-slot:default="{ row }"><span class="ko-mono">{{ row.version }}</span></template>
            </el-table-column>
          </el-table>
        </el-tab-pane>
        <el-tab-pane label="Storage" name="storage">
          <el-table :data="manifestDetail.storageVars || []" border size="small" style="width: 100%">
            <el-table-column prop="name" :label="$t('manifest.component')" />
            <el-table-column prop="version" :label="$t('manifest.version')">
              <template v-slot:default="{ row }"><span class="ko-mono">{{ row.version }}</span></template>
            </el-table-column>
          </el-table>
        </el-tab-pane>
        <el-tab-pane label="Other" name="other">
          <el-table :data="manifestDetail.otherVars || []" border size="small" style="width: 100%">
            <el-table-column prop="name" :label="$t('manifest.component')" />
            <el-table-column prop="version" :label="$t('manifest.version')">
              <template v-slot:default="{ row }"><span class="ko-mono">{{ row.version }}</span></template>
            </el-table-column>
          </el-table>
        </el-tab-pane>
      </el-tabs>
      <div slot="footer" class="dialog-footer">
        <el-button size="small" @click="dialogVisible = false">{{ $t("commons.button.close") }}</el-button>
      </div>
    </el-dialog>

    <el-dialog
      class="ko-tips"
      :title="$t('commons.message_box.prompt')"
      :show-close="true"
      :visible.sync="manifestVisible"
      width="480px"
    >
      <p class="tips-desc">{{ $t('manifest.manifest_help') }}</p>
      <div class="tips-doc">
        <span class="tips-doc__label">{{ $t('manifest.see_documentation') }}:</span>
        <a class="linkStyle" href="https://kubeoperator.io/docs/user_manual/version/" target="_blank" rel="noopener">
          https://kubeoperator.io/docs/user_manual/version/
        </a>
      </div>
      <div slot="footer" class="dialog-footer">
        <el-button size="small" type="primary" @click="manifestVisible = false">{{ $t("commons.button.ok") }}</el-button>
      </div>
    </el-dialog>
  </layout-content>
</template>

<script>
import { manifestGroup, changeStatus } from "@/api/manifest"
import LayoutContent from "@/components/layout/LayoutContent"

function findVar(list, key) {
  if (!Array.isArray(list)) return ""
  const item = list.find((v) => v && v.name === key)
  return item ? item.version : ""
}

export default {
  name: "Manifest",
  components: { LayoutContent },
  data() {
    return {
      versionList: [],
      statusFilter: "all",
      selectedMinor: "",
      keyword: "",
      togglingName: "",
      dialogVisible: false,
      detailTab: "core",
      manifestDetail: {},
      loading: false,
      manifestVisible: false,
      pagination: {
        currentPage: 1,
        pageSize: 10,
      },
    }
  },
  watch: {
    statusFilter() {
      this.pagination.currentPage = 1
    },
    selectedMinor() {
      this.pagination.currentPage = 1
    },
    keyword() {
      this.pagination.currentPage = 1
    },
    "filteredManifests.length"(total) {
      const maxPage = Math.max(1, Math.ceil(total / this.pagination.pageSize))
      if (this.pagination.currentPage > maxPage) {
        this.pagination.currentPage = maxPage
      }
    },
  },
  computed: {
    allManifests() {
      const rows = []
      for (const group of this.versionList) {
        const list = group.clusterManifests || []
        for (const item of list) {
          rows.push({
            ...item,
            largeVersion: group.largeVersion,
            k8sVersion: findVar(item.coreVars, "kubernetes"),
            etcdVersion: findVar(item.coreVars, "etcd"),
            containerdVersion: findVar(item.coreVars, "containerd"),
            dockerVersion: findVar(item.coreVars, "docker"),
            corednsVersion: findVar(item.otherVars, "coredns"),
            rawRef: item,
          })
        }
      }
      return rows
    },
    activeCount() {
      return this.allManifests.filter((m) => m.isActive).length
    },
    inactiveCount() {
      return this.allManifests.filter((m) => !m.isActive).length
    },
    minorOptions() {
      return this.versionList.map((group) => {
        const items = group.clusterManifests || []
        return {
          largeVersion: group.largeVersion,
          total: items.length,
          activeCount: items.filter((m) => m.isActive).length,
        }
      })
    },
    hasActiveFilters() {
      return this.statusFilter !== "all" || Boolean(this.selectedMinor) || Boolean(this.keyword.trim())
    },
    filteredManifests() {
      const kw = this.keyword.trim().toLowerCase()
      return this.allManifests.filter((row) => {
        if (this.statusFilter === "active" && !row.isActive) return false
        if (this.statusFilter === "inactive" && row.isActive) return false
        if (this.selectedMinor && row.largeVersion !== this.selectedMinor) return false
        if (kw) {
          const haystack = [
            row.name,
            row.largeVersion,
            row.k8sVersion,
            row.etcdVersion,
            row.containerdVersion ? `containerd ${row.containerdVersion}` : "",
            row.dockerVersion ? `docker ${row.dockerVersion}` : "",
            row.corednsVersion ? `coredns ${row.corednsVersion}` : "",
          ]
            .join(" ")
            .toLowerCase()
          if (!haystack.includes(kw)) return false
        }
        return true
      })
    },
    pagedManifests() {
      const start = (this.pagination.currentPage - 1) * this.pagination.pageSize
      return this.filteredManifests.slice(start, start + this.pagination.pageSize)
    },
  },
  methods: {
    search() {
      this.loading = true
      manifestGroup()
        .then((data) => {
          this.versionList = data || []
        })
        .finally(() => {
          this.loading = false
        })
    },
    getLatestManifest() {
      manifestGroup().then((data) => {
        this.versionList = data || []
      })
    },
    changeEnable(row) {
      const target = row.rawRef || row
      const nextState = row.isActive
      target.isActive = nextState
      this.togglingName = row.name
      changeStatus(target.name, target)
        .then((data) => {
          if (data.isActive) {
            this.manifestVisible = true
            this.$message({ message: this.$t("manifest.enable_message", [data.name]), type: "success" })
          } else {
            this.$message({ message: this.$t("manifest.disable_message", [data.name]), type: "success" })
          }
          this.getLatestManifest()
        })
        .catch(() => {
          target.isActive = !nextState
          row.isActive = !nextState
        })
        .finally(() => {
          this.togglingName = ""
        })
    },
    onDetail(detail) {
      this.manifestDetail = detail
      this.detailTab = "core"
      this.dialogVisible = true
    },
    resetFilters() {
      this.statusFilter = "all"
      this.selectedMinor = ""
      this.keyword = ""
      this.pagination.currentPage = 1
    },
    handleSizeChange() {
      this.pagination.currentPage = 1
    },
    tableRowClassName({ row }) {
      return row.isActive ? "manifest-row-active" : ""
    },
  },
  mounted() {
    this.search()
  },
}
</script>

<style lang="scss" scoped>
.manifest-toolbar {
  display: flex;
  align-items: center;
  justify-content: space-between;
  flex-wrap: wrap;
  gap: 12px;
  margin-bottom: 16px;
}

.status-filter {
  display: inline-flex;
  align-items: center;
  padding: 3px;
  border-radius: var(--ko-radius-lg);
  background-color: var(--ko-surface-subtle);
  border: 1px solid var(--ko-border);
  gap: 2px;
}

.filter-pill {
  display: inline-flex;
  align-items: center;
  gap: 6px;
  height: 30px;
  padding: 0 12px;
  border: none;
  border-radius: var(--ko-radius-md);
  background: transparent;
  color: var(--ko-ink-2);
  font-size: 13px;
  font-weight: 500;
  font-family: inherit;
  cursor: pointer;
  transition: background-color 0.15s ease, color 0.15s ease, box-shadow 0.15s ease;

  &:hover {
    color: var(--ko-ink-1);
  }

  &.is-active {
    background-color: var(--ko-surface);
    color: var(--ko-primary);
    font-weight: 600;
    box-shadow: var(--ko-shadow-xs);
  }

  &__count {
    font-size: 11.5px;
    padding: 0 6px;
    border-radius: 999px;
    background-color: #E2E8F0;
    color: var(--ko-ink-2);
    line-height: 18px;
  }

  &.is-active &__count {
    background-color: var(--ko-primary-soft);
    color: var(--ko-primary);
  }
}

.pill-dot {
  width: 6px;
  height: 6px;
  border-radius: 50%;

  &.is-success {
    background-color: var(--ko-success-icon);
  }

  &.is-neutral {
    background-color: #94A3B8;
  }
}

.manifest-controls {
  display: flex;
  align-items: center;
  gap: 10px;
  flex-wrap: wrap;
}

.minor-select {
  width: 156px;
}

.minor-option {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 12px;

  &__ver {
    font-weight: 500;
  }

  &__meta {
    font-size: 11.5px;
    color: var(--ko-ink-3);
  }
}

.manifest-search {
  width: 280px;
}

.manifest-table-wrap {
  border: 1px solid var(--ko-border);
  border-radius: var(--ko-radius-lg);
  overflow: hidden;

  ::v-deep .el-table {
    border-radius: 0;

    &::before {
      display: none;
    }

    .manifest-row-active > td {
      background-color: #FAFCFF;
    }
  }
}

.manifest-ver-cell {
  display: flex;
  align-items: center;
  gap: 8px;

  &__icon {
    width: 18px;
    height: 18px;
    flex-shrink: 0;
  }

  &__name {
    font-weight: 600;
    color: var(--ko-ink-1);
    font-size: 13px;
  }
}

.minor-chip {
  font-size: 11px;
  padding: 1px 6px;
  border-radius: var(--ko-radius-sm);
  background-color: var(--ko-surface-subtle);
  border: 1px solid var(--ko-border);
  color: var(--ko-ink-3);
}

.comp-ver {
  font-size: 12.5px;
  color: var(--ko-ink-2);
}

.runtime-cell {
  display: flex;
  align-items: center;
  flex-wrap: wrap;
  gap: 6px;
}

.runtime-tag {
  font-size: 12px;
  padding: 2px 7px;
  border-radius: var(--ko-radius-sm);
  background-color: var(--ko-surface-subtle);
  border: 1px solid var(--ko-border);
  color: var(--ko-ink-2);
  white-space: nowrap;

  &.is-legacy {
    background-color: var(--ko-warning-soft);
    border-color: var(--ko-warning-border);
    color: #92400E;
  }
}

.muted-dash {
  color: var(--ko-ink-3);
}

.manifest-action-cell {
  display: inline-flex;
  align-items: center;
  justify-content: flex-end;
  gap: 14px;
}

.manifest-empty {
  padding: 28px 0;

  &__text {
    margin: 0 0 10px;
    color: var(--ko-ink-3);
    font-size: 13px;
  }
}

.manifest-pagination {
  margin-top: 16px;
  display: flex;
  justify-content: flex-end;
  align-items: center;
}

.tips-desc {
  margin: 0 0 14px;
  font-size: 13.5px;
  line-height: 1.6;
  color: var(--ko-ink-2);
}

.tips-doc {
  display: flex;
  flex-direction: column;
  gap: 4px;
  font-size: 13px;

  &__label {
    font-weight: 600;
    color: var(--ko-ink-1);
  }
}
</style>
