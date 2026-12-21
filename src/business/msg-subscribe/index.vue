<template>
  <layout-content :header="$t('message.message_subscribe')" v-loading="loading">
    <el-tabs v-model="type" @tab-click="changeType">
      <el-tab-pane :label="$t('message.message_cluster')" name="CLUSTER"></el-tab-pane>
      <el-tab-pane :label="$t('message.message_system')" v-permission="['ADMIN']" name="SYSTEM"></el-tab-pane>
    </el-tabs>
    <div v-if="type === 'CLUSTER'" class="subscribe-filter-bar">
      <div class="filter-field">
        <span class="filter-label">{{ $t("cluster.project") }}</span>
        <el-select size="small" v-model="projectName" @change="changeProject(projectName)" style="width: 200px">
          <el-option v-for="item in projects" :key="item.id" :value="item.name" :label="item.name"></el-option>
        </el-select>
      </div>
      <div class="filter-field">
        <span class="filter-label">{{ $t("cluster.cluster") }}</span>
        <el-select size="small" v-model="resourceName" @change="changeCluster(resourceName)" style="width: 200px">
          <el-option v-for="item in clusters" :key="item.id" :value="item.name" :label="item.name"></el-option>
        </el-select>
      </div>
    </div>
    <complex-table :data="data" :pagination-config="paginationConfig" @search="search" ref="multipleTable">
      <el-table-column :label="$t('commons.table.name')" show-overflow-tooltip fix prop="name" min-width="180">
        <template v-slot:default="{row}">
          <span>{{ $t("message.title." + row.name) }}</span>
        </template>
      </el-table-column>
      <el-table-column :label="$t('message.message_type')" prop="type" width="120" fix>
        <template v-slot:default="{row}">
          <el-tag size="mini" type="info">{{ row.type }}</el-tag>
        </template>
      </el-table-column>
      <el-table-column :label="$t('message.message_in_station')" width="110">
        <template v-slot:default="{row}">
          <el-switch v-model="row.subConfig.local" active-value="ENABLE" inactive-value="DISABLE" @change="changeSubConfig(row)"></el-switch>
        </template>
      </el-table-column>
      <el-table-column :label="$t('message.mail')" width="110">
        <template v-slot:default="{row}">
          <el-switch v-model="row.subConfig.email" active-value="ENABLE" inactive-value="DISABLE" @change="changeSubConfig(row)"></el-switch>
        </template>
      </el-table-column>
      <el-table-column :label="$t('message.work_wechat')" width="110">
        <template v-slot:default="{row}">
          <el-switch v-model="row.subConfig.workWeiXin" active-value="ENABLE" inactive-value="DISABLE" @change="changeSubConfig(row)"></el-switch>
        </template>
      </el-table-column>
      <el-table-column :label="$t('message.dingTalk')" width="110">
        <template v-slot:default="{row}">
          <el-switch v-model="row.subConfig.dingTalk" active-value="ENABLE" inactive-value="DISABLE" @change="changeSubConfig(row)"></el-switch>
        </template>
      </el-table-column>
      <fu-table-operations :buttons="buttons" :label="$t('commons.table.action')" width="84" fix />
    </complex-table>

    <el-dialog :visible.sync="openUserPage" :title="$t('message.user')" width="620px" @close="closeUserListPage" append-to-body>
      <complex-table
        :data="tableUsers"
        :pagination-config="userPageConfig"
        @search="getSubUsers"
        ref="multipleTable"
        :selects.sync="delUsers"
        :loading="userTableLoading"
      >
        <template #header>
          <div class="ko-toolbar-actions">
            <el-button size="small" type="primary" icon="el-icon-plus" @click="addUser()">{{ $t("commons.button.create") }}</el-button>
            <el-button size="small" type="danger" plain icon="el-icon-delete" @click="del(null)" :disabled="delUsers.length === 0">{{ $t("commons.button.delete") }}</el-button>
          </div>
        </template>
        <el-table-column type="selection" width="44" fix></el-table-column>
        <el-table-column :label="$t('commons.table.name')" prop="name" min-width="140" fix />
        <el-table-column :label="$t('setting.email')" prop="email" min-width="180" fix />
        <fu-table-operations :buttons="userButtons" :label="$t('commons.table.action')" width="84" fix />
      </complex-table>
    </el-dialog>

    <el-dialog :visible="openAddPage" :title="$t('message.user')" width="460px" @close="closeAddUser" append-to-body>
      <el-select
        v-model="form.users"
        size="medium"
        multiple
        filterable
        remote
        reserve-keyword
        :placeholder="$t('project.key_words')"
        :remote-method="getUsers"
        value-key="id"
        :loading="searchUserLoading"
        style="width: 100%"
        append-to-body
      >
        <el-option v-for="item in addUsers" :key="item.id" :label="item.name" :value="item.id"></el-option>
      </el-select>
      <template #footer>
        <span class="dialog-footer">
          <el-button @click="closeAddUser">{{ $t("commons.button.cancel") }}</el-button>
          <el-button type="primary" @click="submit" v-preventReClick>{{ $t("commons.button.submit") }}</el-button>
        </span>
      </template>
    </el-dialog>
  </layout-content>
</template>

<script>
import LayoutContent from "@/components/layout/LayoutContent"
import ComplexTable from "@/components/complex-table"
import {
  addSubscribeUser,
  deleteSubscribeUser, getAddSubscribeUsers, getSubScribeUsers,
  searchMsgSubscribe,
  searchMsgSubscribeByName,
  updateMsgSubScribe
} from "@/api/msg-subscribe"
import {getProjectsHasClusters} from "@/api/projects"
import {searchUsersByName} from "@/api/user"

