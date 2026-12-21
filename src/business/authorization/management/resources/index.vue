<template>
  <div>
    <el-tabs tab-position="left" v-model="resourceType" @tab-click="changeTab()">
      <el-tab-pane :label="$t('host.host')" name="HOST">
        <complex-table
          :key="key"
          :data="data"
          :pagination-config="paginationConfig"
          v-loading="loading"
          :selects.sync="selects"
          @search="getProjectResourceList"
        >
          <template #header>
            <div class="ko-toolbar-actions">
              <el-button size="small" type="primary" icon="el-icon-plus" @click="create()" v-permission="role">
                {{ $t("commons.button.create") }}
              </el-button>
              <el-button size="small" type="danger" plain icon="el-icon-delete" :disabled="selects.length === 0" @click="openDelete()" v-permission="role">
                {{ $t("commons.button.delete") }}
              </el-button>
            </div>
          </template>
          <el-table-column type="selection" width="44" fix></el-table-column>
          <el-table-column sortable prop="name" :label="$t('commons.table.name')" min-width="120" show-overflow-tooltip />
          <el-table-column sortable prop="ip" :label="$t('host.ip')" width="132">
            <template v-slot:default="{ row }"><span class="ko-mono">{{ row.ip }}</span></template>
          </el-table-column>
          <el-table-column sortable prop="cpuCore" :label="$t('automatic.vm_config.cpu')" width="78">
            <template v-slot:default="{ row }"><span class="ko-mono">{{ row.cpuCore }}</span></template>
          </el-table-column>
          <el-table-column sortable prop="memory" :label="$t('automatic.vm_config.memory')" width="84">
            <template v-slot:default="{ row }"><span class="ko-mono">{{ row.memory }}</span></template>
          </el-table-column>
          <el-table-column sortable prop="gpuNum" :label="$t('host.gpu')" width="70">
            <template v-slot:default="{ row }"><span class="ko-mono">{{ row.gpuNum }}</span></template>
          </el-table-column>
          <el-table-column sortable prop="os" :label="$t('host.os')" min-width="120" show-overflow-tooltip>
            <template v-slot:default="{ row }">{{ row.os }} {{ row.osVersion }}</template>
          </el-table-column>
        </complex-table>
      </el-tab-pane>
      <el-tab-pane :label="$t('automatic.plan.name')" name="PLAN" v-if="authObj">
        <complex-table
          :key="key"
          :data="data"
          :pagination-config="paginationConfig"
          v-loading="loading"
          :selects.sync="selects"
          @search="getProjectResourceList"
        >
          <template #header v-if="authObj.type !== 'CLUSTER'">
            <div class="ko-toolbar-actions">
              <el-button size="small" type="primary" icon="el-icon-plus" @click="create()" v-permission="role">
                {{ $t("commons.button.create") }}
              </el-button>
              <el-button size="small" type="danger" plain icon="el-icon-delete" :disabled="selects.length === 0" @click="openDelete()" v-permission="role">
                {{ $t("commons.button.delete") }}
              </el-button>
            </div>
          </template>
          <el-table-column type="selection" width="44" fix></el-table-column>
          <el-table-column sortable prop="name" :label="$t('commons.table.name')" min-width="120" show-overflow-tooltip />
          <el-table-column :label="$t('automatic.plan.deploy_template')" min-width="160">
            <template v-slot:default="{ row }">
              {{ $t("automatic.plan." + row.deployTemplate) }}
            </template>
          </el-table-column>
          <el-table-column sortable prop="createdAt" :label="$t('commons.table.create_time')" width="154">
            <template v-slot:default="{ row }"><span class="ko-time-cell">{{ row.createdAt | datetimeFormat }}</span></template>
          </el-table-column>
        </complex-table>
      </el-tab-pane>
      <el-tab-pane :label="$t('backup_account.name')" name="BACKUP_ACCOUNT">
        <complex-table
          :key="key"
          :data="data"
          :pagination-config="paginationConfig"
          v-loading="loading"
          :selects.sync="selects"
          @search="getProjectResourceList"
        >
          <template #header>
            <div class="ko-toolbar-actions">
              <el-button size="small" type="primary" icon="el-icon-plus" @click="create()" v-permission="role">
                {{ $t("commons.button.create") }}
              </el-button>
              <el-button size="small" type="danger" plain icon="el-icon-delete" :disabled="selects.length === 0" @click="openDelete()" v-permission="role">
                {{ $t("commons.button.delete") }}
              </el-button>
            </div>
          </template>
          <el-table-column type="selection" width="44" fix></el-table-column>
          <el-table-column sortable prop="name" :label="$t('commons.table.name')" min-width="120" show-overflow-tooltip />
          <el-table-column :label="$t('backup_account.table.bucket')" min-width="120" show-overflow-tooltip>
            <template v-slot:default="{ row }"><span class="ko-mono">{{ row.bucket }}</span></template>
          </el-table-column>
          <el-table-column :label="$t('commons.table.type')" width="110">
            <template v-slot:default="{row}">
              <span class="ko-type-badge">
                <svg v-if="row.type === 'OSS'" class="icon" aria-hidden="true"><use xlink:href="#iconoss"></use></svg>
                <svg v-if="row.type === 'AZURE'" class="icon" aria-hidden="true"><use xlink:href="#iconAzure"></use></svg>
                <svg v-if="row.type === 'SFTP'" class="icon" aria-hidden="true"><use xlink:href="#iconSFTP"></use></svg>
                <svg v-if="row.type === 'S3'" class="icon" aria-hidden="true"><use xlink:href="#icons3"></use></svg>
                <svg v-if="row.type === 'MINIO'" class="icon" aria-hidden="true"><use xlink:href="#iconminio"></use></svg>
                <span>{{ row.type }}</span>
              </span>
            </template>
          </el-table-column>
          <el-table-column :label="$t('commons.table.status')" width="110">
            <template v-slot:default="{row}">
              <span v-if="row.status === 'VALID'" class="ko-status-pill is-success">
                <span class="ko-status-dot" aria-hidden="true"></span>
                <span>{{ $t("commons.status.normal") }}</span>
              </span>
              <span v-else class="ko-status-pill is-danger">
                <span class="ko-status-dot" aria-hidden="true"></span>
                <span>{{ $t("commons.status.failure") }}</span>
              </span>
            </template>
          </el-table-column>
          <el-table-column sortable prop="createdAt" :label="$t('commons.table.create_time')" width="154">
            <template v-slot:default="{ row }"><span class="ko-time-cell">{{ row.createdAt | datetimeFormat }}</span></template>
          </el-table-column>
        </complex-table>
      </el-tab-pane>
    </el-tabs>
    <el-dialog :visible="openCreatePage" :title="$t('project.add_project_resource')" width="480px" @close="cancel" append-to-body>
      <el-select v-model="form.names" size="medium" multiple filterable style="width: 100%">
        <el-option v-for="(item, index) in resources" :key="index" :label="item.name" :value="item.name">
          <div class="resource-option">
            <span>{{ item.name }}</span>
            <span v-if="resourceType === 'HOST'" class="resource-option__meta ko-mono">{{ item.ip }}</span>
            <span v-if="resourceType === 'PLAN'" class="resource-option__meta">{{ $t("automatic.plan." + item.deployTemplate) }}</span>
            <span v-if="resourceType === 'BACKUP_ACCOUNT'" class="resource-option__meta ko-mono">{{ item.bucket }}</span>
          </div>
        </el-option>
      </el-select>
      <template #footer>
        <span class="dialog-footer">
          <el-button @click="cancel">{{ $t("commons.button.cancel") }}</el-button>
          <el-button type="primary" @click="submit" v-preventReClick>{{ $t("commons.button.submit") }}</el-button>
        </span>
      </template>
    </el-dialog>
  </div>
