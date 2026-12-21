<template>
  <el-dropdown trigger="click" @command="handleCommand">
    <button type="button" class="user-trigger">
      <span class="user-avatar" aria-hidden="true">{{ userInitial }}</span>
      <span class="user-name">{{ name }}</span>
      <i class="el-icon-arrow-down user-caret" aria-hidden="true"></i>
    </button>
    <el-dropdown-menu slot="dropdown">
      <div class="personalDropdown">
        <el-dropdown-item command="setting">
          <i class="el-icon-setting dropdown-icon"></i>
          <span>{{ $t("commons.personal.setting") }}</span>
        </el-dropdown-item>
        <el-dropdown-item command="about">
          <i class="el-icon-info dropdown-icon"></i>
          <span>{{ $t("commons.personal.about") }}</span>
        </el-dropdown-item>
        <el-dropdown-item divided command="exit" class="is-danger-item">
          <i class="el-icon-switch-button dropdown-icon"></i>
          <span>{{ $t("commons.personal.exit_system") }}</span>
        </el-dropdown-item>
      </div>
    </el-dropdown-menu>

    <el-dialog
      class="ko-dialog"
      :show-close="true"
      :visible.sync="aboutDialogVisible"
      width="500px"
      append-to-body
    >
      <div class="aboutBackground about-hero">
        <el-image v-if="logoAbout === ''" :src="require('@/assets/KubeOperator-white.png')" class="about-logo"/>
        <el-image v-else :src="logoAbout" class="about-logo"/>
        <p class="about-desc">{{ systemName }} {{ $t("commons.personal.ko_introduction") }}</p>
        <span class="about-version ko-mono">{{ $t("commons.personal.version") }}: v3.16</span>
      </div>
      <div class="about-links">
        <el-link @click="toGithub" class="iconfont iconhuaban88">
          <span>{{ $t("commons.personal.project_url") }}</span>
        </el-link>
        <el-link @click="toIssue" class="iconfont iconbug">
          <span>{{ $t("commons.personal.issue") }}</span>
        </el-link>
        <el-link @click="toTalk" class="iconfont icontaolun">
          <span>{{ $t("commons.personal.talk") }}</span>
        </el-link>
        <el-link @click="toGithubStar" class="iconfont iconStarStar">
          <span>{{ $t("commons.personal.star") }}</span>
        </el-link>
      </div>
    </el-dialog>

    <el-dialog
      :visible.sync="settingDialogVisible"
      :show-close="true"
      :title="$t('commons.personal.setting')"
      width="680px"
      append-to-body
    >
      <el-tabs tab-position="left" v-model="active" @tab-click="handleTabs" class="personal-tabs">
        <el-tab-pane :label="$t('commons.personal.change_password')" name="password">
          <div class="personal-pane">
            <el-form ref="form" label-position="top" :model="form" :rules="rules" size="small">
              <el-form-item :label="$t('commons.personal.original_password')" prop="original">
                <el-input type="password" show-password v-model="form.original"></el-input>
              </el-form-item>
              <el-form-item :label="$t('commons.personal.new_password')" prop="password">
                <el-input type="password" show-password v-model="form.password"></el-input>
              </el-form-item>
              <el-form-item :label="$t('commons.personal.confirm_password')" prop="confirmPassword">
                <el-input type="password" show-password v-model="form.confirmPassword"></el-input>
              </el-form-item>
            </el-form>
            <div class="personal-pane__footer">
              <el-button size="small" @click="closePage">{{ $t("commons.button.cancel") }}</el-button>
              <el-button size="small" type="primary" @click="submit('form')" v-preventReClick>
                {{ $t("commons.button.submit") }}
              </el-button>
            </div>
          </div>
        </el-tab-pane>

        <el-tab-pane :label="$t('message.message')" name="message">
          <div class="personal-pane" v-loading="loading">
            <el-form ref="settingForm" label-position="left" :model="settingForm" label-width="110px" size="small">
              <div class="channel-row">
                <el-form-item class="channel-row__input" :label="$t('message.dingTalk_phone')" prop="dingTalk.account">
                  <el-input v-model="settingForm.dingTalk.account"></el-input>
                </el-form-item>
                <el-switch
                  v-model="settingForm.dingTalk.receive"
                  active-value="ENABLE"
                  inactive-value="DISABLE"
                  :active-text="$t('commons.button.enable')"
                  :inactive-text="$t('commons.button.disable')">
                </el-switch>
              </div>
              <div class="channel-row">
                <el-form-item class="channel-row__input" :label="$t('message.work_wechat_id')" prop="workWeiXin.account">
                  <el-input v-model="settingForm.workWeiXin.account"></el-input>
                </el-form-item>
                <el-switch
                  v-model="settingForm.workWeiXin.receive"
                  active-value="ENABLE"
                  inactive-value="DISABLE"
                  :active-text="$t('commons.button.enable')"
                  :inactive-text="$t('commons.button.disable')">
                </el-switch>
              </div>
              <div class="channel-row">
                <el-form-item class="channel-row__input" :label="$t('message.email')" prop="email.account">
                  <el-input v-model="settingForm.email.account"></el-input>
                </el-form-item>
                <el-switch
                  v-model="settingForm.email.receive"
                  active-value="ENABLE"
                  inactive-value="DISABLE"
                  :active-text="$t('commons.button.enable')"
                  :inactive-text="$t('commons.button.disable')">
                </el-switch>
              </div>
            </el-form>
            <div class="personal-pane__footer">
              <el-button size="small" @click="closePage">{{ $t("commons.button.cancel") }}</el-button>
              <el-button size="small" type="primary" @click="updateSetting()" v-preventReClick>
                {{ $t("commons.button.submit") }}
              </el-button>
            </div>
          </div>
        </el-tab-pane>
      </el-tabs>
    </el-dialog>
  </el-dropdown>
