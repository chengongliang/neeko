<template>
  <layout-content :header="$t('system_log.title')">
    <complex-table
      v-loading="loading"
      :data="data"
      :search-config="searchConfig"
      :pagination-config="paginationConfig"
      @input="search"
      @search="search"
    >
      <el-table-column sortable :label="$t('commons.table.name')" width="140" prop="name" show-overflow-tooltip />
      <el-table-column sortable :label="$t('system_log.operation')" min-width="180" prop="operation" show-overflow-tooltip>
        <template v-slot:default="{row}">
          <el-tag size="mini" type="info">{{ row.operation }}</el-tag>
        </template>
      </el-table-column>
      <el-table-column sortable :label="$t('system_log.operation_info')" min-width="240" prop="operationInfo" show-overflow-tooltip />
      <el-table-column sortable :label="$t('commons.table.create_time')" prop="createdAt" width="160">
        <template v-slot:default="{row}">
          <span class="ko-time-cell">{{ row.createdAt | datetimeFormat }}</span>
        </template>
      </el-table-column>
    </complex-table>
  </layout-content>
</template>

<script>
import LayoutContent from "@/components/layout/LayoutContent"
import { systemQuery } from "@/api/system-log"
import ComplexTable from "@/components/complex-table"

export default {
  name: "SystemLog",
  components: { ComplexTable, LayoutContent },
  data() {
    return {
      loading: false,
      searchConfig: {
        quickPlaceholder: this.$t("system_log.query_placeholder"),
        components: [
          { field: "name", label: this.$t("commons.table.name"), component: "FuComplexInput" },
          { field: "operation", label: this.$t("system_log.operation"), component: "FuComplexInput" },
          { field: "operation_info", label: this.$t("system_log.operation_info"), component: "FuComplexInput" },
          { field: "created_at", label: this.$t("commons.table.create_time"), component: "FuComplexDate", valueFormat: "yyyy-MM-dd" },
        ],
      },
      paginationConfig: {
        currentPage: 1,
        pageSize: 20,
        total: 0,
      },
      data: [],
    }
  },
  methods: {
    search(condition) {
      this.loading = true
      const { currentPage, pageSize } = this.paginationConfig
      systemQuery(currentPage, pageSize, condition)
        .then((response) => {
          const currentLanguage = this.$store.getters.language || "zh-CN"
          if (response.items != null) {
            for (const item of response.items) {
              if (currentLanguage == "en-US") {
                item.operation = item.operation.split("|")[1] || item.operation
              } else {
                item.operation = item.operation.split("|")[0]
              }
            }
          }
          this.data = response.items || []
          this.paginationConfig.total = response.total || 0
        })
        .finally(() => {
          this.loading = false
        })
    },
  },
  mounted() {
    var condition = {
      name: {
        field: "",
        operator: "",
        value: "",
      },
    }
    this.search(condition)
  },
}
</script>

<style scoped>
</style>