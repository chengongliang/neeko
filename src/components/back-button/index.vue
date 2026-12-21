<template>
  <button
    type="button"
    class="back-button"
    :aria-label="$t('commons.button.return')"
    :title="$t('commons.button.return')"
    @click="jump"
  >
    <i class="el-icon-arrow-left" aria-hidden="true"></i>
  </button>
</template>

<script>
export default {
  name: "BackButton",
  props: {
    path: String,
    name: String,
    to: Object
  },
  methods: {
    jump() {
      const {path, name, to} = this
      if (path) {
        this.$router.push(path)
      }
      if (name) {
        this.$router.push(name)
      }
      if (to) {
        this.$router.push(to)
      }
    }
  }
}
</script>

<style lang="scss">
@import "~@/styles/common/variables";

.back-button {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  width: 30px;
  height: 30px;
  padding: 0;
  margin-right: 10px;
  border-radius: var(--ko-radius-md);
  border: 1px solid var(--ko-border);
  background-color: var(--ko-surface);
  color: var(--ko-ink-2);
  font-size: 15px;
  font-weight: 600;
  cursor: pointer;
  transition: background-color 0.15s ease, border-color 0.15s ease, color 0.15s ease;

  &:hover {
    background-color: var(--ko-primary-soft);
    border-color: var(--ko-primary-border);
    color: var(--ko-primary);
  }

  &:active {
    transform: scale(0.95);
  }
}
</style>