</template>

<script>
import {mapGetters} from "vuex"
import {changePassword} from "@/api/personal-setting"
import {logout} from "@/api/auth"
import store from "@/store"
import Rule from "@/utils/rules"
import {getUserSetting, updateUserSetting} from "@/api/user"

export default {
  name: "PersonalSetting",
  computed: {
    ...mapGetters(["name"]),
    userInitial() {
      return (this.name || "U").slice(0, 1).toUpperCase()
    },
  },
  data () {
    return {
      dialogVisible: false,
      aboutDialogVisible: false,
      settingDialogVisible: false,
      systemName: "",
      logoAbout: "",
      form: {
        name: "",
        original: "",
        password: "",
        confirmPassword: "",
      },
      rules: {
        original: [Rule.RequiredRule, Rule.PasswordRule],
        password: [Rule.RequiredRule, Rule.PasswordRule],
        confirmPassword: [
          Rule.RequiredRule,
          Rule.PasswordRule,
          { validator: this.checkPassword, trigger: "blur" },
        ],
      },
      active: "password",
      settingForm: {
        dingTalk: {},
        email: {},
        local: {},
        workWeiXin: {},
      },
      username: "",
      setting: {},
      loading: false,
    }
  },
  methods: {
    handleCommand (command) {
      switch (command) {
        case "password":
          this.getRole()
          this.dialogVisible = true
          break
        case "exit":
          this.exit()
          break
        case "setting":
          this.settingDialogVisible = true
          break
        default:
          this.aboutDialogVisible = true
          break
      }
    },
    handleTabs (tab) {
      const name = tab.name
      switch (name) {
        case "password":
          this.getRole()
          break
        case "message":
          this.getSetting()
          break
        default:
          this.getRole()
      }
    },
    toGithub () {
      window.open("https://github.com/KubeOperator/KubeOperator", "_blank")
    },
    toIssue () {
      window.open("https://github.com/KubeOperator/KubeOperator/issues", "_blank")
    },
    toTalk () {
      window.open("https://kubeoperator.io/#contact", "_blank")
    },
    exit () {
      logout().then(() => {
        location.reload()
      })
    },
    toGithubStar () {
      window.open("https://github.com/KubeOperator/KubeOperator", "_blank")
    },
    async getRole () {
      const { name } = await store.dispatch("user/getCurrentUser")
      this.form.name = name
      this.username = name
    },
    submit (formName) {
      this.$refs[formName].validate((valid) => {
        if (!valid) {
          return false
        }
        changePassword({
          name: this.form.name,
          original: this.form.original,
          password: this.form.password,
        }).then(() => {
          this.$message({
            type: "success",
            message: this.$t("commons.msg.save_success")
          })
          setTimeout(() => {
            this.exit()
          }, 1500)
        })
      })
    },
    checkPassword (rule, value, callback) {
      if (this.form.password !== this.form.confirmPassword) {
        return callback(new Error(this.$t("commons.personal.confirm_password1_info")))
      }
      callback()
    },
    getSetting () {
      this.loading = true
      getUserSetting(this.username).then(res => {
        this.setting = res || {}
        this.settingForm = (res && res.msgConfig) || { dingTalk: {}, email: {}, local: {}, workWeiXin: {} }
      }).finally(() => {
        this.loading = false
      })
    },
    updateSetting () {
      this.setting.msgConfig = this.settingForm
      updateUserSetting(this.setting).then(() => {
        this.$message({
          type: "success",
          message: this.$t("commons.msg.save_success")
        })
      })
    },
    closePage () {
      this.settingDialogVisible = false
    }
  },
  created () {
    this.getRole()
    if (store.getters.theme) {
      this.systemName = store.getters.theme.systemName
      this.logoAbout = store.getters.theme.logoAbout
    } else {
      this.$store.dispatch("theme/getThemeInfo").then((data) => {
        this.systemName = data.systemName
        this.logoAbout = data.logoAbout
      })
    }
  },
}
</script>

