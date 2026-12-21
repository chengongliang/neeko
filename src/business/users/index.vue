<template>
  <layout-content :header="$t('user.user')">
    <complex-table
      :data="data"
      :search-config="searchConfig"
      :pagination-config="paginationConfig"
      @search="search"
      v-loading="loading"
      :selects.sync="selects"
      :fit="true"
    >
      <template #header>
        <div class="ko-toolbar-actions">
          <el-button size="small" type="primary" icon="el-icon-plus" @click="create()">{{ $t("commons.button.create") }}</el-button>
          <el-button size="small" icon="el-icon-key" @click="onGrant()">{{ $t("commons.button.authorize") }}</el-button>
          <el-button size="small" type="danger" plain icon="el-icon-delete" :disabled="selects.length === 0" @click="del()">{{ $t("commons.button.delete") }}</el-button>
        </div>
      </template>
      <el-table-column type="selection" width="44" fix></el-table-column>
      <el-table-column sortable :label="$t('commons.table.name')" prop="name" min-width="130" show-overflow-tooltip>
        <template v-slot:default="{row}">
          <span class="user-name">{{ row.name }}</span>
        </template>
      </el-table-column>
      <el-table-column sortable :label="$t('user.email')" prop="email" min-width="180" show-overflow-tooltip />
      <el-table-column sortable prop="status" :label="$t('commons.table.status')" width="100">
        <template v-slot:default="{row}">
          <el-switch
            :disabled="currentUser.user && (currentUser.user.name === row.name || row.name === 'admin')"
            @change="changeStatus(row)"
            v-model="row.status"
            active-value="active"
            inactive-value="passive"
          />
        </template>
      </el-table-column>
      <el-table-column sortable prop="type" :label="$t('user.type')" width="110">
        <template v-slot:default="{row}">
          <el-tag size="mini" :type="row.type === 'LDAP' ? '' : 'info'">
            {{ row.type === 'LDAP' ? $t("user.ldap") : $t("user.local") }}
          </el-tag>
        </template>
      </el-table-column>
      <el-table-column sortable prop="role" :label="$t('user.role')" width="120">
        <template v-slot:default="{row}">
          <el-tag size="mini" :type="row.role === 'admin' ? 'warning' : 'info'">
            {{ $t(`commons.role.${row.role}`) }}
          </el-tag>
        </template>
      </el-table-column>
      <el-table-column sortable :label="$t('commons.table.create_time')" prop="createdAt" width="154">
        <template v-slot:default="{row}">
          <span class="ko-time-cell">{{ row.createdAt | datetimeFormat }}</span>
        </template>
      </el-table-column>
      <fu-table-operations :buttons="buttons" :label="$t('commons.table.action')" width="110" fix />
    </complex-table>
  </layout-content>
</template>

<script>
import LayoutContent from "@/components/layout/LayoutContent"
import {searchUsers, deleteUser, updateUser} from "@/api/user"
import ComplexTable from "@/components/complex-table"
import {getSession} from "@/api/auth"


export default {
  name: "UserList",
  components: { ComplexTable, LayoutContent },
  data () {
    return {
      buttons: [
        {
          label: this.$t("commons.button.edit"), icon: "el-icon-edit", click: (row) => {
            this.$router.push({ name: "UserEdit", params: { name: row.name } })
          }
        },
        {
          label: this.$t("commons.button.delete"), icon: "el-icon-delete", click: (row) => {
            this.del(row.name)
          }, disabled: (row) => {
            return this.currentUser.user.name === row.name || row.name === "admin"
          }
        },
      ],
      searchConfig: {
        quickPlaceholder: this.$t("commons.search.quickSearch"),
        components: [
          { field: "name", label: this.$t("commons.table.name"), component: "FuComplexInput", defaultOperator: "eq" },
          {
            field: "is_active",
            label: this.$t("commons.table.status"),
            component: "FuComplexSelect",
            options: [
              { label: this.$t("commons.status.active"), value: 1 },
              { label: this.$t("commons.status.passive"), value: 0 },
            ],
            multiple: true
          },
          {
            field: "is_admin",
            label: this.$t("user.role"),
            component: "FuComplexSelect",
            options: [
              { label: this.$t("commons.role.admin"), value: 1 },
              { label: this.$t("commons.role.user"), value: 0 },
            ],
            multiple: true
          },
          {
            field: "created_at",
            label: this.$t("commons.table.create_time"),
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
      loading: false,
      selects: [],
      currentUser: {}
    }
  },
  methods: {
    create () {
      this.$router.push({ name: "UserCreate" })
    },
    onGrant() {
      this.$router.push({ name: "ProjectAuthorizationList" })
    },
    search (condition) {
      this.loading = true
      const { currentPage, pageSize } = this.paginationConfig
      searchUsers(currentPage, pageSize, condition).then(data => {
        this.loading = false
        this.data = data.items
        this.paginationConfig.total = data.total
      })
    },
    del (name) {
      this.$confirm(this.$t("commons.confirm_message.delete"), this.$t("commons.message_box.prompt"), {
        confirmButtonText: this.$t("commons.button.confirm"),
        cancelButtonText: this.$t("commons.button.cancel"),
        type: "warning"
      }).then(() => {
        if (name) {
          deleteUser(name).then(() => {
            this.search()
            this.$message({
              type: "success",
              message: `${name}${this.$t("commons.msg.delete_success")}!`
            })
          })
        } else {
          const ps = []
          for (const item of this.selects) {
            ps.push(deleteUser(item.name))
          }
          Promise.all(ps).then(() => {
            this.search()
            this.$message({
              type: "success",
              message: this.$t("commons.msg.delete_success"),
            })
          })
        }
      })
    },
    changeStatus (row) {
      updateUser(row.name, row).then(() => {
        this.$message({
          type: "success",
          message: `${this.$t("commons.msg.save_success")}!`
        })
        this.search()
      })
    }
  },
  created () {
    getSession().then(res => {
      this.currentUser = res
      this.search()
    })
  },
}
</script>
<style scoped lang="scss">
</style>
