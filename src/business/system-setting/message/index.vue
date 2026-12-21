<template>
  <el-tabs tab-position="left" v-model="type" @tab-click="getAccount">
    <el-tab-pane :label="$t('setting.email')" name="EMAIL">
      <div class="ko-form-panel msg-form-panel">
        <div class="ko-section-heading">{{ $t("setting.email") }}</div>
        <el-form ref="emailForm" v-loading="loading" label-position="left" :rules="emailRules" :model="form" label-width="130px">
          <el-form-item :label="$t('setting.table.mail.smtp')" prop="config.address">
            <el-input v-model="form.config.address"></el-input>
          </el-form-item>
          <el-form-item :label="$t('setting.table.mail.port')" prop="config.port">
            <el-input type="number" v-model.number="form.config.port"></el-input>
          </el-form-item>
          <el-form-item :label="$t('setting.table.mail.username')" prop="config.username">
            <el-input v-model="form.config.username"></el-input>
          </el-form-item>
          <el-form-item :label="$t('setting.table.mail.password')" prop="config.password">
            <el-input type="password" show-password :placeholder="$t('setting.helpInfo.inputPassword')" v-model="form.config.password"></el-input>
          </el-form-item>
          <el-form-item :label="$t('setting.table.mail.testUser')" prop="config.testUser">
            <el-input v-model="form.config.testUser"></el-input>
          </el-form-item>
          <el-form-item :label="$t('setting.table.mail.status')">
            <el-switch
              v-model="form.status"
              active-value="ENABLE"
              inactive-value="DISABLE"
              :active-text="$t('commons.button.enable')"
              :inactive-text="$t('commons.button.disable')"
            />
          </el-form-item>
          <div class="ko-form-footer">
            <el-button @click="verify" :disabled="loading">{{ $t("commons.button.verify") }}</el-button>
            <el-button type="primary" :loading="loading" @click="onSubmit('emailForm')" v-preventReClick>{{ $t("commons.button.submit") }}</el-button>
          </div>
        </el-form>
      </div>
    </el-tab-pane>

    <el-tab-pane :label="$t('setting.table.message.wechat')" name="WORK_WEIXIN">
      <div class="ko-form-panel msg-form-panel">
        <div class="ko-section-heading">{{ $t("setting.table.message.wechatSetting") }}</div>
        <el-form ref="weiXinForm" v-loading="loading" label-position="left" :model="form" label-width="130px" :rules="weiXinRules">
          <el-form-item label="CorpId" prop="config.corpId">
            <el-input v-model="form.config.corpId"></el-input>
          </el-form-item>
          <el-form-item label="AgentId" prop="config.agentId">
            <el-input v-model="form.config.agentId"></el-input>
          </el-form-item>
          <el-form-item label="Secret" prop="config.corpSecret">
            <el-input type="password" show-password v-model="form.config.corpSecret"></el-input>
          </el-form-item>
          <el-form-item :label="$t('setting.table.message.testUser')" prop="config.testUser">
            <el-input v-model="form.config.testUser"></el-input>
          </el-form-item>
          <el-form-item :label="$t('setting.table.message.status')">
            <el-switch
              v-model="form.status"
              active-value="ENABLE"
              inactive-value="DISABLE"
              :active-text="$t('commons.button.enable')"
              :inactive-text="$t('commons.button.disable')"
            />
          </el-form-item>
          <div class="msg-docs-box">
            <div class="msg-docs-links">
              <a href="https://work.weixin.qq.com/api/doc/90000/90135/90665" target="_blank" rel="noopener" class="link-color">{{ $t("setting.table.message.wechatConcept") }}</a>
              <a href="https://work.weixin.qq.com/api/doc/90000/90139/90312" target="_blank" rel="noopener" class="link-color">{{ $t("setting.table.message.wechatLimit") }}</a>
            </div>
            <p class="msg-docs-note">{{ $t("setting.helpInfo.messageInfo") }}</p>
          </div>
          <div class="ko-form-footer">
            <el-button @click="verify" :disabled="loading">{{ $t("commons.button.verify") }}</el-button>
            <el-button type="primary" :loading="loading" @click="onSubmit('weiXinForm')">{{ $t("commons.button.submit") }}</el-button>
          </div>
        </el-form>
      </div>
    </el-tab-pane>

    <el-tab-pane :label="$t('setting.table.message.dingTalk')" name="DING_TALK">
      <div class="ko-form-panel msg-form-panel">
        <div class="ko-section-heading">{{ $t("setting.table.message.dingTalkSetting") }}</div>
        <el-form ref="dingTalkForm" label-position="left" v-loading="loading" :model="form" label-width="140px" :rules="dingTalkRules">
          <el-form-item :label="$t('setting.table.message.webhookAddress')" prop="config.webHook">
            <el-input v-model="form.config.webHook"></el-input>
          </el-form-item>
          <el-form-item label="Secret" prop="config.secret">
            <el-input type="password" show-password v-model="form.config.secret"></el-input>
          </el-form-item>
          <el-form-item :label="$t('setting.table.message.testUser')" prop="config.testUser">
            <el-input v-model="form.config.testUser"></el-input>
          </el-form-item>
          <el-form-item :label="$t('setting.table.message.status')">
            <el-switch
              v-model="form.status"
              active-value="ENABLE"
              inactive-value="DISABLE"
              :active-text="$t('commons.button.enable')"
              :inactive-text="$t('commons.button.disable')"
            />
          </el-form-item>
          <div class="msg-docs-box">
            <div class="msg-docs-links">
              <a href="https://open.dingtalk.com/document/group/assign-a-webhook-url-to-an-internal-chatbot" target="_blank" rel="noopener" class="link-color">{{ $t("setting.table.message.dingTalkConcept") }}</a>
              <a href="https://ding-doc.dingtalk.com/doc#/faquestions/eovtrt" target="_blank" rel="noopener" class="link-color">{{ $t("setting.table.message.dingTalkLimit") }}</a>
            </div>
            <p class="msg-docs-note">{{ $t("setting.helpInfo.messageInfo") }}</p>
          </div>
          <div class="ko-form-footer">
            <el-button @click="verify" :disabled="loading">{{ $t("commons.button.verify") }}</el-button>
            <el-button type="primary" :loading="loading" @click="onSubmit('dingTalkForm')">{{ $t("commons.button.submit") }}</el-button>
          </div>
        </el-form>
      </div>
    </el-tab-pane>
  </el-tabs>