<style lang="scss" scoped>
@import "~@/styles/business/header-menu.scss";

.user-trigger {
  display: inline-flex;
  align-items: center;
  gap: 8px;
  height: 36px;
  padding: 0 10px 0 6px;
  border-radius: 999px;
  border: 1px solid var(--ko-border);
  background-color: var(--ko-surface);
  color: var(--ko-ink-1);
  font-size: 13px;
  font-weight: 500;
  font-family: inherit;
  cursor: pointer;
  transition: background-color 0.15s ease, border-color 0.15s ease;

  &:hover {
    background-color: var(--ko-surface-subtle);
    border-color: var(--ko-border-strong);
  }
}

.user-avatar {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  width: 24px;
  height: 24px;
  border-radius: 50%;
  background-color: var(--ko-primary);
  color: #FFFFFF;
  font-size: 12px;
  font-weight: 600;
}

.user-caret {
  font-size: 11px;
  color: var(--ko-ink-3);
}

.dropdown-icon {
  margin-right: 6px;
}

.is-danger-item {
  color: var(--ko-danger) !important;
}

.about-hero {
  padding: 28px 28px 24px;

  .about-logo {
    height: 34px;
    margin-bottom: 14px;
  }

  .about-desc {
    margin: 0 0 14px;
    font-size: 13px;
    line-height: 1.6;
    color: rgba(255, 255, 255, 0.85);
  }

  .about-version {
    display: inline-block;
    padding: 3px 10px;
    border-radius: 999px;
    background-color: rgba(255, 255, 255, 0.14);
    color: #FFFFFF;
    font-size: 12px;
    font-weight: 500;
  }
}

.about-links {
  display: flex;
  align-items: center;
  justify-content: space-around;
  padding: 16px 20px;
  background-color: var(--ko-surface);
  border-top: 1px solid var(--ko-border);
}

.personal-pane {
  padding: 4px 12px 4px 20px;

  &__footer {
    display: flex;
    justify-content: flex-end;
    gap: 8px;
    margin-top: 20px;
    padding-top: 16px;
    border-top: 1px solid var(--ko-border);
  }
}

.channel-row {
  display: flex;
  align-items: center;
  gap: 16px;
  margin-bottom: 14px;

  &__input {
    flex: 1;
    margin-bottom: 0;
  }
}
</style>
