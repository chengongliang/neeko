<template>
  <div class="task-detail-page">
    <div class="task-detail-header">
      <div class="task-detail-header__left">
        <el-button size="small" icon="el-icon-arrow-left" @click="onBack">{{ $t('commons.button.back') }}</el-button>
        <h3 class="task-detail-title">{{ $t('task.task_detail') }}</h3>
        <span v-if="form.phase === 'SUCCESS'" class="ko-status-pill is-success">
          <span class="ko-status-dot" aria-hidden="true"></span>
          <span>{{ $t(`commons.status.${form.phase}`) }}</span>
        </span>
        <span v-else-if="form.phase === 'FAILED'" class="ko-status-pill is-danger">
          <span class="ko-status-dot" aria-hidden="true"></span>
          <span>{{ $t(`commons.status.${form.phase}`) }}</span>
        </span>
        <span v-else-if="form.phase === 'RUNNING'" class="ko-status-pill is-running">
          <i class="el-icon-loading" aria-hidden="true"></i>
          <span>{{ $t(`commons.status.${form.phase}`) }}</span>
        </span>
      </div>
    </div>

    <div class="task-detail-grid">
      <el-card shadow="never" class="task-card">
        <div slot="header">{{ $t('task.task_detail') }}</div>
        <div class="ko-kv-grid task-meta-grid">
          <div class="ko-kv-item">
            <span class="ko-kv-label">{{ $t('task.name') }}</span>
            <span class="ko-kv-value">{{ form.type ? $t(`task.${form.type}`) : '-' }}</span>
          </div>
          <div class="ko-kv-item">
            <span class="ko-kv-label">{{ $t('task.task_id') }}</span>
            <span class="ko-kv-value ko-mono">
              <span v-if="form.type === 'CLUSTER_VELERO_BACKUP' || form.type === 'CLUSTER_VELERO_RESTORE'">{{ form.id }}</span>
              <el-link v-else type="info" @click="openXterm()">{{ form.id }}</el-link>
            </span>
          </div>
          <div class="ko-kv-item">
            <span class="ko-kv-label">{{ $t('commons.search.time_start') }}</span>
            <span class="ko-kv-value ko-mono">{{ form.startTime | timeStampFormat }}</span>
          </div>
          <div class="ko-kv-item">
            <span class="ko-kv-label">{{ $t('commons.search.time_end') }}</span>
            <span class="ko-kv-value ko-mono">{{ form.endTime ? $options.filters.timeStampFormat(form.endTime) : '-' }}</span>
          </div>
          <div class="ko-kv-item">
            <span class="ko-kv-label">{{ $t('commons.table.spend_time') }}</span>
            <span class="ko-kv-value ko-mono">{{ loadTimeSpend(form.startTime, form.endTime) }}</span>
          </div>
        </div>

        <div v-if="form.message" class="task-error-section">
          <div class="ko-section-heading">{{ formatMsgs.failed ? formatMsgs.name : $t('cluster.detail.event.msg_info') }}</div>
          <div v-if="formatMsgs.type !== 'unFormat'">
            <el-collapse v-model="activeNames">
              <el-collapse-item v-if="formatMsgs.info.msg" title="message" name="1">
                <pre class="ko-log-block">{{ formatMsgs.info.msg }}</pre>
              </el-collapse-item>
              <el-collapse-item v-if="formatMsgs.info.stderr" title="stderr" name="2">
                <pre class="ko-log-block">{{ formatMsgs.info.stderr }}</pre>
              </el-collapse-item>
              <el-collapse-item v-if="formatMsgs.info.stdout" title="stdout" name="3">
                <pre class="ko-log-block">{{ formatMsgs.info.stdout }}</pre>
              </el-collapse-item>
            </el-collapse>
          </div>
          <pre v-else class="ko-log-block">{{ formatMsgs.info | errorFormat }}</pre>
        </div>
      </el-card>

      <el-card shadow="never" class="task-card">
        <div slot="header">{{ $t('task.condition_detail') }}</div>
        <el-timeline v-if="activities.length > 0" class="task-timeline">
          <el-timeline-item
            v-for="(activity, index) in activities"
            :key="index"
            :icon="activity.icon"
            :type="activity.type"
            :color="activity.color"
            :size="activity.size"
            :timestamp="activity.timestamp"
          >
            <div class="timeline-title">{{ activity.content }}</div>
            <div class="timeline-error" v-if="activity.status === 'FAILED' && activity.formatMsgs">
              <div v-if="activity.formatMsgs.failed" class="timeline-error__name">{{ activity.formatMsgs.name }}</div>
              <div v-if="activity.formatMsgs.type !== 'unFormat'">
                <el-collapse v-model="activeNames">
                  <el-collapse-item v-if="activity.formatMsgs.info.msg" title="message" name="1">
                    <pre class="ko-log-block">{{ activity.formatMsgs.info.msg }}</pre>
                  </el-collapse-item>
                  <el-collapse-item v-if="activity.formatMsgs.info.stderr" title="stderr" name="2">
                    <pre class="ko-log-block">{{ activity.formatMsgs.info.stderr }}</pre>
                  </el-collapse-item>
                  <el-collapse-item v-if="activity.formatMsgs.info.stdout" title="stdout" name="3">
                    <pre class="ko-log-block">{{ activity.formatMsgs.info.stdout }}</pre>
                  </el-collapse-item>
                </el-collapse>
              </div>
              <pre v-else class="ko-log-block">{{ activity.formatMsgs.info | errorFormat }}</pre>
            </div>
          </el-timeline-item>
        </el-timeline>
        <div v-else class="timeline-empty">-</div>
      </el-card>
    </div>
  </div>
