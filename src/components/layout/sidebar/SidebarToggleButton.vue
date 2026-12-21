<template>
  <button
    type="button"
    class="sidebar-toggle-button"
    :aria-label="sidebar.opened ? 'Collapse navigation' : 'Expand navigation'"
    :aria-expanded="String(sidebar.opened)"
    @click="toggle"
  >
    <i :class="icon" aria-hidden="true"></i>
  </button>
</template>

<script>
import {mapGetters} from "vuex";

export default {
  name: "SidebarToggleButton",
  methods: {
    toggle() {
      this.$store.dispatch('app/toggleSideBar');
    }
  },
  computed: {
    ...mapGetters([
      'sidebar'
    ]),
    icon() {
      return this.sidebar.opened ? "el-icon-s-fold" : "el-icon-s-unfold"
    },
  }
}
</script>

<style lang="scss" scoped>
.sidebar-toggle-button {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  width: 34px;
  height: 34px;
  padding: 0;
  border-radius: var(--ko-radius-md);
  border: 1px solid var(--ko-border);
  background-color: var(--ko-surface);
  color: var(--ko-ink-2);
  font-size: 17px;
  cursor: pointer;
  transition: background-color 0.15s ease, border-color 0.15s ease, color 0.15s ease;

  &:hover {
    background-color: var(--ko-surface-subtle);
    border-color: var(--ko-border-strong);
    color: var(--ko-ink-1);
  }
}
</style>
