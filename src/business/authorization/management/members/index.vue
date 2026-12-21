<template>
  <div>
    <complex-table
      :data="data"
      :pagination-config="paginationConfig"
      v-loading="loading"
      :selects.sync="selects"
      @search="getMemberList"
    >
      <template #header>
        <div class="ko-toolbar-actions">
          <el-button size="small" type="primary" icon="el-icon-plus" @click="openCreate()" v-permission="['ADMIN']">
            {{ $t("commons.button.create") }}
          </el-button>
          <el-button size="small" type="danger" plain icon="el-icon-delete" @click="openDelete" :disabled="selects.length === 0" v-permission="['ADMIN']">
            {{ $t("commons.button.delete") }}
          </el-button>
        </div>
      </template>
      <el-table-column type="selection" width="44" fix></el-table-column>
      <el-table-column sortable prop="username" :label="$t('commons.table.name')" min-width="120" show-overflow-tooltip />
      <el-table-column sortable prop="email" :label="$t('user.email')" min-width="170" show-overflow-tooltip />
      <el-table-column sortable prop="role" :label="$t('user.role')" width="130">
        <template v-slot:default="{ row }">
          <el-tag size="mini" type="info">{{ $t("project." + row.role) }}</el-tag>
        </template>
      </el-table-column>
      <el-table-column sortable prop="createdAt" :label="$t('commons.table.create_time')" width="154">
        <template v-slot:default="{ row }">
          <span class="ko-time-cell">{{ row.createdAt | datetimeFormat }}</span>
        </template>
      </el-table-column>
    </complex-table>
    <el-dialog :visible="openCreatePage" :title="title" width="460px" @close="cancel" append-to-body>
      <el-select
        v-model="form.names"
        size="medium"
        multiple
        filterable
        remote
        reserve-keyword
        :placeholder="$t('project.key_words')"
        :remote-method="getUsers"
        :loading="searchUserLoading"
        style="width: 100%"
      >
        <el-option v-for="(item, index) in users" :key="index" :label="item" :value="item"></el-option>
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
import {listProjectMembers, listUsers, createProjectMember, deleteProjectMember} from "@/api/project-member"
import {listClusterMembers, createClusterMember, deleteClusterMember, searchUsers} from "@/api/cluster-member"

export default {
  name: "MemberList",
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
      loading: false,
      openCreatePage: false,
      searchUserLoading: false,
      users: [],
      form: {
        names: []
      },
      selects: [],
      title:"",
    }
  },
  created () {
    this.getMemberList()
  },
  methods: {
    getMemberList () {
      this.loading = true
      const { currentPage, pageSize } = this.paginationConfig
      if (this.authObj.type === "PROJECT") {
        this.title = this.$t('project.add_project_manager')
        listProjectMembers(this.authObj.projectName, currentPage, pageSize).then(data => {
          this.loading = false
          this.data = data.items
          this.paginationConfig.total = data.total
        })
      }
      if (this.authObj.type === "CLUSTER") {
        this.title = this.$t('project.add_cluster_manager')
        listClusterMembers(this.authObj.projectName, this.authObj.clusterName, currentPage, pageSize).then(data => {
          this.loading = false
          this.data = data.items
          this.paginationConfig.total = data.total
        })
      }
    },
    getUsers (query) {
      if (query !== "") {
        this.searchUserLoading = true
        if (this.authObj.type === "PROJECT") {
          listUsers(this.authObj.projectName, query).then(data => {
            this.searchUserLoading = false
            this.users = data.items
          })
        }
        if (this.authObj.type === "CLUSTER") {
          searchUsers(this.authObj.projectName, query).then(data => {
            this.searchUserLoading = false
            this.users = data.items
          })
        }
      }
    },
    openCreate () {
      this.openCreatePage = true
    },
    cancel () {
      this.openCreatePage = false
      this.users = []
      this.form.names = []
    },
    submit () {
      if (this.authObj.type === "CLUSTER") {
        createClusterMember(this.authObj.projectName, this.authObj.clusterName, {
          userNames: this.form.names
        }).then(() => {
          this.$message({
            type: "success",
            message: this.$t("commons.msg.create_success"),
          })
          this.cancel()
          this.getMemberList()
        }).catch(error => {
          this.$message({
            type: "error",
            message: error.error.msg,
          })
        })
      }

      if (this.authObj.type === "PROJECT") {
        createProjectMember(this.authObj.projectName, {
          userNames: this.form.names
        }).then(() => {
          this.$message({
            type: "success",
            message: this.$t("commons.msg.create_success"),
          })
          this.cancel()
          this.getMemberList()
        }).catch(error => {
          this.$message({
            type: "error",
            message: error.error.msg,
          })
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
            ps.push(deleteProjectMember(this.authObj.projectName, item.username))
          }
          if (this.authObj.type === "CLUSTER") {
            ps.push(deleteClusterMember(this.authObj.projectName, this.authObj.clusterName, item.username))
          }
        }
        Promise.all(ps).then(() => {
          this.getMemberList()
          this.$message({
            type: "success",
            message: this.$t("commons.msg.delete_success"),
          })
        })
      })
    },
  },
  computed: {},
  watch: {
    authObj () {
      this.getMemberList()
    }
  }
}
</script>

<style scoped>

</style>
