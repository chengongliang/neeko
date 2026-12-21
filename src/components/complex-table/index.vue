<template>
  <div class="complex-table">
    <div class="complex-table__header" v-if="header && !$slots.header">
      <h3 class="complex-table__title">{{ header }}</h3>
    </div>

    <div class="complex-table__header" v-if="$slots.header && $slots.toolbar">
      <slot name="header"></slot>
    </div>

    <div class="complex-table__toolbar" v-if="showToolbar">
      <div class="complex-table__actions">
        <slot v-if="$slots.toolbar" name="toolbar"></slot>
        <slot v-else-if="$slots.header" name="header"></slot>
      </div>
      <div class="complex-table__search" v-if="searchConfig">
        <fu-search-bar v-bind="searchConfig" @exec="search">
          <template #complex>
            <slot name="complex"></slot>
          </template>
          <slot name="buttons"></slot>
          <fu-table-column-select v-if="hiddenColums" :columns="columns"/>
        </fu-search-bar>
      </div>
    </div>

    <div class="complex-table__body">
      <fu-table v-if="hiddenColums" v-on="$listeners" v-bind="$attrs" :columns="columns" :local-key="localKey"
                @selection-change="handleSelectionChange" ref="futable">
        <slot></slot>
      </fu-table>
      <fu-table v-else v-on="$listeners" v-bind="$attrs" @selection-change="handleSelectionChange" ref="futable">
        <slot></slot>
      </fu-table>
    </div>

    <div class="complex-table__pagination" v-if="$slots.pagination || paginationConfig">
      <slot name="pagination">
        <fu-table-pagination :current-page.sync="paginationConfig.currentPage"
                             :page-size.sync="paginationConfig.pageSize"
                             v-bind="paginationConfig"
                             @change="search"/>
      </slot>
    </div>
  </div>
</template>

<script>
export default {
  name: "ComplexTable",
  props: {
    columns: {
      type: Array,
      default: () => []
    },
    localKey: String,
    header: String,
    searchConfig: Object,
    paginationConfig: Object,
    selects: Array,
    hiddenColums: Boolean
  },
  data () {
    return {
      condition: {},
    }
  },
  computed: {
    showToolbar() {
      return Boolean(this.$slots.toolbar || this.$slots.header || this.searchConfig)
    },
  },
  methods: {
    clearSelection() {
      this.$refs.futable?.$children[0].clearSelection()
    },
    search (condition, e) {
      if (condition) {
        this.condition = condition
      }
      this.$emit("search", this.condition, e)
    },
    handleSelectionChange (val) {
      this.$emit("update:selects", val)
    }
  },
}
</script>

<style lang="scss">
@import "~@/styles/common/mixins.scss";
@import "~@/styles/common/variables.scss";

.complex-table {
  .complex-table__header {
    @include flex-row(flex-start, center);
    margin-bottom: 14px;
  }

  .complex-table__title {
    margin: 0;
    font-size: 16px;
    font-weight: 600;
    color: var(--ko-ink-1);
    line-height: 1.4;
  }

  .complex-table__toolbar {
    @include flex-row(space-between, center);
    flex-wrap: wrap;
    gap: 12px;
    margin-bottom: 14px;

    .complex-table__actions {
      display: flex;
      align-items: center;
      flex-wrap: wrap;
      gap: 8px;
    }

    .complex-table__search {
      display: flex;
      align-items: center;
      margin-left: auto;
    }

    .fu-search-bar {
      width: auto;
    }
  }

  .complex-table__body {
    border: 1px solid var(--ko-border);
    border-radius: var(--ko-radius-lg);
    overflow: hidden;

    .el-table {
      border-radius: 0;

      &::before {
        display: none;
      }
    }
  }

  .complex-table__pagination {
    margin-top: 16px;
    @include flex-row(flex-end, center);
  }
}
</style>
