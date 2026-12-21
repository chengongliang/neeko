<template>
  <div>
    <complex-table v-loading="loading" :data="data" @search="search" :pagination-config="paginationConfig">
      <template #header>
        <div class="ko-toolbar-actions">
          <el-button size="small" type="primary" icon="el-icon-plus" :disabled="submitLoading" @click="dialogCreateVisible = true">
            {{ $t('commons.button.create') }}
          </el-button>
        </div>
      </template>

      <el-table-column sortable label="ID" min-width="136" show-overflow-tooltip prop="id" fix>
        <template v-slot:default="{row}">
          <el-link class="ko-mono" :disabled="!(row.status === 'Success')" type="info" @click="cisDetail(row.id)">{{ row.id }}</el-link>
        </template>
      </el-table-column>

      <el-table-column sortable label="PASS" width="76" prop="totalPass" fix>
        <template v-slot:default="{row}">
          <el-tag size="mini" class="cis-count-tag" effect="plain" type="success" @click="cisDetail(row.id, 'PASS')">
            {{ row.totalPass }}
          </el-tag>
        </template>
      </el-table-column>

      <el-table-column sortable label="INFO" width="74" prop="totalInfo" fix>
        <template v-slot:default="{row}">
          <el-tag size="mini" class="cis-count-tag" effect="plain" type="info" @click="cisDetail(row.id, 'INFO')">
            {{ row.totalInfo }}
          </el-tag>
        </template>
      </el-table-column>
      <el-table-column sortable label="WARN" width="84" prop="totalWarn" fix>
        <template v-slot:default="{row}">
          <el-tag size="mini" class="cis-count-tag" effect="plain" type="warning" @click="cisDetail(row.id, 'WARN')">
            {{ row.totalWarn }}
          </el-tag>
        </template>
      </el-table-column>
      <el-table-column sortable label="FAIL" width="74" prop="totalFail" fix>
        <template v-slot:default="{row}">
          <el-tag size="mini" class="cis-count-tag" effect="plain" type="danger" @click="cisDetail(row.id, 'FAIL')">
            {{ row.totalFail }}
          </el-tag>
        </template>
      </el-table-column>
      <el-table-column sortable :label="$t('cluster.detail.security.start_time')" width="148" prop="startTime" fix>
        <template v-slot:default="{row}">
          <span class="ko-time-cell">{{ row.startTime | datetimeFormat }}</span>
        </template>
      </el-table-column>
      <el-table-column sortable :label="$t('cluster.detail.security.end_time')" width="148" prop="endTime" fix>
        <template v-slot:default="{row}">
          <span v-if="row.status !== 'Running'" class="ko-time-cell">{{ row.endTime | datetimeFormat }}</span>
          <span v-else class="ko-time-cell">-</span>
        </template>
      </el-table-column>
      <el-table-column sortable :label="$t('commons.table.status')" width="108" prop="status" fix>
        <template v-slot:default="{row}">
          <span v-if="row.status === 'Success'" class="ko-status-pill is-success">
            <span class="ko-status-dot" aria-hidden="true"></span>
            <span>{{ row.status }}</span>
          </span>
          <span v-else-if="row.status === 'Running'" class="ko-status-pill is-running">
            <i class="el-icon-loading" aria-hidden="true"></i>
            <span>{{ row.status }}</span>
          </span>
          <button v-else-if="row.status === 'Failed'" type="button" class="ko-status-pill is-danger is-clickable" @click="openErrorDialog(row)">
            <span class="ko-status-dot" aria-hidden="true"></span>
            <span>{{ row.status }}</span>
            <i class="el-icon-arrow-right ko-status-action-icon" aria-hidden="true"></i>
          </button>
          <span v-else class="ko-status-pill is-neutral">{{ row.status }}</span>
        </template>
      </el-table-column>

      <fu-table-operations :buttons="buttons" :label="$t('commons.table.action')" width="68" fix />
    </complex-table>

    <el-dialog :title="$t('cluster.detail.security.create_task')" width="460px" :visible.sync="dialogCreateVisible" append-to-body>
      <el-form label-position="left" :model="createForm" ref="createForm" label-width="110px">
        <el-form-item :label="$t('cluster.scan_policy')">
          <el-select style="width: 100%" v-model="createForm.policy" :placeholder="$t('commons.validate.select')">
            <el-option v-for="item in policyOptions" :key="item.value" :label="item.label" :value="item.value"></el-option>
          </el-select>
        </el-form-item>
      </el-form>
      <span slot="footer" class="dialog-footer">
        <el-button @click="dialogCreateVisible = false">{{ $t('commons.button.cancel') }}</el-button>
        <el-button type="primary" :loading="submitLoading" @click="cisCreate">{{ $t('commons.button.submit') }}</el-button>
      </span>
    </el-dialog>

    <el-dialog :title="$t('commons.button.error_msg')" width="600px" :visible.sync="dialogErrorVisible" append-to-body>
      <pre class="ko-log-block">{{ currentError || '-' }}</pre>
      <span slot="footer" class="dialog-footer">
        <el-button @click="dialogErrorVisible = false">{{ $t('commons.button.close') }}</el-button>
      </span>
    </el-dialog>

    <el-dialog :title="$t('cluster.detail.security.cis_result')" width="86%" :visible.sync="dialogDetailVisible" append-to-body>
      <div class="cis-detail-layout">
        <div class="cis-sidebar">
          <div class="ko-kv-grid cis-meta-grid">
            <div class="ko-kv-item"><span class="ko-kv-label">{{ $t('cluster.cluster') + $t('cluster.creation.name') }}</span><span class="ko-kv-value">{{ taskInfo.clusterName }}</span></div>
            <div class="ko-kv-item"><span class="ko-kv-label">{{ $t('cluster.cluster') + $t('cluster.creation.version') }}</span><span class="ko-kv-value ko-mono">{{ taskInfo.clusterVersion }}</span></div>
            <div class="ko-kv-item"><span class="ko-kv-label">{{ $t('cluster.scan_policy') }}</span><span class="ko-kv-value ko-mono">{{ taskInfo.policy }}</span></div>
            <div class="ko-kv-item"><span class="ko-kv-label">{{ $t('commons.table.create_time') }}</span><span class="ko-kv-value ko-mono">{{ taskInfo.createdAt | datetimeFormat }}</span></div>
          </div>
          <div id="chart" class="cis-chart"></div>
        </div>
        <div class="cis-content">
          <div class="cis-filter-bar">
            <el-select @change="onFilterChange" v-model="levelFilter" multiple size="small" placeholder="Filter by status (PASS / INFO / WARN / FAIL)" class="cis-filter-select">
              <el-option v-for="item in filterOptions" :key="item.value" :label="item.key" :value="item.value"></el-option>
            </el-select>
            <el-button type="primary" plain size="small" icon="el-icon-download" @click="onDownloadReport(taskInfo.id)">YAML</el-button>
          </div>

          <div class="cis-results-scroll">
            <div v-for="(node, index) in nodeList" :key="index">
              <div v-if="!hiddenNode(node)" class="cis-control-group">
                <h3 class="cis-group-title">{{ node.text }}</h3>
                <div v-for="(test, tIdx) in node.tests" :key="tIdx">
                  <div v-if="test.results.length > 0" class="cis-section">
                    <h4 class="cis-section-title">{{ test.section }} {{ test.desc }}</h4>
                    <el-table :data="test.results" size="small" border style="width: 100%">
                      <el-table-column type="expand">
                        <template slot-scope="props">
                          <table class="myTable ko-dialog-table">
                            <tbody>
                              <tr><td>Number</td><td class="ko-mono">{{ props.row.test_number }}</td></tr>
                              <tr><td>Status</td><td><el-tag size="mini" effect="plain" :type="getTagTypeByStatus(props.row.status)">{{ props.row.status }}</el-tag></td></tr>
                              <tr><td>Description</td><td>{{ props.row.test_desc }}</td></tr>
                              <tr><td>Remediation</td><td><pre class="cis-remediation">{{ props.row.remediation || '-' }}</pre></td></tr>
                            </tbody>
                          </table>
                        </template>
                      </el-table-column>
                      <el-table-column label="Status" prop="status" width="90" fix>
                        <template v-slot:default="{row}">
                          <el-tag size="mini" effect="plain" :type="getTagTypeByStatus(row.status)">{{ row.status }}</el-tag>
                        </template>
                      </el-table-column>
                      <el-table-column label="Number" prop="test_number" width="96">
                        <template v-slot:default="{row}">
                          <span class="ko-mono">{{ row.test_number }}</span>
                        </template>
                      </el-table-column>
                      <el-table-column label="Description" prop="test_desc" />
                    </el-table>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </div>
    </el-dialog>
  </div>
