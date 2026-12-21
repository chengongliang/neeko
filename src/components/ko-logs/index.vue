<template>
  <div class="ko-logs" v-loading="detailLoading" :element-loading-text="$t('task.condition_loading')" element-loading-spinner="el-icon-loading">
    <div class="ko-logs__summary" v-if="!detailLoading">
      <div class="ko-logs__summary-left">
        <span :class="['ko-status-pill', phaseTone]">
          <i v-if="isRunningPhase" class="el-icon-loading" aria-hidden="true"></i>
          <span v-else class="ko-status-dot" aria-hidden="true"></span>
          <span>{{ phaseLabel }}</span>
        </span>
        <span class="ko-logs__cluster ko-mono" v-if="clusterName">{{ clusterName }}</span>
        <span class="ko-logs__type" v-if="log.type">{{ log.type }}</span>
      </div>
      <div class="ko-logs__progress ko-mono" v-if="log.details && log.details.length > 0">
        {{ completedCount }} / {{ log.details.length }}
      </div>
    </div>

    <div class="ko-logs__body" :style="{ maxHeight: dialogHeight }">
      <el-scrollbar style="height: 100%">
        <div v-if="log.details && log.details.length === 0 && log.message" class="ko-logs__raw-msg">
          {{ log.message | errorFormat }}
        </div>

        <div class="ko-logs__timeline" v-if="log.details && log.details.length > 0">
          <div
            v-for="(detail, stepIdx) in log.details"
            :key="detail.task + '-' + stepIdx"
            :class="['log-step', stepClass(detail.status)]"
          >
            <div class="log-step__indicator">
              <i :class="loadStepIcon(detail.status)" aria-hidden="true"></i>
            </div>
            <div class="log-step__content">
              <div class="log-step__head">
                <span class="log-step__title">{{ formatTaskTitle(detail.task) }}</span>
                <span :class="['ko-status-pill', stepPillTone(detail.status)]">
                  <span>{{ stepStatusText(detail.status) }}</span>
                </span>
              </div>

              <el-collapse
                v-if="detail.status === 'FAILED' && detail.formatMsgs && detail.formatMsgs.length > 0"
                accordion
                v-model="activeCollapse"
                class="log-step__collapse"
              >
                <el-collapse-item :name="index" v-for="(item, index) in detail.formatMsgs" :key="index">
                  <template slot="title">
                    <span class="log-err-target ko-mono">{{ item.name }}</span>
                  </template>
                  <div v-if="item.type !== 'unFormat'" class="log-err-details">
                    <div v-if="item.info.cmd" class="log-code-block">
                      <div class="log-code-block__label">cmd</div>
                      <pre class="log-code-block__pre">{{ item.info.cmd }}</pre>
                    </div>
                    <div v-if="item.info.msg" class="log-code-block">
                      <div class="log-code-block__label">message</div>
                      <pre class="log-code-block__pre">{{ item.info.msg }}</pre>
                    </div>
                    <div v-if="item.info.stderr" class="log-code-block">
                      <div class="log-code-block__label">stderr</div>
                      <pre class="log-code-block__pre is-error">{{ item.info.stderr }}</pre>
                    </div>
                    <div v-if="item.info.stdout" class="log-code-block">
                      <div class="log-code-block__label">stdout</div>
                      <pre class="log-code-block__pre">{{ item.info.stdout }}</pre>
                    </div>
                  </div>
                  <div v-else class="log-code-block">
                    <div class="log-code-block__label">info</div>
                    <pre class="log-code-block__pre is-error">{{ item.info | errorFormat }}</pre>
                  </div>
                </el-collapse-item>
              </el-collapse>
            </div>
          </div>
        </div>
      </el-scrollbar>
    </div>

    <div class="ko-logs__footer" v-if="!detailLoading && (log.phase === 'FAILED' || (log.phase !== 'NotReady' && showLogs))">
      <el-button size="small" v-if="log.phase !== 'NotReady' && showLogs" icon="el-icon-document" @click="goForLogs()">
        {{ $t("commons.button.log") }}
      </el-button>
      <el-button size="small" type="primary" v-if="log.phase === 'FAILED'" icon="el-icon-refresh-right" @click="onRetry()">
        {{ $t("commons.button.retry") }}
      </el-button>
    </div>
  </div>