</template>

<script>
import {
  createMsgAccount,
  getMsgAccount, verifyMsgAccount
} from "@/api/system-setting"
import Rule from "@/utils/rules"

export default {
  name: "Message",
  data () {
    return {
      dingTalk: {
        vars: {},
        tab: ""
      },
      loading: false,
      emailRules: {
        config: {
          address: [Rule.RequiredRule],
          port: [Rule.RequiredRule],
          username: [Rule.RequiredRule],
          password: [Rule.RequiredRule],
          testUser: [Rule.RequiredRule],
        },
        status: [Rule.RequiredRule],
      },
      weiXinRules: {
        config: {
          corpId: [Rule.RequiredRule],
          agentId: [Rule.RequiredRule],
          corpSecret: [Rule.RequiredRule],
          testUser: [Rule.RequiredRule],
        },
        status: [Rule.RequiredRule],
      },
      dingTalkRules: {
        config: {
          secret: [Rule.RequiredRule],
          testUser: [Rule.RequiredRule],
          webHook: [Rule.RequiredRule],
        },
        status: [Rule.RequiredRule],
      },
      type: "EMAIL",
      form: {
        config: {}
      }
    }
  },
  methods: {
    getAccount () {
      getMsgAccount(this.type).then(res => {
        this.form = res
        this.form.config.port = res?.config?.port ? res.config.port : null
      })
    },
    verify () {
      this.loading = true
      verifyMsgAccount(this.form).then(() => {
        this.$message({
          type: "success",
          message: this.$t("commons.msg.verify_success")
        })
      }).finally(() => {
        this.loading = false
      })
    },
    onSubmit (formName) {
      this.$refs[formName].validate((valid) => {
        if (!valid) {
          return
        }
        this.loading = true
        createMsgAccount(this.form).then(() => {
          this.$message({
            type: "success",
            message: this.$t("commons.msg.save_success")
          })
        }).finally(() => {
          this.loading = false
        })
      })
    }
  },
  computed: {},
  created () {
    this.getAccount()
  }
}
</script>

<style lang="scss" scoped>
.msg-form-panel {
  max-width: 720px;
}

.msg-docs-box {
  padding: 12px 14px;
  border-radius: var(--ko-radius-md);
  background-color: var(--ko-surface-subtle);
  border: 1px solid var(--ko-border);
}

.msg-docs-links {
  display: flex;
  flex-direction: column;
  gap: 4px;
}

.link-color {
  color: var(--ko-primary);
  font-size: 12px;

  &:hover {
    text-decoration: underline;
  }
}

.msg-docs-note {
  margin: 8px 0 0;
  font-size: 12px;
  line-height: 1.5;
  color: var(--ko-ink-3);
}
</style>
