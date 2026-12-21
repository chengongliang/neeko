<template>
  <el-dropdown trigger="click" @command="handleCommand">
    <button type="button" class="header-trigger">
      <i class="el-icon-question header-trigger__icon" aria-hidden="true"></i>
      <span>{{ $t('commons.help.help') }}</span>
      <i class="el-icon-arrow-down header-trigger__caret" aria-hidden="true"></i>
    </button>
    <el-dropdown-menu slot="dropdown">
      <el-dropdown-item command="docs">{{ $t('commons.help.ko_docs') }}</el-dropdown-item>
      <el-dropdown-item command="support">{{ $t('commons.help.business_support') }}</el-dropdown-item>
      <el-dropdown-item command="toAPIDocs">{{ $t('commons.help.api_docs') }}</el-dropdown-item>
    </el-dropdown-menu>
  </el-dropdown>
</template>

<script>
export default {
  name: "Help",
  methods: {
    handleCommand(command) {
      switch (command) {
        case 'support':
          window.open("https://kubeoperator.io/", "_blank");
          break
        case 'docs':
          window.open("https://kubeoperator.io/docs/", "_blank");
          break
        default:
          window.open("/swagger/index.html", "_blank");
          break
      }
    }
  }
}
</script>

<style lang="scss" scoped>
.header-trigger {
  display: inline-flex;
  align-items: center;
  gap: 6px;
  height: 34px;
  padding: 0 10px;
  border-radius: var(--ko-radius-md);
  border: 1px solid transparent;
  background: transparent;
  color: var(--ko-ink-2);
  font-size: 13px;
  font-weight: 500;
  font-family: inherit;
  cursor: pointer;
  transition: background-color 0.15s ease, color 0.15s ease;

  &:hover {
    background-color: var(--ko-surface-subtle);
    color: var(--ko-ink-1);
  }

  &__icon {
    color: var(--ko-ink-3);
    font-size: 15px;
  }

  &__caret {
    font-size: 11px;
    color: var(--ko-ink-3);
  }
}
</style>
