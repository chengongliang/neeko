<template>
  <div class="sidebar-logo-container" :class="{'collapse': collapse}">
    <transition name="sidebar-logo-fade" mode="out-in">
      <router-link v-if="collapse" key="collapse" class="sidebar-logo-link" to="/" :aria-label="systemName">
        <img v-if="logo !== ''" :src="logo" class="sidebar-logo" :alt="systemName">
        <img v-else :src="require('@/assets/KubeOperator-assist-white.png')" class="sidebar-logo" :alt="systemName">
      </router-link>
      <router-link v-else key="expand" class="sidebar-logo-link" to="/" :aria-label="systemName">
        <img v-if="logoWithText !== ''" :src="logoWithText" class="sidebar-logo" :alt="systemName">
        <img v-else :src="require('@/assets/KubeOperator-white.png')" class="sidebar-logo" :alt="systemName">
      </router-link>
    </transition>
  </div>
</template>

<script>
import store from '@/store'

export default {
  name: "SidebarLogo",
  props: {
    collapse: {
      type: Boolean,
      required: true,
    },
  },
  created() {
    if (store.getters.theme) {
      this.logoWithText = store.getters.theme.logoWithText
      this.logo = store.getters.theme.logo
      this.systemName = store.getters.theme.systemName || "KubeOperator"
    } else {
      this.$store.dispatch("theme/getThemeInfo").then((data) => {
        this.logoWithText = data.logoWithText
        this.logo = data.logo
        this.systemName = data.systemName || "KubeOperator"
      })
    }
  },
  data() {
    return {
      systemName: "KubeOperator",
      logoWithText: require("@/assets/KubeOperator-white.png"),
      logo: require("@/assets/KubeOperator-assist-white.png"),
    }
  },
}
</script>

<style lang="scss">
@import "~@/styles/common/variables";

.sidebar-logo-container {
  position: relative;
  height: $header-height;
  line-height: $header-height;
  overflow: hidden;
  border-bottom: 1px solid rgba(255, 255, 255, 0.08);

  & .sidebar-logo-link {
    padding: 0 18px;
    display: flex;
    align-items: center;
    height: 100%;
    width: 100%;

    & .sidebar-logo {
      height: $logo-height;
      max-width: 100%;
      object-fit: contain;
      vertical-align: middle;
    }
  }

  &.collapse {
    .sidebar-logo-link {
      padding: 0;
      justify-content: center;
    }

    .sidebar-logo {
      height: 28px;
      margin: auto;
    }
  }
}

.sidebar-logo-fade-enter-active {
  transition: opacity 0.12s ease;
}

.sidebar-logo-fade-leave-active {
  opacity: 0;
}

.sidebar-logo-fade-enter,
.sidebar-logo-fade-leave-to {
  opacity: 0;
}
</style>
