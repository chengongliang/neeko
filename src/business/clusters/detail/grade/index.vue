<template>
  <div v-loading="loading" class="grade-page">
    <div class="grade-summary-grid">
      <el-card shadow="never" class="grade-card">
        <div class="grade-overview">
          <div class="grade-badge-panel">
            <div class="grade-letter" :class="gradeToneClass">{{ gradeInfo.grade || '-' }}</div>
            <div class="grade-score">
              <span class="grade-score__num ko-mono">{{ gradeInfo.score }}</span>
              <span class="grade-score__max">/ 100</span>
            </div>
            <div class="grade-counters" v-if="gradeInfo.totalSum">
              <span class="ko-status-pill is-danger">{{ $t('cluster.detail.grade.danger') }} {{ gradeInfo.totalSum.danger || 0 }}</span>
              <span class="ko-status-pill is-warning">{{ $t('cluster.detail.grade.warning') }} {{ gradeInfo.totalSum.warning || 0 }}</span>
              <span class="ko-status-pill is-success">{{ $t('cluster.detail.grade.pass') }} {{ gradeInfo.totalSum.success || 0 }}</span>
            </div>
          </div>
          <div id="pieChartOptions" class="grade-chart"></div>
        </div>
      </el-card>

      <el-card shadow="never" class="grade-card">
        <div id="barChartOptions" class="grade-chart"></div>
      </el-card>
    </div>

    <div class="grade-ns-list" v-if="gradeInfo.results && gradeInfo.results.length > 0">
      <el-card shadow="never" v-for="item of gradeInfo.results" :key="item.namespace" class="grade-ns-card">
        <div slot="header" class="grade-ns-header">
          <span class="grade-ns-name ko-mono">{{ item.namespace }}</span>
          <el-tag size="mini" type="info">{{ (item.results || []).length }}</el-tag>
        </div>
        <el-collapse>
          <template v-for="re in item.results">
            <el-collapse-item v-if="re.podResults && re.podResults.length > 0" :key="re.kind + ':' + re.name" :name="re.kind + ':' + re.name">
              <template slot="title">
                <div class="workload-title">
                  <el-tag size="mini" type="info">{{ re.kind }}</el-tag>
                  <span class="workload-name ko-mono">{{ re.name }}</span>
                </div>
              </template>
              <ul class="pod-check-list">
                <li v-for="pr of re.podResults" :key="pr.name" class="pod-check-item">
                  <span v-if="pr.severity === 'danger'" class="ko-status-pill is-danger">
                    <span class="ko-status-dot" aria-hidden="true"></span>
                    <span>{{ $t('cluster.detail.grade.danger') }}</span>
                  </span>
                  <span v-else-if="pr.severity === 'warning'" class="ko-status-pill is-warning">
                    <span class="ko-status-dot" aria-hidden="true"></span>
                    <span>{{ $t('cluster.detail.grade.warning') }}</span>
                  </span>
                  <span v-else class="ko-status-pill is-success">
                    <span class="ko-status-dot" aria-hidden="true"></span>
                    <span>{{ $t('cluster.detail.grade.pass') }}</span>
                  </span>
                  <span class="pod-check-msg">{{ pr.message }}</span>
                </li>
              </ul>
            </el-collapse-item>
          </template>
        </el-collapse>
      </el-card>
    </div>
  </div>
</template>

<script>
import { getGrade } from "@/api/cluster/grade"
import * as echarts from "echarts"

