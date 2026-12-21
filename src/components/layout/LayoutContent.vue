<template>
  <div class="content-container">
    <div class="content-container__header" v-if="$slots.header || header">
      <div class="content-container__title">
        <slot name="header">
          <back-button :path="backPath" :name="backName" :to="backTo" v-if="showBack"></back-button>
          <span class="content-container__heading">{{ header }}</span>
        </slot>
      </div>
      <div class="content-container__actions" v-if="$slots['header-actions']">
        <slot name="header-actions"></slot>
      </div>
    </div>
    <div class="content-container__description" v-if="$slots.description || description">
      <el-alert :title="description" type="info" show-icon :closable="false"></el-alert>
    </div>
    <div class="content-container__toolbar" v-if="$slots.toolbar">
      <slot name="toolbar"></slot>
    </div>
    <slot></slot>
  </div>
</template>

<script>
import BackButton from "@/components/back-button"
export default {
  name: "LayoutContent",
  components: { BackButton },
  props: {
    header: String,
    description: String,
    backPath: String,
    backName: String,
    backTo: Object
  },
  computed: {
    showBack({backPath, backName, backTo}) {
      return backPath || backName || backTo
    }
  }
}
</script>

<style lang="scss">
@import "~@/styles/common/mixins.scss";
@import "~@/styles/common/variables";

.content-container {
  transition: 0.2s;
  color: var(--ko-ink-1);
  background-color: var(--ko-surface);
  border: 1px solid var(--ko-border);
  overflow: auto;
  height: 100%;
  padding: 20px 24px 24px;
  border-radius: var(--ko-radius-xl);
  box-shadow: var(--ko-shadow-xs);
  box-sizing: border-box;

  .content-container__header {
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 16px;
    padding-bottom: 16px;
    margin-bottom: 18px;
    border-bottom: 1px solid var(--ko-border);
  }

  .content-container__title {
    display: flex;
    align-items: center;
    font-size: 18px;
    font-weight: 600;
    color: var(--ko-ink-1);
    line-height: 1.4;
    min-width: 0;
  }

  .content-container__heading {
    overflow: hidden;
    text-overflow: ellipsis;
    white-space: nowrap;
  }

  .content-container__actions {
    display: flex;
    align-items: center;
    gap: 8px;
    flex-shrink: 0;
  }

  .content-container__description {
    margin-bottom: 16px;
  }

  .content-container__toolbar {
    @include flex-row(space-between, center);
    margin-bottom: 12px;
  }
}
</style>