</template>

<script>
import ComplexTable from "@/components/complex-table"
import {listCisByPage, cisCreate, cisDelete, getCisDetail, getCisReport} from "@/api/cluster/security"

let echarts = require("echarts/lib/echarts")


export default {
  name: "ClusterSecurity",
  components: {ComplexTable},
  data() {
    return {
      loading: false,
      submitLoading: false,
      buttons: [
        {
          label: this.$t("commons.button.delete"),
          icon: "el-icon-delete",
          click: (row) => {
            this.onDelete(row)
          },
        },
      ],
      paginationConfig: {
        currentPage: 1,
        pageSize: 10,
        total: 0,
      },
      data: [],
      results: [],
      clusterName: "",
      passPercent: 0,
      dialogDetailVisible: false,
      dialogCreateVisible: false,
      dialogErrorVisible: false,
      currentError: "",
      nodeList: [],
      oNodeList: [],
      createForm: {
        policy: "auto",
      },
      policyOptions: [
        {label: this.$t('cluster.detail.security.auto'), value: "auto"},
        {label: "cis-1.5", value: "cis-1.5"},
        {label: "cis-1.6", value: "cis-1.6"},
        {label: "cis-1.20", value: "cis-1.20"},
      ],
      taskInfo: {
        clusterName: "",
        clusterVersion: "",
        createdAt: "",
        policy: "",
        id: ""
      },
      levelFilter: [],
      filterOptions: [
        {key: "PASS", value: "PASS"},
        {key: "INFO", value: "INFO"},
        {key: "WARN", value: "WARN"},
        {key: "FAIL", value: "FAIL"},
      ],
      option: {
        tooltip: {
          trigger: 'item'
        },
        legend: {
          orient: 'vertical',
          left: 'left'
        },
        color: ["#16A34A", "#2563EB", "#D97706", "#DC2626"],
        series: [
          {
            type: 'pie',
            radius: ['30%', '60%'],
            avoidLabelOverlap: false,
            label: {
              show: false,
              position: 'center'
            },
            emphasis: {
              label: {
                show: true,
                fontSize: '20',
                fontWeight: 'bold'
              }
            },
            labelLine: {
              show: false
            },
          }
        ]
      }
    }
  },
  methods: {
    search() {
      this.loading = true
      const {currentPage, pageSize} = this.paginationConfig
      listCisByPage(this.clusterName, currentPage, pageSize).then((data) => {
        this.loading = false
        this.data = data.items
        this.paginationConfig.total = data.total
      }).catch(() => {
        this.loading = false
      })
    },
    onCreate() {
      this.createForm = {
        policy: "auto"
      }
      this.dialogCreateVisible = true
    },
    openErrorDialog(row) {
      this.currentError = row.message || ""
      this.dialogErrorVisible = true
    },
    cisCreate() {
      this.submitLoading = true
      cisCreate(this.clusterName, {policy: this.createForm.policy})
        .then(() => {
          this.$message({type: "success", message: this.$t("commons.msg.save_success")})
          this.search()
        }).finally(() => {
        this.submitLoading = false
        this.dialogCreateVisible = false
      })
    },
    onDelete(row) {
      this.$confirm(this.$t("commons.confirm_message.delete"), this.$t("commons.button.delete"), {
        confirmButtonText: this.$t("commons.button.ok"),
        cancelButtonText: this.$t("commons.button.cancel"),
        type: "warning",
      }).then(() => {
        cisDelete(this.clusterName, row.id).then(() => {
          this.$message({type: "success", message: this.$t("commons.msg.delete_success")})
          this.search()
        })
      })
    },
    getTagTypeByStatus(status) {
      switch (status) {
        case "PASS":
          return "success"
        case  "INFO":
          return "info"
        case "WARN":
          return "warning"
        case "FAIL":
          return "danger"
      }
    },
    onDownloadReport(id) {
      getCisReport(this.clusterName, id, "yaml").then()
    },

    hiddenNode(node) {
      if (node.tests) {
        for (const test of node.tests) {
          if (test.results.length > 0) {
            return false
          }
        }
      }
      return true
    },
    onFilterChange() {
      const temp = this.deepCopy(this.oNodeList)
      if (this.levelFilter.length !== 0) {
        for (const node of temp) {
          for (const test of node.tests) {
            test.results = test.results.filter((r) => {
              return this.levelFilter.indexOf(r.status) !== -1
            })
          }
        }
      }
      this.nodeList = this.deepCopy(temp)
    },
    cisDetail(taskId, level) {
      this.dialogDetailVisible = true
      getCisDetail(this.clusterName, taskId).then((data) => {
        let chart = echarts.init(document.getElementById('chart'))      // let passCount = 0
        this.option.series[0].data = [
          {name: "PASS", value: data.totalPass},
          {name: "INFO", value: data.totalInfo},
          {name: "WARN", value: data.totalWarn},
          {name: "FAIL", value: data.totalFail}
        ]
        chart.setOption(this.option)
        chart.on('click', (p) => {
          if (this.levelFilter.indexOf(p.data.name) === -1) {
            this.levelFilter.push(p.data.name)
            this.onFilterChange()
          }
        })

        this.oNodeList = this.deepCopy(data.cisReport.Controls)
        this.nodeList = this.deepCopy(data.cisReport.Controls)
        let {clusterName, clusterVersion, createdAt, policy, id} = data
        this.taskInfo.clusterName = clusterName
        this.taskInfo.clusterVersion = clusterVersion
        this.taskInfo.createdAt = createdAt
        this.taskInfo.policy = policy
        this.taskInfo.id = id

        if (level != null) {
          this.levelFilter = [level]
        } else {
          this.levelFilter = []
        }
        this.onFilterChange()
      })
    },

    deepCopy(obj) {
      return JSON.parse(JSON.stringify(obj))
    },
    polling() {
      this.timer = setInterval(() => {
        let flag = false
        for (const item of this.data) {
          if (item.status === "Running") {
            flag = true
          }
        }
        if (flag) {
          const {currentPage, pageSize} = this.paginationConfig
          listCisByPage(this.clusterName, currentPage, pageSize).then((data) => {
            this.data = data.items
            this.paginationConfig.total = data.total
          })
        }
      }, 10000)
    },
  },
  created() {
    this.clusterName = this.$route.params.name
    this.search()
    this.polling()
  },
  destroyed() {
    clearInterval(this.timer)
  },
}
</script>

