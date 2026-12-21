<template>
  <div>
    <complex-table
      :data="data"
      :search-config="searchConfig"
      :selects.sync="selects"
      v-loading="loading"
      :pagination-config="paginationConfig"
      @search="search"
    >
      <template #header>
        <div class="ko-toolbar-actions">
          <el-button size="small" type="primary" icon="el-icon-plus" @click="create()">{{$t('commons.button.create')}}</el-button>
          <el-button size="small" icon="el-icon-refresh" @click="search()">{{$t('commons.button.refresh')}}</el-button>
          <el-button size="small" type="danger" plain icon="el-icon-delete" @click="del()" :disabled="selects.length === 0">{{$t('commons.button.delete')}}</el-button>
        </div>
      </template>

      <el-table-column type="selection" width="44" fix></el-table-column>
      <el-table-column sortable :label="$t('setting.table.registry.arch')" width="110" fix prop="architecture">
        <template v-slot:default="{row}">
          <el-tag size="mini" type="info">{{ row.architecture }}</el-tag>
        </template>
      </el-table-column>
      <el-table-column sortable :label="$t('setting.table.registry.protocol')" width="96" prop="protocol">
        <template v-slot:default="{row}">
          <span class="ko-code-inline">{{ row.protocol }}</span>
        </template>
      </el-table-column>
      <el-table-column sortable :label="$t('setting.table.registry.hostname')" min-width="160" show-overflow-tooltip prop="hostname">
        <template v-slot:default="{row}">
          <el-link class="ko-mono" type="info" @click="goForNexus(row)">{{ row.hostname }}</el-link>
        </template>
      </el-table-column>
      <el-table-column sortable :label="$t('commons.table.status')" width="120" prop="status">
        <template v-slot:default="{row}">
          <span v-if="row.status === 'Success'" class="ko-status-pill is-success">
            <span class="ko-status-dot" aria-hidden="true"></span>
            <span>{{ $t("commons.status.normal") }}</span>
          </span>
          <el-tooltip v-else-if="row.status === 'Failed'" effect="dark" :content="row.message" placement="top">
            <span class="ko-status-pill is-danger">
              <span class="ko-status-dot" aria-hidden="true"></span>
              <span>{{ $t("commons.status.failed") }}</span>
            </span>
          </el-tooltip>
          <span v-else class="ko-status-pill is-neutral">{{ row.status }}</span>
        </template>
      </el-table-column>
      <el-table-column sortable :label="$t('commons.table.create_time')" prop="updatedAt" width="154">
        <template v-slot:default="{row}">
          <span class="ko-time-cell">{{ row.updatedAt | datetimeFormat }}</span>
        </template>
      </el-table-column>
      <fu-table-operations :buttons="buttons" :label="$t('commons.table.action')" width="110" fix />
    </complex-table>

    <el-dialog class="ko-tips" :title="$t('commons.message_box.prompt')" :show-close="true" :visible.sync="tipsVisible" width="560px" append-to-body>
      <table class="myTable ko-dialog-table">
        <tbody>
          <tr v-for="item in tipstableData" :key="item.name">
            <td>{{ item.name }}</td>
            <td>
              <el-link v-if="String(item.value).indexOf('http') !== -1" class="ko-mono" type="info" @click="goToNexus(item.value)">{{ item.value }}</el-link>
              <span v-else class="ko-mono">{{ item.value }}</span>
            </td>
          </tr>
        </tbody>
      </table>
      <div class="doc-hint">
        <span class="doc-hint__label">{{$t('manifest.see_documentation')}}:</span>
        <a class="linkStyle" href="https://kubeoperator.io/docs/user_manual/system_management/" target="_blank" rel="noopener">https://kubeoperator.io/docs/user_manual/system_management/</a>
      </div>
      <div slot="footer" class="dialog-footer">
        <el-button @click="tipsVisible = false">{{ $t('commons.button.close') }}</el-button>
      </div>
    </el-dialog>
  </div>
</template>

<script>
import ComplexTable from "@/components/complex-table";
import {deleteRegistry, searchRegistry} from "@/api/system-setting";
export default {
  components: {
    ComplexTable,
  },
  name: "Registry",
  data() {
    return{
      selects: [],
      formLabelWidth: '120px',
      buttons: [
        {
          label: this.$t('commons.button.edit'), icon: "el-icon-edit", click: (row) => {
            this.$router.push({name: "RegistryEdit", params: {id: row.id}})
          }
        }, {
          label: this.$t('commons.button.delete'), icon: "el-icon-delete",  click: (row) => {
            this.del(row.id)
          }
        },
      ],
      searchConfig: {
        quickPlaceholder: this.$t("commons.search.quickSearch"),
        components: [
          {
            field: "architecture",
            label: this.$t('setting.table.registry.arch'),
            component: "FuComplexInput",
            defaultOperator: "eq" },
          {
            field: "protocol",
            label: this.$t('setting.table.registry.protocol'),
            component: "FuComplexSelect",
            options: [
              { label: "http", value: 'http' },
              { label: "https", value: 'https' },
            ],
            multiple: true
          },
          {
            field: "hostname",
            label: this.$t('setting.table.registry.hostname'),
            component: "FuComplexInput",
            defaultOperator: "eq",
          },
        ]
      },
      paginationConfig: {
        currentPage: 1,
        pageSize: 10,
        total: 0,
      },
      tipsVisible: false,
      data: [],
      loading: false,
      tipstableData: []
    }
  },
  methods: {
    search(conditions) {
      this.loading = true
      const {currentPage, pageSize} = this.paginationConfig
      searchRegistry(currentPage, pageSize, conditions).then(data => {
        this.loading = false
        this.data = data.items
        this.paginationConfig.total = data.total
      })
    },
    create() {
      this.$router.push({name: "RegistryCreate"})
    },
    del(id) {
      this.$confirm(this.$t('commons.confirm_message.delete'), this.$t('commons.message_box.prompt'), {
        confirmButtonText: this.$t('commons.button.confirm'),
        cancelButtonText: this.$t('commons.button.cancel'),
        type: 'warning'
      }).then(() => {
        if (id) {
          deleteRegistry(id).then(() => {
            this.search()
            this.$message({
              type: 'success',
              message: `${name}${this.$t('commons.msg.delete_success')}!`
            });
          })
        } else {
          const ps = []
          for (const item of this.selects) {
            ps.push(deleteRegistry(item.id))
          }
          Promise.all(ps).then(() => {
            this.search()
            this.$message({
              type: 'success',
              message: this.$t('commons.msg.delete_success'),
            });
          })
        }
      })
    },
    goForNexus(row) {
      this.tipsVisible = true
      this.tipstableData = []
      this.tipstableData.push({
        name: this.$t('setting.table.registry.registry_address'),
        value: row.protocol + "://" + row.hostname + ":" + row.repoPort,
      },{
        name: this.$t('user.username'),
        value: 'admin'
      },{
        name: this.$t('setting.table.registry.default_password'),
          value: 'admin123'
      },{
        name: 'RegistryPort',
          value: row.registryPort
      },{
        name: 'RegistryHostedPort',
        value: row.registryHostedPort
      })
    },
    goToNexus(url) {
      window.open(url, "_blank");
    }
  },
  created() {
    this.search()
  }
}
</script>

<style lang="scss" scoped>
.doc-hint {
  margin-top: 14px;
  font-size: 12px;
  line-height: 1.6;
  color: var(--ko-ink-3);
  display: flex;
  flex-direction: column;
  gap: 2px;

  .doc-hint__label {
    font-weight: 600;
    color: var(--ko-ink-2);
  }
}
</style>
