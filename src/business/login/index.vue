<template>
  <div class="login-page">
    <div class="login-shell" v-loading="loading">
      <div class="login-brand">
        <template v-if="loginImage !== ''">
          <el-image class="login-custom-image" :src="loginImage" fit="cover" />
        </template>
        <template v-else>
          <div class="login-brand__inner">
            <img :src="require('@/assets/KubeOperator-white.png')" :alt="systemName" class="login-brand__logo" />
            <div class="login-brand__body">
              <div class="login-brand__eyebrow">KUBERNETES LIFECYCLE CONTROL PLANE</div>
              <h1 class="login-brand__headline">{{ systemName }}</h1>
              <p class="login-brand__desc">
                {{ $t("commons.personal.ko_introduction") }}
              </p>
              <ul class="login-brand__points">
                <li>
                  <i class="el-icon-circle-check" aria-hidden="true"></i>
                  <span>{{ $t("cluster.cluster") }} &amp; {{ $t("cluster.upgrade.roadmap_title") }}</span>
                </li>
                <li>
                  <i class="el-icon-circle-check" aria-hidden="true"></i>
                  <span>{{ $t("cluster.upgrade.preflight") }}</span>
                </li>
                <li>
                  <i class="el-icon-circle-check" aria-hidden="true"></i>
                  <span>{{ $t("route.manifest") }} &amp; {{ $t("route.host") }}</span>
                </li>
              </ul>
            </div>
            <div class="login-brand__footer ko-mono">
              KubeOperator Platform
            </div>
          </div>
        </template>
      </div>

      <div class="login-panel">
        <div class="login-panel__header">
          <h2 class="login-panel__title">{{ $t("commons.button.login") }}</h2>
          <p class="login-panel__subtitle">{{ $t("login.welcome") }}</p>
        </div>

        <el-alert
          v-if="authError"
          type="error"
          :title="authError"
          show-icon
          :closable="false"
          class="login-error-alert"
        />

        <el-form :model="form" :rules="rules" ref="form" label-position="top" size="medium" class="login-form">
          <el-form-item :label="$t('login.username')" prop="username">
            <el-input
              v-model="form.username"
              :placeholder="$t('login.username')"
              prefix-icon="el-icon-user"
              autocomplete="username"
              autofocus
            />
          </el-form-item>

          <el-form-item :label="$t('login.password')" prop="password">
            <el-input
              type="password"
              v-model="form.password"
              :placeholder="$t('login.password')"
              prefix-icon="el-icon-lock"
              show-password
              autocomplete="current-password"
              maxlength="30"
            />
          </el-form-item>

          <el-form-item v-if="hasCode" :label="$t('login.captcha')" prop="code">
            <div class="captcha-row">
              <el-input v-model="form.code" :placeholder="$t('login.captcha')" />
              <button
                type="button"
                class="captcha-btn"
                :aria-label="$t('commons.button.refresh')"
                @click="createCaptcha"
              >
                <el-image class="captcha-img" :src="captcha.image" fit="contain"></el-image>
              </button>
            </div>
          </el-form-item>

          <div class="login-actions">
            <el-button
              type="primary"
              class="login-submit"
              :loading="loading"
              @click="submit('form')"
              size="medium"
            >
              {{ $t("commons.button.login") }}
            </el-button>
          </div>

          <div class="login-secondary">
            <el-button type="text" class="forget-btn" @click="forgetPassword">
              {{ $t("login.forget_password") }}?
            </el-button>
          </div>
        </el-form>
      </div>
    </div>

    <el-dialog :title="$t('login.reset_password')" :visible.sync="opened" width="440px" v-loading="loadingPage">
      <el-form :model="forgetForm" :rules="forgetRules" ref="forgetForm" label-position="top" size="small">
        <el-form-item :label="$t('login.username')" prop="username">
          <el-input v-model="forgetForm.username" :placeholder="$t('login.username')" />
        </el-form-item>
        <el-form-item :label="$t('login.email')" prop="email">
          <el-input v-model="forgetForm.email" :placeholder="$t('login.email')" />
        </el-form-item>
      </el-form>
      <span slot="footer" class="dialog-footer">
        <el-button size="small" @click="opened = false">{{ $t("commons.button.cancel") }}</el-button>
        <el-button size="small" type="primary" :loading="loadingPage" @click="submitForget('forgetForm')">
          {{ $t("commons.button.submit") }}
        </el-button>
      </span>
    </el-dialog>
  </div>
</template>

<script>
import { getCaptcha, resetPassword } from "@/api/auth"
import store from "@/store"