</template>

<script>
import { getNodeByName } from "@/api/cluster/node"
import { getClusterStatus } from "@/api/cluster"
import { openLoggerWithName } from "@/api/cluster/tasks"
import { isJson } from "@/utils/validate"

export default {
  name: "KoLogs",
  props: {
    operation: String,
    clusterName: String,
    nodeName: String,
    errMsg: String,
  },
  data() {
    return {
      timer: null,
      timer2: null,
      detailLoading: true,
      clusterId: "",
      showLogs: true,
      log: {
        type: "",
        phase: "",
        message: "",
        details: [],
      },
      activeName: 1,
      activeCollapse: 0,
      dialogHeight: "420px",
    }
  },
  computed: {
    completedCount() {
      return (this.log.details || []).filter((d) => d.status === "SUCCESS").length
    },
    isRunningPhase() {
      return ["RUNNING", "Waiting", "Terminating"].includes(this.log.phase)
    },
    phaseTone() {
      if (this.log.phase === "SUCCESS") return "is-success"
      if (this.log.phase === "FAILED" || this.log.phase === "Failed" || this.log.phase === "NotReady") return "is-danger"
      if (this.isRunningPhase) return "is-running"
      return "is-neutral"
    },
    phaseLabel() {
      if (this.log.phase === "NotReady") return this.$t("commons.status.not_ready")
      if (this.log.phase === "FAILED" || this.log.phase === "Failed") return this.$t("commons.status.FAILED")
      if (this.log.phase === "SUCCESS") return this.$t("commons.status.SUCCESS")
      if (this.log.phase === "RUNNING") return this.$t("commons.status.RUNNING")
      if (this.log.phase === "Waiting") return this.$t("commons.status.waiting")
      return this.log.phase || "-"
    },
  },
  methods: {
    loadStepIcon(status) {
      switch (status) {
        case "SUCCESS":
          return "el-icon-check"
        case "FAILED":
          return "el-icon-close"
        case "RUNNING":
          return "el-icon-loading"
        default:
          return "el-icon-more"
      }
    },
    stepClass(status) {
      if (status === "SUCCESS") return "is-success"
      if (status === "FAILED") return "is-failed"
      if (status === "RUNNING") return "is-running"
      return "is-pending"
    },
    stepPillTone(status) {
      if (status === "SUCCESS") return "is-success"
      if (status === "FAILED") return "is-danger"
      if (status === "RUNNING") return "is-running"
      return "is-neutral"
    },
    stepStatusText(status) {
      if (status === "SUCCESS") return this.$t("commons.status.SUCCESS")
      if (status === "FAILED") return this.$t("commons.status.FAILED")
      if (status === "RUNNING") return this.$t("commons.status.RUNNING")
      return this.$t("commons.status.waiting")
    },
    formatTaskTitle(task) {
      if (!task) {
        return ""
      }
      if (this.$te("task." + task)) {
        return this.$t("task." + task)
      }
      const sepIndex = task.indexOf(":")
      if (sepIndex > 0) {
        const prefix = task.slice(0, sepIndex)
        const target = task.slice(sepIndex + 1)
        if (this.$te("task." + prefix)) {
          return `${this.$t("task." + prefix)} (${target})`
        }
      }
      return task
    },
    goForLogs() {
      openLoggerWithName(this.clusterName, this.log.id)
    },
    onRetry() {
      if (this.log.details.length !== 0) {
        this.log.details[this.log.details.length - 1].status = "Unknown"
      } else {
        this.detailLoading = true
      }
      this.log.phase = "Waiting"
      switch (this.log.type) {
        case "CLUSTER_NODE_EXTEND":
          this.$emit("retry", this.log.type, this.log.id)
          break
        case "CLUSTER_NODE_SHRINK":
          this.$emit("retry", this.log.type)
          break
        case "CLUSTER_CREATE":
          this.$emit("retry", this.log.type)
          break
        case "CLUSTER_UPGRADE":
          this.$emit("retry", this.log.type)
          break
        case "CLUSTER_RUNTIME_MIGRATE":
          this.$emit("retry", this.log.type)
          break
      }
    },
    getStatus() {
      this.dialogHeight = "440px"
      switch (this.operation) {
        case "waiting-poll":
          getClusterStatus(this.clusterName).then((data) => {
            if (!data.tasklogs.details && data.tasklogs.phase === "FAILED") {
              this.detailLoading = false
              this.showLogs = false
              this.log = {
                phase: "Failed",
                message: this.errMsg,
                details: [{ task: "CreateHost", formatMsgs: [{ name: this.clusterName, info: this.errMsg, type: "unFormat", failed: true }], status: "FAILED", message: this.errMsg }],
              }
              return
            }
            if (data.tasklogs.details.length !== 0) {
              this.detailLoading = false
            }
            this.handleResponse(data.tasklogs)
            this.dialogPolling()
          })
          break
        case "not-ready": {
          this.dialogHeight = "300px"
          this.detailLoading = false
          this.showLogs = false
          this.log = {
            phase: "NotReady",
            message: this.errMsg,
            details: [{ task: "CheckAPIStatus", formatMsgs: [{ name: this.clusterName, info: this.errMsg, type: "unFormat", failed: true }], status: "FAILED", message: this.errMsg }],
          }
          break
        }
      }
    },
    dialogPolling2() {
      this.timer2 = setInterval(() => {
        if (this.log.details.length !== 0 || this.log.phase === "Failed") {
          this.detailLoading = false
        }
        if (this.log.phase === "Terminating") {
          getNodeByName(this.clusterName, this.nodeName)
            .then((data) => {
              this.log = data
              if (this.log.phase !== data.status) {
                this.log.phase = data.status
              }
              if (data.status === "Failed") {
                this.dialogHeight = "420px"
                this.log.message = data.message
              }
            })
            .catch(() => {
              clearInterval(this.timer2)
              this.timer2 = null
              this.$emit("cancle")
            })
        }
      }, 5000)
    },
    dialogPolling() {
      this.timer = setInterval(() => {
        if (this.log.details.length !== 0 || this.log.phase === "FAILED") {
          this.detailLoading = false
        }
        if (this.log.phase !== "FAILED" && this.log.phase !== "SUCCESS") {
          getClusterStatus(this.clusterName)
            .then((data) => {
              this.handleResponse(data.tasklogs)
            })
            .catch(() => {
              clearInterval(this.timer)
              this.timer = null
              this.$emit("cancle")
            })
        } else {
          this.activeName = this.log.details.length + 1
        }
      }, 5000)
    },
    handleResponse(data) {
      this.log = data
      this.activeName = data.details.length + 1
      if (this.log.phase !== data.phase) {
        this.log.phase = data.phase
      }
      for (const detail of this.log.details) {
        detail.formatMsgs = []
        if (detail.status === "FAILED") {
          detail.formatMsgs = this.handleErrMsg(detail.message)
        }
      }
    },
    handleErrMsg(str) {
      let formatMsgs = []
      if (!isJson(str)) {
        return [{ name: "Error Message", info: str, failed: false, type: "unFormat" }]
      }
      var json1 = JSON.parse(str)
      for (const key in json1) {
        var itemMsg = { name: "", info: {}, failed: false }
        itemMsg.name = key
        if (isJson(json1[key])) {
          var json2 = JSON.parse(json1[key])
          itemMsg.info = json2
          if (itemMsg.info.msg) {
            itemMsg.info.msg = itemMsg.info.msg.replace(/\t/g, "").trim()
          }
          if (itemMsg.info.stdout) {
            itemMsg.info.stdout = itemMsg.info.stdout.replace(/\t/g, "").trim()
          }
          if (itemMsg.info.stderr) {
            itemMsg.info.stderr = itemMsg.info.stderr.replace(/\t/g, "").trim()
          }
          if (itemMsg.info.unreachable) {
            itemMsg.failed = true
          } else {
            itemMsg.failed = json2.failed
          }
        } else {
          itemMsg.type = "unFormat"
          itemMsg.info = json1[key]
        }
        if (itemMsg.info.length !== 0) {
          formatMsgs.push(itemMsg)
        }
      }
      return formatMsgs
    },
  },
  created() {
    this.getStatus()
  },
  destroyed() {
    clearInterval(this.timer)
    clearInterval(this.timer2)
    this.timer = null
    this.timer2 = null
  },
}
</script>