<style lang="scss" scoped>
.cis-count-tag {
  cursor: pointer;
  font-family: var(--ko-font-mono);
  min-width: 34px;
  text-align: center;
}

.cis-detail-layout {
  display: grid;
  grid-template-columns: 300px minmax(0, 1fr);
  gap: 20px;
  height: 540px;

  @media (max-width: 960px) {
    grid-template-columns: 1fr;
    height: auto;
  }
}

.cis-sidebar {
  display: flex;
  flex-direction: column;
  gap: 16px;
}

.cis-meta-grid {
  grid-template-columns: 1fr;
}

.cis-chart {
  width: 100%;
  height: 260px;
}

.cis-content {
  display: flex;
  flex-direction: column;
  min-height: 0;
}

.cis-filter-bar {
  display: flex;
  align-items: center;
  gap: 10px;
  margin-bottom: 12px;
}

.cis-filter-select {
  flex: 1;
}

.cis-results-scroll {
  flex: 1;
  overflow-y: auto;
  padding-right: 4px;
}

.cis-control-group {
  margin-bottom: 18px;
}

.cis-group-title {
  margin: 0 0 10px;
  font-size: 15px;
  font-weight: 600;
  color: var(--ko-ink-1);
}

.cis-section {
  margin-bottom: 14px;
}

.cis-section-title {
  margin: 0 0 8px;
  font-size: 13px;
  font-weight: 600;
  color: var(--ko-ink-2);
}

.cis-remediation {
  margin: 0;
  font-family: var(--ko-font-mono);
  font-size: 12px;
  white-space: pre-wrap;
  word-break: break-word;
  color: var(--ko-ink-2);
}
</style>