</template>

<script>
import ComplexTable from "@/components/complex-table"
import {
  listProjectResources,
  getResourceList,
  createProjectResource,
  deleteProjectResource
} from "@/api/project-resource"

import {
  listClusterResources,
  createClusterResource,
  deleteClusterResource,
  getResourceAddList
} from "@/api/cluster-resource"

export default {
  name: "ResourceList",
  components: { ComplexTable },
  props: ["authObj"],
  data () {
    return {
      buttons: [],
      paginationConfig: {
        currentPage: 1,
        pageSize: 10,
        total: 0
      },
      data: [],
      resourceType: "HOST",
      loading: false,
      selects: [],
      openCreatePage: false,
      searchResourceLoading: false,
      resources: [],
      form: {
        names: []
      },
      key:0
    }
  },
  created () {
    this.getProjectResourceList()
  },
  methods: {
    getProjectResourceList () {
      this.data = []
      this.loading = true
      this.selects = []
      const { currentPage, pageSize } = this.paginationConfig
      if (this.authObj.type === "PROJECT") {
        listProjectResources(this.authObj.projectName, this.resourceType, currentPage, pageSize).then(data => {
          this.data = data.items
          this.paginationConfig.total = data.total
          this.loading = false
        })
      }
      if (this.authObj.type === "CLUSTER") {
        listClusterResources(this.authObj.projectName, this.authObj.clusterName, this.resourceType, currentPage, pageSize).then(data => {
          this.data = data.items
          this.paginationConfig.total = data.total
          this.loading = false
        })
      }
    },
    create () {
      if (this.authObj.type === "PROJECT") {
        getResourceList(this.authObj.projectName, this.resourceType).then(data => {
          this.resources = data
          this.openCreatePage = true
        })
      }
      if (this.authObj.type === "CLUSTER") {
        getResourceAddList(this.authObj.projectName, this.authObj.clusterName, this.resourceType).then(data => {
          this.resources = data
          this.openCreatePage = true
        })
      }
    },
    cancel () {
      this.openCreatePage = false
      this.form.names = []
      this.resources = []
    },
    submit () {
      if (this.authObj.type === "PROJECT") {
        createProjectResource(this.authObj.projectName, {
          resourceType: this.resourceType,
          names: this.form.names
        }).then(() => {
          this.$message({
            type: "success",
            message: this.$t("commons.msg.create_success"),
          })
          this.getProjectResourceList()
          this.cancel()
        })
      }
      if (this.authObj.type === "CLUSTER") {
        createClusterResource(this.authObj.projectName, this.authObj.clusterName, {
          resourceType: this.resourceType,
          names: this.form.names
        }).then(() => {
          this.$message({
            type: "success",
            message: this.$t("commons.msg.create_success"),
          })
          this.getProjectResourceList()
          this.cancel()
        })
      }
    },
    openDelete () {
      this.$confirm(this.$t("commons.confirm_message.delete"), this.$t("commons.message_box.prompt"), {
        confirmButtonText: this.$t("commons.button.confirm"),
        cancelButtonText: this.$t("commons.button.cancel"),
        type: "warning"
      }).then(() => {
        const ps = []
        for (const item of this.selects) {
          if (this.authObj.type === "PROJECT") {
            ps.push(deleteProjectResource(this.authObj.projectName, item.name, this.resourceType))
          }
          if (this.authObj.type === "CLUSTER") {
            ps.push(deleteClusterResource(this.authObj.projectName, this.authObj.clusterName, item.name, this.resourceType))
          }
        }
        Promise.all(ps).then(() => {
          this.$message({
            type: "success",
            message: this.$t("commons.msg.delete_success"),
          })
          this.getProjectResourceList()
        })
      })
    },
    changeTab () {
      this.paginationConfig = {
        currentPage: 1,
        pageSize: 10,
        total: 0
      }
      this.getProjectResourceList()
    }
  },
  computed: {
    role: function () {
      if (this.authObj.type === "PROJECT") {
        return ["ADMIN"]
      } else {
        return ["ADMIN", "PROJECT_MANAGER"]
      }
    }
  },
  watch: {
    authObj () {
      this.key++
      this.getProjectResourceList()
    },
  }
}
</script>

<style lang="scss" scoped>
.resource-option {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 12px;
}

.resource-option__meta {
  color: var(--ko-ink-3);
  font-size: 12px;
}
</style>
