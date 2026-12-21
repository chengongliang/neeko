<template>
  <el-dropdown trigger="click" @command="handleCommand">
    <button type="button" class="header-pill header-pill--project">
      <i class="iconfont iconproject header-pill__icon" aria-hidden="true"></i>
      <span class="header-pill__text">{{ currentProject }}</span>
      <i class="el-icon-arrow-down header-pill__caret" aria-hidden="true"></i>
    </button>
    <el-dropdown-menu slot="dropdown">
      <el-dropdown-item v-for="p in projects" :key="p.name" :command="p.name">
        <span class="dropdown-option">
          <span>{{ p.name }}</span>
          <i class="el-icon-check dropdown-option__check" v-if="p.name === currentProject"></i>
        </span>
      </el-dropdown-item>
    </el-dropdown-menu>
  </el-dropdown>
</template>

<script>
import {allProjects} from "@/api/projects";

export default {
  name: "ProjectSwitch",
  data() {
    return {
      projects: []
    }
  },
  created() {
    allProjects().then((data) => {
      this.projects = data.items || []
    })
  },
  methods: {
    setCurrentProject(project) {
      this.$store.dispatch('user/setCurrentProject', project).then(() => {
        location.reload();
      })
    },
    handleCommand(command) {
      this.setCurrentProject(command)
    }
  },
  computed: {
    currentProject() {
      return this.$store.getters.currentProject;
    }
  }
}
</script>

<style lang="scss" scoped>
.header-pill {
  display: inline-flex;
  align-items: center;
  gap: 6px;
  height: 34px;
  padding: 0 11px;
  border-radius: var(--ko-radius-md);
  border: 1px solid var(--ko-primary-border);
  background-color: var(--ko-primary-soft);
  color: var(--ko-primary-active);
  font-size: 13px;
  font-weight: 500;
  font-family: inherit;
  cursor: pointer;
  transition: background-color 0.15s ease, border-color 0.15s ease;

  &:hover {
    background-color: #DBEAFE;
  }

  &__icon {
    color: var(--ko-primary);
    font-size: 14px;
  }

  &__caret {
    font-size: 12px;
    opacity: 0.75;
  }
}

.dropdown-option {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 16px;
  min-width: 120px;

  &__check {
    color: var(--ko-primary);
    font-weight: 600;
  }
}
</style>
