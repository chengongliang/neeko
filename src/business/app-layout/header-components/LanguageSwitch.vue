<template>
  <el-dropdown trigger="click" @command="handleCommand">
    <button type="button" class="header-trigger">
      <font-awesome-icon class="header-trigger__icon" :icon="['fas', 'globe']" aria-hidden="true"/>
      <span>{{ languageMap[language] }}</span>
      <i class="el-icon-arrow-down header-trigger__caret" aria-hidden="true"></i>
    </button>
    <el-dropdown-menu slot="dropdown">
      <el-dropdown-item v-for="(value, key) in languageMap" :key="key" :index="key" :command="key">
        <span class="lang-option">
          <span>{{ value }}</span>
          <i class="el-icon-check lang-option__check" v-if="key === language"/>
        </span>
      </el-dropdown-item>
    </el-dropdown-menu>
  </el-dropdown>
</template>

<script>
export default {
  name: "LanguageSwitch",
  data () {
    return {
      languageMap: {
        "zh-CN": "中文(简体)",
        "en-US": "English",
      }
    }
  },
  computed: {
    language () {
      return this.$store.getters.language
    }
  },
  methods: {
    setLanguage (lang) {
      localStorage.setItem("language", lang)
      location.reload();
      this.$store.dispatch("user/setLanguage", lang).then(() => {
        // persisted
      })
    },
    handleCommand (command) {
      switch (command) {
        case "zh-CN":
          this.setLanguage("zh-CN")
          break
        case "en-US":
          this.setLanguage("en-US")
          break
        default:
          this.setLanguage("zh-CN")
          break
      }
    }
  }
}
</script>

<style lang="scss" scoped>
@import "~@/styles/business/header-menu.scss";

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
    font-size: 14px;
  }

  &__caret {
    font-size: 11px;
    color: var(--ko-ink-3);
  }
}

.lang-option {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 16px;
  min-width: 110px;

  &__check {
    color: var(--ko-primary);
    font-weight: 600;
  }
}
</style>
