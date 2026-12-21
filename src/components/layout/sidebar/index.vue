<template>
  <div class="sidebar">
    <logo :collapse="isCollapse"/>
    <el-scrollbar wrap-class="scrollbar-wrapper">
      <el-menu
        :default-active="activeMenu"
        :collapse="isCollapse"
        :collapse-transition="false"
        :unique-opened="false"
        mode="vertical"
        active-text-color="#FFFFFF"
      >
        <sidebar-item v-for="route in permission_routes"
                      :key="route.path"
                      :item="route"
                      :base-path="route.path"/>
      </el-menu>
    </el-scrollbar>
  </div>
</template>

<script>
import {mapGetters} from 'vuex'
import SidebarItem from './SidebarItem'
import Logo from "@/components/layout/sidebar/Logo";

export default {
  name: "Sidebar",
  components: {Logo, SidebarItem},
  computed: {
    ...mapGetters([
      'permission_routes',
      'sidebar'
    ]),
    activeMenu() {
      const route = this.$route
      const {meta, path} = route
      if (meta.activeMenu) {
        return meta.activeMenu
      }
      return path
    },
    isCollapse() {
      return !this.sidebar.opened
    },
  }
}
</script>

<style lang="scss">
@import "~@/styles/common/variables";

@mixin sidebar-base-item {
  padding-left: 14px !important;
  padding-right: 12px !important;
  margin: 2px 10px;
  border-radius: 8px;
  color: $menu-color;
  font-size: 13.5px;
  font-weight: 500;
  transition: background-color 0.15s ease, color 0.15s ease;
}

@mixin menu-item {
  @include sidebar-base-item;
  line-height: $menu-height;
  height: $menu-height;
}

@mixin submenu-item {
  @include sidebar-base-item;
  padding-left: 38px !important;
  line-height: $submenu-height;
  height: $submenu-height;
  font-size: 13px;
  font-weight: 400;
}

@mixin popper-submenu-item {
  padding: 0 16px !important;
  margin: 2px 6px;
  border-radius: 6px;
  color: $menu-color;
  line-height: $submenu-height;
  height: $submenu-height;
  font-size: 13px;
}

@mixin menu-item-active {
  font-weight: 600;
  color: $menu-active-color !important;
  background-color: $menu-active-bg-color !important;
  &:hover {
    background-color: rgba(37, 99, 235, 0.28) !important;
  }
}

@mixin submenu-item-active {
  font-weight: 600;
  color: $submenu-active-color !important;
  background-color: $submenu-active-bg-color !important;
  &:hover {
    background-color: rgba(37, 99, 235, 0.28) !important;
  }
}

@mixin menu-active-prefix {
  position: relative;
  &:before {
    content: "";
    position: absolute;
    left: 0;
    top: 8px;
    bottom: 8px;
    width: $menu-active-prefix-width;
    border-radius: 0 3px 3px 0;
    background-color: $menu-active-prefix-color;
  }
}

.sidebar {
  height: 100%;

  .el-scrollbar {
    box-sizing: border-box;
    padding: 10px 0 16px;
    height: calc(100% - #{$header-height});

    .el-scrollbar__bar {
      &.is-vertical {
        right: 2px;
      }

      &.is-horizontal {
        display: none;
      }
    }

    .el-scrollbar__thumb {
      background-color: rgba(148, 163, 184, 0.28);
    }

    .scrollbar-wrapper {
      height: 100%;
      overflow-x: hidden;
    }
  }

  a {
    display: block;
    width: 100%;
    overflow: hidden;
  }

  .is-opened {
    > .el-menu {
      background-color: $menu-open-bg-color;
      padding: 4px 0;
      margin: 2px 0;
    }
  }

  .el-menu {
    border: none;
    height: 100%;
    width: 100%;
    background-color: $menu-bg-color;

    .submenu-title-no-dropdown {
      @include menu-item;

      &:hover,
      &:focus {
        color: #FFFFFF;
        background-color: $menu-bg-color-hover;
      }

      &.is-active {
        @include menu-item-active;
        @include menu-active-prefix;

        .sub-el-icon {
          color: #60A5FA;
        }
      }
    }

    .el-submenu {
      .el-submenu__title {
        @include menu-item;

        &:hover,
        &:focus {
          color: #FFFFFF;
          background-color: $menu-bg-color-hover;
        }

        .el-submenu__icon-arrow {
          color: #94A3B8;
          right: 12px;
        }
      }

      &.is-active {
        > .el-submenu__title {
          color: #FFFFFF;
          font-weight: 600;

          .sub-el-icon {
            color: #60A5FA;
          }

          span {
            color: #FFFFFF;
          }
        }

        &:not(.is-opened) > .el-submenu__title {
          @include menu-item-active;
          @include menu-active-prefix;
        }
      }

      .el-menu-item {
        @include submenu-item;

        &:hover,
        &:focus {
          color: #FFFFFF;
          background-color: $submenu-bg-color-hover;
        }

        &.is-active {
          @include submenu-item-active;
          @include menu-active-prefix;
        }
      }
    }

    .nest-menu, .el-submenu__title, .submenu-title-no-dropdown {
      span {
        padding-left: 8px;
      }

      .sub-el-icon {
        margin-right: 10px;
        font-size: 16px;
        width: 18px;
        height: 18px;
        text-align: center;
        color: #94A3B8;
        transition: color 0.15s ease;

        + span {
          padding-left: 0;
        }
      }
    }

    &.el-menu--collapse {
      .el-tooltip {
        padding: 0 !important;
        text-align: center;
        line-height: $menu-height;
      }

      .submenu-title-no-dropdown,
      .el-submenu__title {
        margin: 4px 10px;
        padding: 0 !important;
        width: 44px;
        text-align: center;
        display: flex;
        align-items: center;
        justify-content: center;

        span {
          display: none;
        }

        .sub-el-icon {
          margin: 0;
        }

        .el-submenu__icon-arrow {
          display: none;
        }
      }
    }
  }
}

.sidebar-popper {
  .el-menu--popup {
    padding: 6px 0;
    border-radius: 8px;
    border: 1px solid rgba(255, 255, 255, 0.08);
    box-shadow: 0 12px 28px rgba(15, 23, 42, 0.35);
    max-height: 100vh;
    overflow-y: auto;
  }

  & > .el-menu {
    display: block;
    background-color: #0F172A;

    .sub-el-icon {
      margin-right: 10px;
      color: #94A3B8;
    }
  }

  .nest-menu .el-submenu > .el-submenu__title,
  .el-menu-item {
    @include popper-submenu-item;

    &.is-active {
      color: #FFFFFF;
      background-color: $submenu-active-bg-color;
      font-weight: 600;
      @include menu-active-prefix;
    }

    &:hover,
    &:focus {
      color: #FFFFFF;
      background-color: $submenu-bg-color-hover;
    }
  }
}
</style>
