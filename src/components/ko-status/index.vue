<template>
  <div class="ko-status">
    <button
      v-if="isClickable"
      type="button"
      :class="['ko-status-pill', 'is-clickable', pillTone]"
      @click="getDetail()"
    >
      <i v-if="isSpinning" class="el-icon-loading" aria-hidden="true"></i>
      <span v-else class="ko-status-dot" aria-hidden="true"></span>
      <span>{{ statusLabel }}</span>
      <i class="el-icon-arrow-right ko-status-action-icon" aria-hidden="true"></i>
    </button>

    <span v-else-if="statusLabel" :class="['ko-status-pill', pillTone]">
      <i v-if="isSpinning" class="el-icon-loading" aria-hidden="true"></i>
      <span v-else class="ko-status-dot" aria-hidden="true"></span>
      <span>{{ statusLabel }}</span>
    </span>
  </div>
</template>

<script>
export default {
  name: "KoStatus",
  props: ["status", "content", "other"],
  computed: {
    isSpinning() {
      return ["Initializing", "Upgrading", "Terminating", "Synchronizing", "Creating", "Waiting"].includes(this.status)
    },
    isClickable() {
      if (this.status === "Failed" || this.status === "NotReady" || this.status === "Upgrading") {
        return true
      }
      if (this.status === "Initializing" && this.other !== "host") {
        return true
      }
      if (this.status === "Terminating" && this.other === "bareMetal") {
        return true
      }
      return false
    },
    pillTone() {
      switch (this.status) {
        case "Running":
        case "active":
          return "is-success"
        case "Failed":
        case "NotReady":
        case "passive":
          return "is-danger"
        case "Initializing":
        case "Upgrading":
        case "Creating":
        case "Synchronizing":
          return "is-running"
        case "Terminating":
        case "Waiting":
          return "is-warning"
        default:
          return "is-neutral"
      }
    },
    statusLabel() {
      switch (this.status) {
        case "Running":
          return this.$t("commons.status.running")
        case "Failed":
          return this.$t("commons.status.failed")
        case "NotReady":
          return this.$t("commons.status.not_ready")
        case "Initializing":
          return this.$t("commons.status.initializing")
        case "Upgrading":
          return this.$t("commons.status.upgrading")
        case "Terminating":
          return this.$t("commons.status.terminating")
        case "Synchronizing":
          return this.$t("commons.status.synchronizing")
        case "Creating":
          return this.$t("commons.status.creating")
        case "Waiting":
          return this.$t("commons.status.waiting")
        case "active":
          return this.$t("commons.status.active")
        case "passive":
          return this.$t("commons.status.passive")
        default:
          return this.status || ""
      }
    },
  },
  methods: {
    getDetail() {
      this.$emit("detail")
    },
  },
}
</script>

<style scoped>
</style>