export default {
  name: "Login",
  data() {
    return {
      loading: false,
      authError: "",
      form: {
        username: "",
        password: "",
        captchaId: "",
        code: "",
      },
      rules: {
        username: [{ required: true, message: this.$tm("commons.validate.input", "login.username"), trigger: "blur" }],
        password: [
          { required: true, message: this.$tm("commons.validate.input", "login.password"), trigger: "blur" },
          { min: 6, max: 30, message: this.$t("commons.validate.limit", [6, 30]), trigger: "blur" },
        ],
        code: [{ required: true, message: this.$tm("commons.validate.input", "login.captcha"), trigger: "blur" }],
      },
      msg: "",
      redirect: undefined,
      otherQuery: {},
      systemName: this.$t("login.title"),
      loginImage: "",
      captcha: {
        image: "",
      },
      hasCode: false,
      opened: false,
      forgetForm: {
        username: "",
        email: "",
      },
      forgetRules: {
        username: [{ required: true, message: this.$tm("commons.validate.input", "login.username"), trigger: "blur" }],
        email: [{ required: true, message: this.$tm("commons.validate.input", "login.email"), trigger: "blur" }],
      },
      loadingPage: false,
    }
  },
  watch: {
    $route: {
      handler: function (route) {
        const query = route.query
        if (query) {
          this.redirect = query.redirect
          this.otherQuery = this.getOtherQuery(query)
        }
      },
      immediate: true,
    },
  },
  created: function () {
    document.addEventListener("keydown", this.watchEnter)
    this.getSystemName()
    this.checkErrorNum()
  },
  destroyed() {
    document.removeEventListener("keydown", this.watchEnter)
  },
  methods: {
    watchEnter(e) {
      let keyCode = e.keyCode
      if (keyCode === 13) {
        if (this.opened) {
          this.submitForget("forgetForm")
        } else {
          this.submit("form")
        }
      }
    },
    submit(form) {
      this.$refs[form].validate((valid) => {
        if (valid) {
          this.loading = true
          this.authError = ""
          this.form.captchaId = this.captcha.captchaId
          this.$store
            .dispatch("user/login", this.form)
            .then(() => {
              this.$router.push({ path: this.redirect || "/", query: this.otherQuery })
              this.loading = false
              localStorage.removeItem("loginErrorNum")
            })
            .catch((error) => {
              this.handleError(error)
              this.loading = false
            })
        } else {
          return false
        }
      })
    },
    getOtherQuery(query) {
      return Object.keys(query).reduce((acc, cur) => {
        if (cur !== "redirect") {
          acc[cur] = query[cur]
        }
        return acc
      }, {})
    },
    getSystemName() {
      if (store.getters.theme) {
        this.systemName = store.getters.theme.systemName || "KubeOperator"
        this.loginImage = store.getters.theme.loginImage || ""
      } else {
        this.$store.dispatch("theme/getThemeInfo").then((data) => {
          this.systemName = data.systemName || "KubeOperator"
          this.loginImage = data.loginImage || ""
        }).catch(() => {
          this.systemName = "KubeOperator"
        })
      }
    },
    checkErrorNum() {
      if (localStorage.getItem("loginErrorNum") != null) {
        const loginErrorNum = Number(localStorage.getItem("loginErrorNum"))
        if (loginErrorNum >= 3) {
          this.createCaptcha()
        }
      }
    },
    createCaptcha() {
      getCaptcha().then((res) => {
        this.captcha = res
        this.hasCode = true
      })
    },
    forgetPassword() {
      this.opened = true
    },
    submitForget(form) {
      this.$refs[form].validate((valid) => {
        if (!valid) {
          return false
        }
        this.loadingPage = true
        resetPassword(this.forgetForm)
          .then(() => {
            this.$message({
              type: "success",
              message: this.$t("login.reset_message"),
            })
            this.opened = false
            this.loadingPage = false
          })
          .finally(() => {
            this.loadingPage = false
          })
      })
    },
    handleError(error) {
      this.msg = error
      const serverMsg = error && error.response && error.response.data && (error.response.data.msg || error.response.data)
      if (typeof serverMsg === "string" && serverMsg.trim()) {
        this.authError = serverMsg
      }
      if (localStorage.getItem("loginErrorNum") != null) {
        const loginErrorNum = Number(localStorage.getItem("loginErrorNum"))
        if (loginErrorNum >= 3) {
          this.createCaptcha()
        } else {
          const newNum = loginErrorNum + 1
          localStorage.setItem("loginErrorNum", newNum.toString())
        }
      } else {
        localStorage.setItem("loginErrorNum", "1")
      }
    },
  },
}
</script>

<style lang="scss" scoped>
@import "../../styles/common/variables";

