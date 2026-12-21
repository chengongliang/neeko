<template>
  <el-container class="layout-container">
    <slot>
      <layout-sidebar/>
      <layout-main>
        <layout-header>
          <slot name="header"></slot>
        </layout-header>
        <layout-view/>
      </layout-main>
    </slot>
  </el-container>
</template>

<script>
import LayoutSidebar from "@/components/layout/LayoutSidebar";
import LayoutMain from "@/components/layout/LayoutMain";
import LayoutHeader from "@/components/layout/LayoutHeader";
import LayoutView from "@/components/layout/LayoutView";

export default {
  name: "Layout",
  components: {LayoutView, LayoutHeader, LayoutMain, LayoutSidebar},
}
</script>

<style lang="scss">
@import "~@/styles/common/variables";

.layout-container {
  min-width: 768px;
  height: 100%;
  background-color: $layout-bg-color;
}

.main-container {
  position: relative;
  min-width: 0;
  flex: 1;
}

.sidebar-container {
  position: relative;
  transition: width 0.2s cubic-bezier(0.4, 0, 0.2, 1);
  width: $sidebar-open-width;
  min-width: $sidebar-open-width;
  background-color: $sidebar-bg-color;
  background-image: $sidebar-bg-gradient;
  border-right: 1px solid rgba(255, 255, 255, 0.06);
  user-select: none;

  &.is-collapse {
    width: $sidebar-close-width;
    min-width: $sidebar-close-width;
  }
}

.header-container {
  height: $header-height;
  padding: 0 $header-padding;
  background-color: var(--ko-surface);
  border-bottom: 1px solid var(--ko-border);
  box-shadow: 0 1px 2px rgba(15, 23, 42, 0.03);
  z-index: 10;
  flex-shrink: 0;
}

.view-container {
  display: block;
  flex: auto;
  overflow: auto;
  box-sizing: border-box;
  padding: $view-padding;
}
</style>