export default {
  name: "",
  components: { LayoutContent, ComplexTable },
  props: {},
  data () {
    return {
      loading: false,
      data: [],
      paginationConfig: {
        currentPage: 1,
        pageSize: 10,
        total: 0,
      },
      type: "CLUSTER",
      resourceName: "",
      projectName: "",
      projects: [],
      clusters: [],
      buttons: [
        {
          label: this.$t("message.user"), icon: "el-icon-user", click: (row) => {
            this.openPage(row)
          }
        },
      ],
      openUserPage: false,
      users: [],
      pageConfig: {
        currentPage: 1,
        pageSize: 10,
      },
      delUsers: [],
      openAddPage: false,
      form: {
        msgSubscribeId: "",
        users: []
      },
      searchUserLoading: false,
      addUsers: [],
      subscribeName: "",
      tableUsers: [],
      userLoading: false,
      subscribe_id: "",
      userPageConfig: {
        currentPage: 1,
        pageSize: 10,
        total: 0,
      },
      selects: [],
      userTableLoading: false,
      userButtons: [{
        label: this.$t("commons.button.delete"), icon: "el-icon-delete", click: (row) => {
          this.del(row.id)
        }
      }]
    }
  },
  methods: {
    search () {
      this.loading = true
      const { currentPage, pageSize } = this.paginationConfig
      searchMsgSubscribe(currentPage, pageSize, this.type, this.resourceName, {}).then(res => {
        this.data = res.items
        this.paginationConfig.total = res.total
      }).finally(() => {
        this.loading = false
      })
    },
    changeType (tab) {
      this.type = tab.name
      this.data = []
      if (this.type === "SYSTEM") {
        this.search()
      } else {
        getProjectsHasClusters().then(res => {
          this.data = []
          this.projects = res
          if (this.projects.length > 0) {
            this.projectName = this.projects[0].name
            this.changeProject(this.projectName)
          }
        })
      }
    },
    changeProject (name) {
      this.clusters = []
      this.resourceName = ""
      this.data = []
      for (const project of this.projects) {
        if (project.name === name) {
          this.clusters = project.clusters
          if (this.clusters.length > 0) {
            this.resourceName = this.clusters[0].name
            this.search()
          }
        }
      }
    },
    changeCluster (name) {
      this.resourceName = name
      this.search()
    },
    changeSubConfig (row) {
      this.loading = true
      updateMsgSubScribe(row).then(() => {
        this.$message({
          type: "success",
          message: this.$t("commons.msg.update_success")
        })
        this.search()
      }).finally(() => {
        this.loading = false
      })
    },
    openPage (row) {
      this.form.msgSubscribeId = row.id
      this.subscribeName = row.name
      this.getSubUsers(row)
    },
    getSubUsers () {
      this.userTableLoading = true
      const { currentPage, pageSize } = this.userPageConfig
      getSubScribeUsers(currentPage, pageSize, this.form.msgSubscribeId, {}).then(res => {
        this.tableUsers = res.items
        this.userPageConfig.total = res.total
        this.openUserPage = true
      }).finally(() => {
        this.userTableLoading = false
      })
    },

    closeUserListPage () {
      this.search()
    },
    handleSelectionChange (val) {
      this.delUsers = val
    },
    addUser () {

      this.openAddPage = true
    },
    closeAddUser () {
      this.openAddPage = false
      this.form.users = []
    },
    submit () {
      this.userLoading = true
      addSubscribeUser(this.form).then(() => {
        this.$message({
          type: "success",
          message: this.$t("commons.msg.create_success"),
        })
        this.closeAddUser()
        searchMsgSubscribeByName(this.type, this.resourceName, this.subscribeName).then(res => {
          this.tableUsers = res.items[0].users
        })
      }).finally(() => {
        this.userLoading = false
      })
    },
    del (userId) {
      let users = []
      if (userId === null) {
        if (this.delUsers.length === 0) {
          return
        }

        for (const user of this.delUsers) {
          users.push(user.id)
        }
      }else {
        users.push(userId)
      }
      const form = {
        msgSubscribeId: this.form.msgSubscribeId,
        users: users,
      }
      this.userLoading = true
      deleteSubscribeUser(form).then(() => {
        this.$message({
          type: "success",
          message: this.$t("commons.msg.delete_success"),
        })
        searchMsgSubscribeByName(this.type, this.resourceName, this.subscribeName).then(res => {
          this.tableUsers = res.items[0].users
        })
      }).finally(() => {
        this.userLoading = false
      })
    },
    getUsers (query) {
      if (query !== "") {
        this.addUsers = []
        this.searchUserLoading = true
        if (this.type === "SYSTEM") {
          searchUsersByName(query).then(data => {
            this.addUsers = data.items
          }).finally(() => {
            this.searchUserLoading = false
          })
        } else {
          getAddSubscribeUsers(query, this.form.msgSubscribeId, this.resourceName).then(data => {
            this.addUsers = data.items
          }).finally(() => {
            this.searchUserLoading = false
          })
        }
      }
    }
  },
  created () {
    getProjectsHasClusters().then(res => {
      this.data = []
      this.projects = res
      if (this.projects.length > 0) {
        this.projectName = this.projects[0].name
        this.changeProject(this.projectName)
      }
    })
  }
}
</script>

<style lang="scss" scoped>
.subscribe-filter-bar {
  display: flex;
  align-items: center;
  flex-wrap: wrap;
  gap: 16px;
  padding: 12px 16px;
  margin-bottom: 14px;
  background-color: var(--ko-surface-subtle);
  border: 1px solid var(--ko-border);
  border-radius: var(--ko-radius-lg);
}

.filter-field {
  display: inline-flex;
  align-items: center;
  gap: 8px;
}

.filter-label {
  font-size: 13px;
  font-weight: 500;
  color: var(--ko-ink-2);
  white-space: nowrap;
}
</style>
