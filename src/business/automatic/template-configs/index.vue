<template>
  <layout-content :header="$t('automatic.template_config.name')" v-loading="loading">
    <complex-table
      :data="data"
      :pagination-config="paginationConfig"
      :search-config="searchConfig"
      @search="search"
      :selects.sync="selects"
    >
      <template #header>
        <div class="ko-toolbar-actions">
          <el-button size="small" type="primary" icon="el-icon-plus" @click="create()">
            {{ $t("commons.button.create") }}
          </el-button>
          <el-button size="small" type="danger" plain icon="el-icon-delete" @click="del()" :disabled="selects.length === 0">
            {{ $t("commons.button.delete") }}
          </el-button>
        </div>
      </template>
      <el-table-column type="selection" width="44" fix></el-table-column>
      <el-table-column sortable prop="name" :label="$t('commons.table.name')" min-width="150" show-overflow-tooltip>
        <template v-slot:default="{ row }">
          <el-link type="info" @click="openDetailPage(row)">{{ row.name }}</el-link>
        </template>
      </el-table-column>
      <el-table-column sortable prop="type" :label="$t('commons.table.type')" min-width="140">
        <template v-slot:default="{row}">
          <cloud-providers :provider="row.type"></cloud-providers>
        </template>
      </el-table-column>
      <el-table-column sortable prop="createdAt" :label="$t('commons.table.create_time')" width="154">
        <template v-slot:default="{ row }"><span class="ko-time-cell">{{ row.createdAt | datetimeFormat }}</span></template>
      </el-table-column>
      <fu-table-operations :buttons="buttons" :label="$t('commons.table.action')" width="110" />
    </complex-table>

    <el-dialog :title="$t('automatic.detail')" width="580px" :visible.sync="openDetail" append-to-body>
      <table class="myTable ko-dialog-table">
        <tbody>
          <tr><td>{{ $t("commons.table.name") }}</td><td>{{ item.name }}</td></tr>
          <tr><td>{{ $t("automatic.cloud_provider") }}</td><td>{{ item.type }}</td></tr>
          <tr><td>{{ $t("automatic.template_config.template_name") }}</td><td>{{ item.config.name }}</td></tr>
          <tr v-if="item.type === 'vSphere'"><td>{{ $t("automatic.template_config.vmdk_path") }}</td><td class="ko-mono">{{ item.config.vmdk_path }}</td></tr>
          <tr v-if="item.type === 'vSphere'"><td>{{ $t("automatic.template_config.ovf_path") }}</td><td class="ko-mono">{{ item.config.ovf_path }}</td></tr>
          <tr v-if="item.type === 'OpenStack'"><td>{{ $t("automatic.template_config.qcow2_path") }}</td><td class="ko-mono">{{ item.config.qcow2_path }}</td></tr>
        </tbody>
      </table>
      <span slot="footer" class="dialog-footer">
        <el-button @click="openDetail = false">{{ $t("commons.button.close") }}</el-button>
      </span>
    </el-dialog>
  </layout-content>
</template>

<script>
import LayoutContent from "@/components/layout/LayoutContent"
import ComplexTable from "@/components/complex-table"
import {delTemplate, getTemplate, searchTemplates} from "@/api/template-config"
import CloudProviders from "@/components/cloud-providers"

export default {
  name: "TemplateList",
  components: { CloudProviders, ComplexTable, LayoutContent },
  props: {},
  data () {
    return {
      buttons: [
        {
          label: this.$t("commons.button.edit"),
          icon: "el-icon-edit",
          click: (row) => {
            this.$router.push({
              path: `templates/${row.name}/edit`,
              query: { mode: "edit" }
            })
          }
        },
        {
          label: this.$t("commons.button.delete"),
          icon: "el-icon-delete",
          click: (row) => {
            this.del(row.name)
          }
        }
      ],
      loading: false,
      data: [],
      searchConfig: {
        quickPlaceholder: this.$t("commons.search.quickSearch"),
        components: [
          {
            field: "name",
            label: this.$t("commons.table.name"),
            component: "FuComplexInput",
            defaultOperator: "eq"
          },
          {
            field: "created_at",
            label: this.$t("commons.table.create_time"),
            component: "FuComplexDate",
            valueFormat: "yyyy-MM-dd"
          }
        ]
      },
      paginationConfig: {
        currentPage: 1,
        pageSize: 10,
        total: 0
      },
      selects: [],
      openDetail: false,
      item: {
        config: {}
      }
    }
  },
  methods: {
    search (condition) {
      this.loading = true
      const { currentPage, pageSize } = this.paginationConfig
      searchTemplates(currentPage, pageSize, condition).then(res => {
        this.loading = false
        this.data = res.items
        this.paginationConfig.total = res.total
      })
    },
    create () {
      this.$router.push({ path: "/automatic/templates/create" })
    },
    del (name) {
      this.$confirm(
        this.$t("commons.confirm_message.delete"),
        this.$t("commons.message_box.prompt"),
        {
          confirmButtonText: this.$t("commons.button.confirm"),
          cancelButtonText: this.$t("commons.button.cancel"),
          type: "warning"
        }
      )
        .then(() => {
          const ps = []
          if (name) {
            ps.push(delTemplate(name))
          } else {
            for (const item of this.selects) {
              ps.push(delTemplate(item.name))
            }
          }
          Promise.all(ps).then(() => {
            this.search()
            this.$message({
              type: "success",
              message: this.$t("commons.msg.delete_success")
            })
          }).catch(() => {
            this.search()
          })
        })
    },
    openDetailPage (row) {
      this.loading = true
      getTemplate(row.name).then(res => {
        this.item = res
        this.openDetail = true
      }).finally(() => {
        this.loading = false
      })
    }
  },
  created () {
    this.search()
  }
}
</script>

<style scoped>

</style>