<style lang="scss" scoped>
.ko-logs {
  min-height: 200px;

  &__summary {
    display: flex;
    align-items: center;
    justify-content: space-between;
    padding: 10px 14px;
    margin-bottom: 14px;
    border-radius: var(--ko-radius-lg);
    background-color: var(--ko-surface-subtle);
    border: 1px solid var(--ko-border);
  }

  &__summary-left {
    display: flex;
    align-items: center;
    gap: 10px;
    flex-wrap: wrap;
  }

  &__cluster {
    font-size: 13px;
    font-weight: 600;
    color: var(--ko-ink-1);
  }

  &__type {
    font-size: 12px;
    color: var(--ko-ink-3);
  }

  &__progress {
    font-size: 12px;
    font-weight: 600;
    color: var(--ko-ink-2);
  }

  &__body {
    overflow-y: auto;
    padding-right: 4px;
  }

  &__raw-msg {
    padding: 12px 14px;
    border-radius: var(--ko-radius-md);
    background-color: var(--ko-danger-soft);
    border: 1px solid var(--ko-danger-border);
    color: #991B1B;
    font-family: var(--ko-font-mono);
    font-size: 12px;
    white-space: pre-wrap;
  }

  &__timeline {
    display: flex;
    flex-direction: column;
    gap: 10px;
  }

  &__footer {
    display: flex;
    justify-content: flex-end;
    gap: 10px;
    margin-top: 16px;
    padding-top: 14px;
    border-top: 1px solid var(--ko-border);
  }
}

