<template>
  <div>
    <complex-table :key="refresh" :data="data" :pagination-config="paginationConfig" @search="search" v-loading="loading" :fit="true">
      <template #header>
        <el-button-group>
          <el-tooltip effect="dark" :content="$t('task.cluster_task_help')" placement="bottom-start">
            <el-button size="small" :type="searchForm.logtype === 'cluster' ? 'primary' : 'default'" icon="el-icon-tickets" @click="switchLogType('cluster')">{{ $t('task.cluster_task') }}</el-button>
          </el-tooltip>
          <el-tooltip effect="dark" :content="$t('task.component_task_help')" placement="bottom-start">
            <el-button size="small" :type="searchForm.logtype === 'component' ? 'primary' : 'default'" icon="el-icon-document-copy" @click="switchLogType('component')">{{ $t('task.component_task') }}</el-button>
          </el-tooltip>
        </el-button-group>
      </template>

      <el-table-column sortable prop="tasklogs.type" v-if="searchForm.logtype === 'cluster'" min-width="200" :label="$t('cluster.detail.tag.task')">
        <template v-slot:default="{row}">
          <el-link type="info" @click="getDetailInfo(row)">{{ $t(`task.${row.tasklogs.type}`) }}</el-link>
        </template>
      </el-table-column>
      <el-table-column sortable prop="tasklogs.type" v-if="searchForm.logtype !== 'cluster'" min-width="200" :label="$t('cluster.detail.tag.task')">
        <template v-slot:default="{row}">
          <el-link type="info" @click="openXterm(row)">{{ loadName(row) }}</el-link>
        </template>
      </el-table-column>
      <el-table-column sortable prop="tasklogs.phase" :label="$t('commons.table.status')" width="144">
        <template v-slot:default="{row}">
          <button v-if="row.tasklogs.phase === 'FAILED'" type="button" class="ko-status-pill is-danger is-clickable" @click="getStatus(row)">
            <span class="ko-status-dot" aria-hidden="true"></span>
            <span>{{ $t("commons.status.FAILED") }}</span>
            <i class="el-icon-arrow-right ko-status-action-icon" aria-hidden="true"></i>
          </button>
          <span v-else-if="row.tasklogs.phase === 'SUCCESS'" class="ko-status-pill is-success">
            <span class="ko-status-dot" aria-hidden="true"></span>
            <span>{{ $t("commons.status.SUCCESS") }}</span>
          </span>
          <span v-else-if="row.tasklogs.phase === 'RUNNING'" class="ko-status-pill is-running">
            <i class="el-icon-loading" aria-hidden="true"></i>
            <span>{{ $t("commons.status.RUNNING") }}</span>
          </span>
          <span v-else class="ko-status-pill is-neutral">{{ row.tasklogs.phase }}</span>
        </template>
      </el-table-column>
      <el-table-column sortable :label="$t('commons.search.time_start')" prop="tasklogs.startTime" width="160">
        <template v-slot:default="{row}">
          <span class="ko-time-cell">{{ row.tasklogs.startTime | timeStampFormat }}</span>
        </template>
      </el-table-column>
      <el-table-column sortable :label="$t('commons.search.time_end')" prop="tasklogs.endTime" width="160">
        <template v-slot:default="{row}">
          <span v-if="row.tasklogs.endTime === 0" class="ko-time-cell">-</span>
          <span v-else class="ko-time-cell">{{ row.tasklogs.endTime | timeStampFormat }}</span>
        </template>
      </el-table-column>
      <el-table-column sortable :sort-method="sortFunc" :label="$t('commons.table.spend_time')" width="110">
        <template v-slot:default="{row}">
          <span class="ko-code-inline">{{ loadTimeSpend(row.tasklogs.startTime, row.tasklogs.endTime) }}</span>
        </template>
      </el-table-column>
    </complex-table>

    <el-dialog :title="$t('commons.button.error_msg')" width="680px" :visible.sync="dialogVisible" append-to-body>
      <template slot="title">
        <span class="el-dialog__title">{{ formatMsgs.failed ? formatMsgs.name : $t('commons.button.error_msg') }}</span>
      </template>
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
      <div v-else>
        <pre class="ko-log-block">{{ formatMsgs.info | errorFormat }}</pre>
      </div>
      <div slot="footer" class="dialog-footer">
        <el-button size="small" @click="dialogVisible = false">{{ $t("commons.button.close") }}</el-button>
      </div>
    </el-dialog>
  </div>
</template>

<script>
import { getTasks } from "@/api/cluster/tasks"
import ComplexTable from "@/components/complex-table"
import { openLoggerWithID } from "@/api/cluster/tasks"
import { ansibleErrFormat } from "@/utils/format_ansible_err"
import { sortCommon } from "@/utils/sort"

export default {
  name: "ClusterTask",
  components: { ComplexTable },
  data() {
    return {
      sortFunc: sortCommon,
      paginationConfig: {
        currentPage: 1,
        pageSize: 10,
        total: 0,
      },
      clusterName: "",
      searchForm: {
        logtype: "cluster",
      },
      data: [],
      loading: false,
      refresh: false,
      dialogVisible: false,
      formatMsgs: {
        name: "",
        info: {},
        failed: false,
      },
      activeNames: ["1", "2", "3"],
    }
  },
  methods: {
    switchLogType(type) {
      if (this.searchForm.logtype === type) {
        return
      }
      this.searchForm.logtype = type
      this.paginationConfig.currentPage = 1
      this.search()
    },
    search(type) {
      if (type === "cluster" || type === "component") {
        this.searchForm.logtype = type
      }
      this.loading = true
      const { currentPage, pageSize } = this.paginationConfig
      getTasks(currentPage, pageSize, this.clusterName, this.searchForm.logtype)
        .then((data) => {
          this.loading = false
          this.data = data.items || []
          this.paginationConfig.total = data.total || 0
          this.refresh = !this.refresh
        })
        .catch(() => {
          this.loading = false
        })
    },
    openXterm(row) {
      if (row.tasklogs.type.indexOf(" (enable)") !== -1) {
        openLoggerWithID(row.tasklogs.clusterID, row.tasklogs.id + " (enable)")
        return
      }
      openLoggerWithID(row.tasklogs.clusterID, row.tasklogs.id)
    },
    getStatus(row) {
      this.formatMsgs = ansibleErrFormat(row.tasklogs.message)[0]
      this.dialogVisible = true
    },
    getDetailInfo(row) {
      this.$router.push({ name: "ClusterTaskDetail", params: { id: row.tasklogs.id } })
    },
    loadTimeSpend(start, end) {
      if (end == 0) {
        return "-"
      }
      return end - start + " s"
    },
    loadName(task) {
      if (task.tasklogs.type.indexOf("disable") !== -1) {
        if (task.tasklogs.type.indexOf("storage") !== -1) {
          return this.$t("message.title.CLUSTER_DISABLE_PROVISIONER") + " [ " + task.name + " ]"
        } else {
          return this.$t("message.title.CLUSTER_DISABLE_COMPONENT") + " [ " + task.name + " ]"
        }
      } else {
        if (task.tasklogs.type.indexOf("storage") !== -1) {
          return this.$t("message.title.CLUSTER_ENABLE_PROVISIONER") + " [ " + task.name + " ]"
        } else {
          return this.$t("message.title.CLUSTER_ENABLE_COMPONENT") + " [ " + task.name + " ]"
        }
      }
    },
  },
  created() {
    this.clusterName = this.$route.params.name
    this.search()
  },
}
</script>
<style scoped lang="scss">
</style>