</template>

<script>
import { openLoggerWithID, getDetailById } from "@/api/cluster/tasks"
import { ansibleErrFormat } from "@/utils/format_ansible_err"
import { formatDate } from "@/utils/format_date"

export default {
  name: "ClusterTaskDetail",
  props: ["id"],
  data() {
    return {
      form: {
        clusterID: "",
        id: "",
        type: "",
        startTime: "",
        endTime: "",
        phase: "SUCCESS",
        message: "",
        details: [],
      },
      formatMsgs: {
        name: "",
        info: {},
        failed: false,
      },
      activeNames: ["1", "2", "3"],
      activities: [],
    }
  },
  methods: {
    openXterm() {
      if (this.form.type.indexOf(" (enable)") !== -1) {
        openLoggerWithID(this.form.clusterID, this.form.id + " (enable)")
        return
      }
      openLoggerWithID(this.form.clusterID, this.form.id)
    },
    onBack() {
      this.$router.push({ name: "ClusterTask" })
    },
    search() {
      getDetailById(this.id).then((data) => {
        this.form = data.tasklogs
        if (this.form.message) {
          this.formatMsgs = ansibleErrFormat(this.form.message)[0]
        }
        this.activities = []
        for (const s of this.form.details || []) {
          let item = {
            type: "primary",
            size: "large",
            status: s.status,
            timestamp: formatDate(new Date(s.startTime * 1000), "yyyy-MM-dd hh:mm:ss"),
          }
          if (s.task !== "FAILED" && s.task !== "REDO") {
            let spendTime = this.loadTimeSpend(new Date(s.startTime), new Date(s.endTime))
            item.content = this.$t("task." + s.task) + " (" + spendTime + ")"
          } else {
            item.content = this.$t("task." + s.task)
          }
          switch (s.status) {
            case "RUNNING":
              item.icon = "el-icon-loading"
              item.color = "#D97706"
              break
            case "FAILED":
              item.icon = "el-icon-close"
              item.color = "#DC2626"
              item.formatMsgs = ansibleErrFormat(s.message)[0]
              break
            case "SUCCESS":
              item.icon = "el-icon-check"
              item.color = "#16A34A"
              break
          }
          this.activities.push(item)
        }
      })
    },
    loadTimeSpend(start, end) {
      if (end == 0) {
        return "-"
      }
      return end - start + " s"
    },
  },
  created() {
    this.search()
  },
}
</script>
<style scoped lang="scss">
.task-detail-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  margin-bottom: 16px;
}

.task-detail-header__left {
  display: flex;
  align-items: center;
  gap: 12px;
}

.task-detail-title {
  margin: 0;
  font-size: 16px;
  font-weight: 600;
  color: var(--ko-ink-1);
}

.task-detail-grid {
  display: grid;
  grid-template-columns: minmax(0, 1fr) minmax(0, 1.15fr);
  gap: 16px;
  align-items: start;

  @media (max-width: 1024px) {
    grid-template-columns: 1fr;
  }
}

.task-meta-grid {
  grid-template-columns: 1fr;
}

.task-error-section {
  margin-top: 16px;
}

.task-timeline {
  padding-left: 6px;
}

.timeline-title {
  font-weight: 500;
  color: var(--ko-ink-1);
  margin-bottom: 4px;
}

.timeline-error {
  margin-top: 8px;
}

.timeline-error__name {
  font-size: 12px;
  font-weight: 600;
  color: var(--ko-danger);
  margin-bottom: 6px;
}

.timeline-empty {
  color: var(--ko-ink-3);
  text-align: center;
  padding: 24px 0;
}
</style>
