<template>
  <div>
    <complex-table :header="$t('cluster.detail.backup.backup_list')" @search="search" :data="logs" :pagination-config="paginationConfig">
      <el-table-column :label="$t('commons.table.type')" min-width="100" prop="type" fix>
        <template v-slot:default="{row}">
          {{ $t("cluster.detail.backup." + row.type) }}
        </template>
      </el-table-column>
      <el-table-column :label="$t('cluster.detail.security.start_time')" width="160" prop="startTime" fix>
        <template v-slot:default="{row}">
          <span class="ko-time-cell">{{ row.startTime | timeStampFormat }}</span>
        </template>
      </el-table-column>
      <el-table-column :label="$t('cluster.detail.security.end_time')" width="160" prop="endTime" fix>
        <template v-slot:default="{row}">
          <span v-if="row.endTime === 0" class="ko-time-cell">-</span>
          <span v-else class="ko-time-cell">{{ row.endTime | timeStampFormat }}</span>
        </template>
      </el-table-column>
      <el-table-column :label="$t('commons.table.status')" width="144" prop="phase" fix>
        <template v-slot:default="{row}">
          <div v-if="row.phase === 'FAILED'">
            <el-popover placement="left-start" :title="$t('cluster.detail.backup.detail')" width="320" trigger="click" :content="row.message">
              <button slot="reference" type="button" class="ko-status-pill is-danger is-clickable">
                <span class="ko-status-dot" aria-hidden="true"></span>
                <span>{{ $t("commons.status.failed") }}</span>
                <i class="el-icon-arrow-right ko-status-action-icon" aria-hidden="true"></i>
              </button>
            </el-popover>
          </div>
          <span v-else-if="row.phase === 'WAITING'" class="ko-status-pill is-neutral">
            <i class="el-icon-loading" aria-hidden="true"></i>
            <span>{{ $t("commons.status.waiting") }}</span>
          </span>
          <button v-else-if="row.phase === 'Running'" type="button" class="ko-status-pill is-running is-clickable" @click="openXterm(row)">
            <i class="el-icon-loading" aria-hidden="true"></i>
            <span>{{ $t("commons.status.running") }}</span>
            <i class="el-icon-arrow-right ko-status-action-icon" aria-hidden="true"></i>
          </button>
          <span v-else-if="row.phase === 'SUCCESS'" class="ko-status-pill is-success">
            <span class="ko-status-dot" aria-hidden="true"></span>
            <span>{{ $t("commons.status.success") }}</span>
          </span>
          <span v-else class="ko-status-pill is-neutral">{{ row.phase }}</span>
        </template>
      </el-table-column>
      <el-table-column :label="$t('cluster.detail.log.time')" width="160">
        <template v-slot:default="{row}">
          <span class="ko-time-cell">{{ row.createdAt | datetimeFormat }}</span>
        </template>
      </el-table-column>
    </complex-table>
  </div>
</template>
    
<script>
import ComplexTable from "@/components/complex-table"
import { getBackupLogs } from "@/api/cluster/tasks"

export default {
  name: "BackupLogs",
  components: { ComplexTable },
  data() {
    return {
      logs: [],
      clusterName: "",
      paginationConfig: {
        currentPage: 1,
        pageSize: 10,
        total: 0,
      },
    }
  },
  methods: {
    search() {
      const { currentPage, pageSize } = this.paginationConfig
      getBackupLogs(currentPage, pageSize, this.clusterName).then((data) => {
        if (data) {
          this.logs = data.items
          this.paginationConfig.total = data.total
        }
      })
    },
  },
  mounted() {
    this.clusterName = this.$route.params.name
    this.search()
  },
}
</script>
    
<style>
</style>