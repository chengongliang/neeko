<template>
  <div class="kubepi-setting">
    <el-alert :title="$t('automatic.kubepi_admin_help')" type="info" show-icon :closable="false" class="setting-alert" />
    <div class="ko-form-panel kubepi-form-panel">
      <el-form ref="form" v-loading="loading" label-position="left" :rules="rules" :model="form" label-width="110px">
        <el-form-item :label="$t('login.username')">
          <span class="ko-code-inline">admin</span>
        </el-form-item>
        <el-form-item :label="$t('login.password')" prop="bindPassword">
          <el-input @input="attachable = false" :placeholder="$t('setting.kubepi_password_help')" type="password" show-password v-model="form.bindPassword"></el-input>
        </el-form-item>
        <div class="ko-form-footer">
          <el-button v-if="!attachable" type="primary" plain @click="testConnection" v-preventReClick>{{ $t("commons.button.test_connection") }}</el-button>
          <el-button v-if="attachable" type="primary" :loading="loading" @click="onSubmit" v-preventReClick>{{ $t('commons.button.submit') }}</el-button>
        </div>
      </el-form>
    </div>
  </div>
</template>

<script>
import { bindUser, getBindInfo, testKubepiConn} from "@/api/system-setting"
import Rule from "@/utils/rules"

export default {
  name: "EMail",
  data() {
    return {
      form: {
        sourceType: "ADMIN",
        bindUser: "admin",
        bindPassword: "",
      },
      loading: false,
      rules: {
        bindPassword: [Rule.RequiredRule],
      },
      attachable: false,
    }
  },
  methods: {
    testConnection() {
      this.$refs.form.validate((valid) => {
        if (!valid) {
          return false
        }
        let data = {
          bindUser: "admin",
          bindPassword: this.form.bindPassword,
        }
        testKubepiConn(data).then(() => {
          this.$message({
            type: "success",
            message: this.$t("setting.kubepi_conn_successful"),
          })
          this.attachable = true
        })
      })
    },
    onSubmit() {
      this.$refs.form.validate((valid) => {
        if (!valid) {
          return false
        }
        this.loading = true
        this.form.bindUser = "admin"
        bindUser(this.form)
          .then(() => {
            this.loading = false
            this.$message({
              type: "success",
              message: this.$t("commons.msg.save_success"),
            })
          })
          .finally(() => {
            this.loading = false
          })
      })
    },
  },
  created() {
    getBindInfo({ sourceType: "ADMIN" }).then((data) => {
      this.form.bindUser = data.bindUser
    })
  },
}
</script>

<style lang="scss" scoped>
.setting-alert {
  margin-bottom: 16px;
}

.kubepi-form-panel {
  max-width: 560px;
}
</style>