.login-page {
  min-height: 100vh;
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 24px;
  background:
    radial-gradient(circle at 12% 18%, rgba(37, 99, 235, 0.12), transparent 36%),
    radial-gradient(circle at 88% 82%, rgba(14, 165, 233, 0.10), transparent 38%),
    #EEF2F6;
}

.login-shell {
  width: 960px;
  max-width: 100%;
  min-height: 540px;
  display: flex;
  border-radius: 14px;
  overflow: hidden;
  background-color: var(--ko-surface);
  border: 1px solid var(--ko-border);
  box-shadow: 0 24px 48px -12px rgba(15, 23, 42, 0.16);
}

.login-brand {
  width: 45%;
  position: relative;
  background:
    radial-gradient(circle at 80% 20%, rgba(59, 130, 246, 0.34), transparent 50%),
    linear-gradient(155deg, #0F172A 0%, #172554 55%, #1E3A8A 100%);
  color: #FFFFFF;
  display: flex;
  flex-direction: column;

  &__inner {
    flex: 1;
    display: flex;
    flex-direction: column;
    justify-content: space-between;
    padding: 36px 36px 28px;
  }

  &__logo {
    height: 34px;
    width: auto;
    align-self: flex-start;
    object-fit: contain;
  }

  &__body {
    margin: auto 0;
    padding: 28px 0;
  }

  &__eyebrow {
    font-size: 11px;
    font-weight: 600;
    letter-spacing: 0.1em;
    color: #93C5FD;
    margin-bottom: 10px;
  }

  &__headline {
    margin: 0 0 14px;
    font-size: 28px;
    font-weight: 700;
    line-height: 1.25;
    color: #FFFFFF;
  }

  &__desc {
    margin: 0 0 24px;
    font-size: 13.5px;
    line-height: 1.65;
    color: rgba(226, 232, 240, 0.88);
  }

  &__points {
    list-style: none;
    padding: 0;
    margin: 0;
    display: flex;
    flex-direction: column;
    gap: 10px;

    li {
      display: flex;
      align-items: center;
      gap: 10px;
      font-size: 13px;
      color: #E2E8F0;

      i {
        color: #60A5FA;
        font-size: 15px;
      }
    }
  }

  &__footer {
    font-size: 12px;
    color: rgba(148, 163, 184, 0.85);
    padding-top: 16px;
    border-top: 1px solid rgba(255, 255, 255, 0.1);
  }
}

.login-custom-image {
  width: 100%;
  height: 100%;
}

.login-panel {
  flex: 1;
  padding: 44px 48px;
  display: flex;
  flex-direction: column;
  justify-content: center;
  background-color: var(--ko-surface);

  &__header {
    margin-bottom: 24px;
  }

  &__title {
    margin: 0 0 6px;
    font-size: 24px;
    font-weight: 700;
    color: var(--ko-ink-1);
  }

  &__subtitle {
    margin: 0;
    font-size: 13.5px;
    color: var(--ko-ink-3);
  }
}

.login-error-alert {
  margin-bottom: 18px;
}

.login-form {
  ::v-deep .el-form-item {
    margin-bottom: 18px;
  }

  ::v-deep .el-form-item__label {
    padding-bottom: 6px;
    line-height: 1.4;
    font-size: 13px;
    font-weight: 600;
    color: var(--ko-ink-2);
  }

  ::v-deep .el-input__inner {
    height: 40px;
    line-height: 40px;
  }
}

.captcha-row {
  display: flex;
  align-items: center;
  gap: 10px;
}

.captcha-btn {
  padding: 2px;
  border: 1px solid var(--ko-border-strong);
  border-radius: var(--ko-radius-md);
  background: var(--ko-surface-subtle);
  cursor: pointer;
  height: 40px;
  width: 112px;
  flex-shrink: 0;
  overflow: hidden;

  &:hover {
    border-color: var(--ko-primary);
  }
}

.captcha-img {
  width: 100%;
  height: 100%;
  display: block;
}

.login-actions {
  margin-top: 24px;
}

.login-submit {
  width: 100%;
  height: 42px;
  font-size: 14px;
  font-weight: 600;
}

.login-secondary {
  margin-top: 14px;
  display: flex;
  justify-content: flex-end;
}

.forget-btn {
  padding: 4px 0;
  font-size: 13px;
  color: var(--ko-ink-3);

  &:hover {
    color: var(--ko-primary);
  }
}

@media only screen and (max-width: 860px) {
  .login-shell {
    flex-direction: column;
    width: 480px;
    min-height: auto;
  }

  .login-brand {
    width: 100%;

    &__inner {
      padding: 24px 28px;
    }

    &__body {
      padding: 16px 0 8px;
    }

    &__points,
    &__footer {
      display: none;
    }
  }

  .login-panel {
    padding: 28px;
  }
}
</style>