.log-step {
  display: flex;
  align-items: flex-start;
  gap: 12px;
  padding: 12px 14px;
  border-radius: var(--ko-radius-lg);
  border: 1px solid var(--ko-border);
  background-color: var(--ko-surface);

  &.is-failed {
    border-color: var(--ko-danger-border);
    background-color: #FFFBFB;
  }

  &.is-running {
    border-color: var(--ko-primary-border);
    background-color: #F8FAFF;
  }

  &__indicator {
    width: 24px;
    height: 24px;
    border-radius: 50%;
    display: inline-flex;
    align-items: center;
    justify-content: center;
    font-size: 12px;
    font-weight: 700;
    flex-shrink: 0;
    margin-top: 1px;
    background-color: var(--ko-info-soft);
    color: var(--ko-ink-3);
  }

  &.is-success &__indicator {
    background-color: var(--ko-success-soft);
    color: var(--ko-success-icon);
    border: 1px solid var(--ko-success-border);
  }

  &.is-failed &__indicator {
    background-color: var(--ko-danger-soft);
    color: var(--ko-danger-icon);
    border: 1px solid var(--ko-danger-border);
  }

  &.is-running &__indicator {
    background-color: var(--ko-primary-soft);
    color: var(--ko-primary);
    border: 1px solid var(--ko-primary-border);
  }

  &__content {
    flex: 1;
    min-width: 0;
  }

  &__head {
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 12px;
  }

  &__title {
    font-size: 13.5px;
    font-weight: 600;
    color: var(--ko-ink-1);
    word-break: break-word;
  }

  &__collapse {
    margin-top: 10px;
    border-radius: var(--ko-radius-md);
    border: 1px solid var(--ko-border);
    overflow: hidden;

    ::v-deep .el-collapse-item__header {
      height: 36px;
      line-height: 36px;
      padding: 0 12px;
      background-color: var(--ko-surface-subtle);
      font-size: 12.5px;
    }

    ::v-deep .el-collapse-item__content {
      padding: 12px;
    }
  }
}

.log-err-target {
  font-weight: 600;
  color: var(--ko-danger);
}

.log-code-block + .log-code-block {
  margin-top: 10px;
}

.log-code-block {
  &__label {
    font-size: 11px;
    font-weight: 600;
    text-transform: uppercase;
    letter-spacing: 0.04em;
    color: var(--ko-ink-3);
    margin-bottom: 4px;
  }

  &__pre {
    margin: 0;
    padding: 10px 12px;
    border-radius: var(--ko-radius-md);
    background-color: #0F172A;
    color: #E2E8F0;
    font-family: var(--ko-font-mono);
    font-size: 12px;
    line-height: 1.55;
    white-space: pre-wrap;
    word-break: break-word;

    &.is-error {
      color: #FCA5A5;
    }
  }
}
</style>