export default {
  name: "ClusterGrade",
  data() {
    return {
      loading: false,
      pieChart: null,
      barChart: null,
      gradeInfo: {
        grade: "",
        score: 0,
        totalSum: {},
        listSum: {},
        results: [],
      },
    }
  },
  computed: {
    gradeToneClass() {
      const score = Number(this.gradeInfo.score || 0)
      if (score >= 85) return "is-high"
      if (score >= 70) return "is-medium"
      return "is-low"
    },
  },
  methods: {
    search() {
      this.loading = true
      getGrade(this.clusterName)
        .then((data) => {
          this.gradeInfo = data
          this.gradeInfo.grade = this.getGrade(this.gradeInfo.score)
          this.$nextTick(() => {
            this.initPieChart(this.gradeInfo)
            this.initBarChart(this.gradeInfo)
          })
          this.loading = false
        })
        .catch(() => {
          this.loading = false
        })
    },
    handleResize() {
      if (this.pieChart) this.pieChart.resize()
      if (this.barChart) this.barChart.resize()
    },
    getGrade(score) {
      if (score >= 97) {
        return "A+"
      } else if (score >= 93) {
        return "A"
      } else if (score >= 90) {
        return "A-"
      } else if (score >= 87) {
        return "B+"
      } else if (score >= 83) {
        return "B"
      } else if (score >= 80) {
        return "B-"
      } else if (score >= 77) {
        return "C+"
      } else if (score >= 73) {
        return "C"
      } else if (score >= 70) {
        return "C-"
      } else if (score >= 67) {
        return "D+"
      } else if (score >= 63) {
        return "D"
      } else if (score >= 60) {
        return "D-"
      }
      return "F"
    },
    initBarChart(gradeInfo) {
      const el = document.getElementById("barChartOptions")
      if (!el) return
      if (!this.barChart) {
        this.barChart = echarts.init(el)
      }
      const barOption = {
        tooltip: {
          trigger: "axis",
          axisPointer: {
            type: "shadow",
          },
        },
        legend: {
          top: 0,
          data: [this.$t("cluster.detail.grade.danger"), this.$t("cluster.detail.grade.warning"), this.$t("cluster.detail.grade.pass")],
        },
        color: ["#DC2626", "#D97706", "#16A34A"],
        grid: {
          left: "3%",
          right: "4%",
          top: 36,
          bottom: "3%",
          containLabel: true,
        },
        xAxis: {
          type: "value",
          splitLine: { lineStyle: { color: "#E2E8F0" } },
        },
        yAxis: {
          type: "category",
          data: [],
        },
        series: [
          {
            name: this.$t("cluster.detail.grade.danger"),
            type: "bar",
            stack: this.$t("cluster.detail.grade.total"),
            barMaxWidth: 22,
            data: [],
          },
          {
            name: this.$t("cluster.detail.grade.warning"),
            type: "bar",
            stack: this.$t("cluster.detail.grade.total"),
            barMaxWidth: 22,
            data: [],
          },
          {
            name: this.$t("cluster.detail.grade.pass"),
            type: "bar",
            stack: this.$t("cluster.detail.grade.total"),
            barMaxWidth: 22,
            data: [],
          },
        ],
      }
      for (const category in gradeInfo.listSum) {
        if (category) {
          barOption.yAxis.data.push(this.$t("cluster.detail.grade." + category.toLowerCase().replace(" ", "_")))
          barOption.series[0].data.push(gradeInfo.listSum[category].danger)
          barOption.series[1].data.push(gradeInfo.listSum[category].warning)
          barOption.series[2].data.push(gradeInfo.listSum[category].success)
        }
      }
      this.barChart.setOption(barOption, true)
    },
    initPieChart(gradeInfo) {
      const el = document.getElementById("pieChartOptions")
      if (!el) return
      if (!this.pieChart) {
        this.pieChart = echarts.init(el)
      }
      const pieOption = {
        tooltip: {
          trigger: "item",
          formatter: "{a} <br/>{b}: {c} ({d}%)",
        },
        legend: {
          bottom: 0,
          data: [this.$t("cluster.detail.grade.danger"), this.$t("cluster.detail.grade.warning"), this.$t("cluster.detail.grade.pass")],
        },
        color: ["#DC2626", "#D97706", "#16A34A"],
        series: [
          {
            name: this.$t("commons.table.type"),
            type: "pie",
            radius: ["48%", "70%"],
            center: ["50%", "44%"],
            avoidLabelOverlap: false,
            label: {
              show: false,
              position: "center",
            },
            emphasis: {
              label: {
                show: true,
                fontSize: 22,
                fontWeight: "bold",
              },
            },
            labelLine: {
              show: false,
            },
            data: [
              { value: gradeInfo.totalSum.danger, name: this.$t("cluster.detail.grade.danger") },
              { value: gradeInfo.totalSum.warning, name: this.$t("cluster.detail.grade.warning") },
              { value: gradeInfo.totalSum.success, name: this.$t("cluster.detail.grade.pass") },
            ],
          },
        ],
      }
      this.pieChart.setOption(pieOption, true)
    },
  },
  mounted() {
    this.clusterName = this.$route.params.name
    window.addEventListener("resize", this.handleResize)
    this.search()
  },
  beforeDestroy() {
    window.removeEventListener("resize", this.handleResize)
    if (this.pieChart) this.pieChart.dispose()
    if (this.barChart) this.barChart.dispose()
  },
}
</script>

<style lang="scss" scoped>
.grade-summary-grid {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: 16px;

  @media (max-width: 1024px) {
    grid-template-columns: 1fr;
  }
}

.grade-overview {
  display: grid;
  grid-template-columns: minmax(180px, 0.9fr) minmax(200px, 1.1fr);
  gap: 16px;
  align-items: center;
}

.grade-badge-panel {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  gap: 10px;
  padding: 12px;
  background-color: var(--ko-surface-subtle);
  border: 1px solid var(--ko-border);
  border-radius: var(--ko-radius-lg);
}

.grade-letter {
  font-size: 64px;
  font-weight: 800;
  line-height: 1;
  letter-spacing: -0.03em;

  &.is-high {
    color: var(--ko-success);
  }

  &.is-medium {
    color: var(--ko-warning);
  }

  &.is-low {
    color: var(--ko-danger);
  }
}

.grade-score {
  display: flex;
  align-items: baseline;
  gap: 4px;

  .grade-score__num {
    font-size: 24px;
    font-weight: 700;
    color: var(--ko-ink-1);
  }

  .grade-score__max {
    font-size: 13px;
    color: var(--ko-ink-3);
  }
}

.grade-counters {
  display: flex;
  flex-wrap: wrap;
  justify-content: center;
  gap: 6px;
}

.grade-chart {
  width: 100%;
  height: 240px;
}

.grade-ns-list {
  display: flex;
  flex-direction: column;
  gap: 16px;
  margin-top: 16px;
}

.grade-ns-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
}

.grade-ns-name {
  font-weight: 600;
  color: var(--ko-ink-1);
}

.workload-title {
  display: inline-flex;
  align-items: center;
  gap: 8px;
}

.workload-name {
  font-weight: 500;
  color: var(--ko-ink-1);
}

.pod-check-list {
  list-style: none;
  margin: 0;
  padding: 4px 0 0;
  display: flex;
  flex-direction: column;
  gap: 8px;
}

.pod-check-item {
  display: flex;
  align-items: flex-start;
  gap: 10px;
  font-size: 13px;
  line-height: 1.5;
  color: var(--ko-ink-2);
}

.pod-check-msg {
  padding-top: 2px;
}
</style>
