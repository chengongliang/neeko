<template>
  <div class="horizontal-header">
    <div class="header-left">
      <sidebar-toggle-button/>
      <nav class="header-breadcrumb" aria-label="Breadcrumb" v-if="breadcrumbs.length > 0">
        <template v-for="(crumb, idx) in breadcrumbs">
          <span v-if="idx > 0" :key="'sep-' + idx" class="crumb-sep" aria-hidden="true">/</span>
          <router-link
            v-if="crumb.to && idx < breadcrumbs.length - 1"
            :key="'link-' + idx"
            :to="crumb.to"
            class="crumb-link"
          >
            {{ crumb.label }}
          </router-link>
          <span
            v-else
            :key="'text-' + idx"
            :class="['crumb-text', { 'is-current': idx === breadcrumbs.length - 1, 'ko-mono': crumb.mono }]"
          >
            {{ crumb.label }}
          </span>
        </template>
      </nav>
    </div>
    <div class="header-right">
      <div class="navbar-item" v-permission="['PROJECT_MANAGER','CLUSTER_MANAGER']">
        <project-switch/>
      </div>
      <div class="navbar-item">
        <station-letter/>
      </div>
      <div class="navbar-item">
        <help/>
      </div>
      <div class="navbar-item">
        <language-switch/>
      </div>
      <div class="navbar-divider" aria-hidden="true"></div>
      <div class="navbar-item">
        <personal-setting/>
      </div>
    </div>
  </div>
</template>

<script>
import SidebarToggleButton from "@/components/layout/sidebar/SidebarToggleButton"
import LanguageSwitch from "@/business/app-layout/header-components/LanguageSwitch"
import PersonalSetting from "@/business/app-layout/header-components/PersonalSetting"
import ProjectSwitch from "../header-components/ProjectSwitch"
import Help from "@/business/app-layout/header-components/Help"
import StationLetter from "@/business/app-layout/header-components/StationLetter"

const ROUTE_SUBTITLE_MAP = {
  ClusterCreate: "commons.button.create",
  ClusterImport: "commons.button.import",
  ClusterUpgrade: "commons.button.upgrade",
  ClusterOverview: "cluster.detail.tag.overview",
  ClusterNode: "cluster.detail.tag.node",
  ClusterStorage: "cluster.detail.tag.storage",
  ClusterBackup: "cluster.detail.backup.backup_recover",
  Component: "cluster.detail.tag.component",
  ClusterTool: "cluster.detail.tag.tool",
  ClusterMonitor: "cluster.detail.tag.monitor",
  ClusterLogs: "cluster.detail.tag.log",
  ClusterSecurity: "cluster.detail.tag.security",
  ClusterGrade: "cluster.detail.tag.grade",
  ClusterTask: "cluster.detail.tag.task",
  ClusterTaskDetail: "cluster.detail.tag.task",
  HostCreate: "commons.button.create",
  HostEdit: "commons.button.edit",
  Registry: "setting.registry",
  Credential: "setting.credential",
  NTP: "setting.ntp",
  kubepi: "commons.button.dashboard",
  LDAP: "route.ldap",
  Message: "setting.message",
  License: "setting.license",
}

export default {
  name: "HorizontalHeader",
  components: { StationLetter, ProjectSwitch, PersonalSetting, LanguageSwitch, SidebarToggleButton, Help },
  computed: {
    breadcrumbs() {
      const items = []
      const seen = new Set()
      const route = this.$route

      for (const rec of route.matched) {
        if (rec.meta && rec.meta.title) {
          const label = this.$tk(rec.meta.title)
          if (label && !seen.has(label)) {
            seen.add(label)
            items.push({
              label,
              to: rec.path && rec.path !== route.path ? rec.path : null,
            })
          }
        }
      }

      if (items.length === 0 && route.meta && route.meta.activeMenu) {
        const rootMap = {
          "/clusters": { label: this.$tk("route.cluster"), to: "/clusters" },
          "/hosts/list": { label: this.$tk("route.host"), to: "/hosts/list" },
          "/setting": { label: this.$tk("route.system_setting"), to: "/setting" },
          "/authorization/list": { label: this.$tk("route.project_management"), to: "/authorization/list" },
          "/backup_account": { label: this.$tk("route.backup_account"), to: "/backup_account" },
          "/users": { label: this.$tk("route.user"), to: "/users" },
        }
        const root = rootMap[route.meta.activeMenu]
        if (root) {
          items.push(root)
          seen.add(root.label)
        }
      }

      if (route.params && route.params.name && route.name !== "ClusterList" && route.name !== "HostList") {
        items.push({ label: route.params.name, mono: true })
      }

      const subKey = ROUTE_SUBTITLE_MAP[route.name]
      if (subKey) {
        const subLabel = this.$tk(subKey)
        if (subLabel && !seen.has(subLabel)) {
          items.push({ label: subLabel })
        }
      }

      return items
    },
  },
}
</script>

<style lang="scss" scoped>
@import "~@/styles/common/mixins";

.horizontal-header {
  @include flex-row(space-between, center);
  position: relative;
  height: 100%;
  gap: 16px;

  .header-left {
    @include flex-row(flex-start, center);
    gap: 14px;
    min-width: 0;
    height: 100%;
  }

  .header-breadcrumb {
    display: flex;
    align-items: center;
    gap: 8px;
    font-size: 13.5px;
    min-width: 0;
    overflow: hidden;

    .crumb-sep {
      color: var(--ko-border-strong);
      font-weight: 400;
    }

    .crumb-link {
      color: var(--ko-ink-3);
      font-weight: 500;
      transition: color 0.15s ease;
      white-space: nowrap;

      &:hover {
        color: var(--ko-primary);
      }
    }

    .crumb-text {
      color: var(--ko-ink-2);
      white-space: nowrap;
      overflow: hidden;
      text-overflow: ellipsis;

      &.is-current {
        color: var(--ko-ink-1);
        font-weight: 600;
      }
    }
  }

  .header-right {
    @include flex-row(flex-end, center);
    flex-shrink: 0;
    height: 100%;
    gap: 4px;

    .navbar-item {
      color: var(--ko-ink-2);
      display: inline-flex;
      align-items: center;
    }

    .navbar-divider {
      width: 1px;
      height: 18px;
      background-color: var(--ko-border);
      margin: 0 6px;
    }
  }
}
</style>
