<template>
  <layout-content :header="$t('multi_cluster.multi_cluster')">
    <relations-management :visible="relationManagementOpened"
                          v-on:update:visible="relationManagementOpened=$event"
                          :name="currentRepositoryName"></relations-management>
    <repository-error-message :visible="repositoryErrorMessageOpened"
                              v-on:update:visible="repositoryErrorMessageOpened=$event"
                              :message="errorMessage"></repository-error-message>


    <complex-table :data="data" :search-config="searchConfig" :selects.sync="selects"
                   :pagination-config="paginationConfig" @search="search">
      <template #header>
        <div class="ko-toolbar-actions">
          <el-button size="small" type="primary" icon="el-icon-plus" @click="create()">{{$t('commons.button.create')}}</el-button>
        </div>
      </template>
      <el-table-column type="selection" width="44" fix></el-table-column>
      <el-table-column :label="$t('commons.table.name')" min-width="140" show-overflow-tooltip prop="name" fix />
      <el-table-column :label="$t('multi_cluster.address')" min-width="200" show-overflow-tooltip prop="source" fix>
        <template v-slot:default="{row}"><span class="ko-mono">{{ row.source }}</span></template>
      </el-table-column>
      <el-table-column :label="$t('commons.table.status')" width="136">
        <template v-slot:default="{row}">
          <span v-if="row.status === 'Running'" class="ko-status-pill is-success">
            <span class="ko-status-dot" aria-hidden="true"></span>
            <span>{{ $t("commons.status.running") }}</span>
          </span>
          <span v-else-if="row.status === 'Initializing'" class="ko-status-pill is-running">
            <i class="el-icon-loading" aria-hidden="true"></i>
            <span>{{ $t("commons.status.initializing") }}</span>
          </span>
          <button v-else-if="row.status === 'Failed'" type="button" class="ko-status-pill is-danger is-clickable" @click="showErrorMessage(row)">
            <span class="ko-status-dot" aria-hidden="true"></span>
            <span>{{ $t("commons.status.failed") }}</span>
            <i class="el-icon-arrow-right ko-status-action-icon" aria-hidden="true"></i>
          </button>
          <span v-else class="ko-status-pill is-neutral">{{ row.status }}</span>
        </template>
      </el-table-column>
      <el-table-column :label="$t('commons.table.create_time')" width="154">
        <template v-slot:default="{row}">
          <span class="ko-time-cell">{{ row.createdAt | datetimeFormat }}</span>
        </template>
      </el-table-column>

      <fu-table-operations :buttons="buttons" :label="$t('commons.table.action')" width="150" fix />
    </complex-table>
  </layout-content>
</template>

<script>
  import LayoutContent from "@/components/layout/LayoutContent";
  import ComplexTable from "@/components/complex-table";
  import RelationsManagement from "./dialog/RelationsManagement"
  import {listMultiClusterRepositories, deleteMultiClusterRepository} from "@/api/xpack/multi-cluster"
  import RepositoryErrorMessage from "./dialog/RepositoryErrorMessage";


  export default {
    name: "MultiClusterRepositoriesList",
    components: {RepositoryErrorMessage, RelationsManagement, ComplexTable, LayoutContent},
    data() {
      return {
        relationManagementOpened: false,
        repositoryErrorMessageOpened: false,
        currentRepositoryName: "",
        errorMessage: "123",
        buttons: [
          {
            label: this.$t('commons.button.edit'), icon: "el-icon-edit", click: (row) => {
              this.$router.push({name: "MultiClusterRepositoryEdit", params: {name: row.name}})

            }
          },
          {
            label: this.$t('commons.button.relation'), icon: "el-icon-connection", click: (row) => {
              this.relationManagementOpened = true
              this.currentRepositoryName = row.name
            }
          },
          {
            label: this.$t('commons.button.log'), icon: "el-icon-notebook-2", click: (row) => {
              this.$router.push({name: "MultiClusterRepositoryLog", params: {name: row.name}})

            }
          },
          {
            label: this.$t('commons.button.delete'), icon: "el-icon-delete", click: (row) => {
              this.del(row.name)
            }
          },
        ],
        searchConfig: {
          quickPlaceholder: this.$t("commons.search.quickSearch"),
          components: [
            {field: "name", label: this.$t('commons.table.name'), component: "FuComplexInput", defaultOperator: "eq"},
            {
              field: "is_active",
              label: this.$t('commons.table.status'),
              component: "FuComplexSelect",
              options: [
                {label: this.$t('commons.status.active'), value: 1},
                {label: this.$t('commons.status.passive'), value: 0},
              ],
              multiple: true
            },
            {
              field: "is_admin",
              label: this.$t('user.role'),
              component: "FuComplexSelect",
              options: [
                {label: this.$t('commons.role.admin'), value: 1},
                {label: this.$t('commons.role.user'), value: 0},
              ],
              multiple: true
            },
            {
              field: "created_at",
              label: this.$t('commons.table.create_time'),
              component: "FuComplexDate",
              valueFormat: "yyyy-MM-dd"
            },
          ]
        },
        paginationConfig: {
          currentPage: 1,
          pageSize: 10,
          total: 0,
        },
        data: [],
      }
    },
    methods: {
      showErrorMessage(item) {
        this.errorMessage = item.message
        this.repositoryErrorMessageOpened = true
      },
      create() {
        this.$router.push({name: "MultiClusterRepositoryCreate"})
      },
      search() {
        const {currentPage, pageSize} = this.paginationConfig
        listMultiClusterRepositories(currentPage, pageSize).then(data => {
          this.data = data.items
          this.paginationConfig.total = data.total
        })
      },
      del(name) {
        this.$confirm(this.$t('commons.confirm_message.delete'), this.$t('commons.message_box.prompt'), {
          confirmButtonText: this.$t('commons.button.confirm'),
          cancelButtonText: this.$t('commons.button.cancel'),
          type: 'warning'
        }).then(() => {
          if (name) {
            deleteMultiClusterRepository(name).then(() => {
              this.search()
              this.$message({
                type: 'success',
                message: `${name}${this.$t('commons.msg.op_success')}!`
              });
            })
          } else {
            const ps = []
            for (const item of this.selects) {
              ps.push(deleteMultiClusterRepository(item.name))
            }
            Promise.all(ps).then(() => {
              this.search()
              this.$message({
                type: 'success',
                message: this.$t('commons.msg.op_success'),
              });
            })
          }
        })
      },
    },
    created() {
      this.search()
    }
  }
</script>

<style scoped>

</style>
