<template>
  <layout-content :header="$t('commons.button.import')" :back-to="{ name: 'ClusterList' }">
    <el-alert type="info" show-icon :closable="false" class="import-banner">
      <div slot="title" class="import-banner__title">
        <span>{{$t('cluster.import.import_version_help')}}</span>
        <el-link type="primary" icon="el-icon-position" @click="openMinifest()">{{$t('cluster.import.import_version_link')}}</el-link>
      </div>
    </el-alert>

    <div class="ko-form-panel import-form-panel">
      <el-form :model="form" ref="form" label-position="left" :rules="rules" label-width="140px">
        <el-form-item :label="$t('commons.table.name')" prop="name">
          <el-input v-model="form.name" clearable></el-input>
        </el-form-item>
        <el-form-item :label="$t('cluster.import.authenticate_mode')">
          <el-radio-group v-model="form.authenticationMode" size="small" @change="onAuthenticationModeChange">
            <el-radio-button label="bearer">Bearer Token</el-radio-button>
            <el-radio-button label="certificate">{{ $t('cluster.import.certificate') }}</el-radio-button>
            <el-radio-button label="configFile">{{ $t('cluster.import.config_file') }}</el-radio-button>
          </el-radio-group>
        </el-form-item>

        <el-form-item :label="$t('project.project')" prop="projectName">
          <el-select filterable style="width: 100%" v-model.number="form.projectName" clearable>
            <el-option v-for="item of projects" :key="item.name" :value="item.name">{{ item.name }}</el-option>
          </el-select>
        </el-form-item>
        <el-form-item :label="$t('cluster.creation.arch')" prop="architectures">
          <el-select style="width: 100%" v-model="form.architectures">
            <el-option value="amd64" label="AMD64">AMD64</el-option>
            <el-option value="arm64" label="ARM64">ARM64</el-option>
            <el-option value="all" label="MIXED">MIXED</el-option>
          </el-select>
        </el-form-item>
        <el-form-item label="Router" prop="router">
          <el-input v-model="form.router" :placeholder="$t('cluster.import.router_help')" clearable></el-input>
        </el-form-item>

        <div v-if="form.authenticationMode === 'bearer'">
          <el-form-item label="API Server" prop="apiServer">
            <el-input v-model="form.apiServer" :placeholder="$t('cluster.import.api_server_help')" clearable></el-input>
          </el-form-item>
          <el-form-item label="Token" prop="token">
            <el-input class="mono-textarea" type="textarea" :autosize="{ minRows: 3, maxRows: 6 }" v-model="form.token" clearable></el-input>
          </el-form-item>
        </div>

        <div v-if="form.authenticationMode === 'certificate'">
          <el-form-item label="API Server" prop="apiServer">
            <el-input v-model="form.apiServer" :placeholder="$t('cluster.import.api_server_help')" clearable></el-input>
          </el-form-item>
          <el-form-item label="Certificate" prop="certDataStr">
            <el-input class="mono-textarea" :autosize="{ minRows: 5, maxRows: 10 }" type="textarea" v-model="form.certDataStr" clearable></el-input>
          </el-form-item>
          <el-form-item label="Certificate Key" prop="keyDataStr">
            <el-input class="mono-textarea" :autosize="{ minRows: 5, maxRows: 10 }" type="textarea" v-model="form.keyDataStr" clearable></el-input>
          </el-form-item>
        </div>

        <div v-if="form.authenticationMode === 'configFile'">
          <el-form-item :label="$t('cluster.import.config_content')">
            <el-input class="mono-textarea" :autosize="{ minRows: 6, maxRows: 12 }" type="textarea" v-model="form.configContent"></el-input>
            <div class="upload-inline">
              <el-upload :before-upload="readFile" action="" :show-file-list="false">
                <el-button size="small" icon="el-icon-upload2">{{ $t('commons.button.upload') }}</el-button>
              </el-upload>
            </div>
          </el-form-item>
        </div>

        <el-form-item prop="isKoCluster">
          <el-checkbox v-model="form.isKoCluster">{{$t('cluster.import.is_ko_cluster')}}</el-checkbox>
        </el-form-item>

        <div v-if="dialogKoImportVisible">
          <ko-import :clusterImportInfo="form" @changeVisble="changeVisble" :visible="dialogKoImportVisible" />
        </div>

        <div class="ko-form-footer">
          <el-button @click="onCancel()">{{ $t("commons.button.cancel") }}</el-button>
          <el-button v-if="!form.isKoCluster" type="primary" :loading="loadding" @click="onSubmit" v-preventReClick>{{ $t("commons.button.create") }}</el-button>
          <el-button v-if="form.isKoCluster" type="primary" :loading="loadding" @click="onLoadInfo">{{ $t("cluster.import.load_ko_cluster_info") }}</el-button>
        </div>
      </el-form>
    </div>
  </layout-content>
</template>

<script>
import LayoutContent from "@/components/layout/LayoutContent"
import { allProjects } from "@/api/projects"
import { importCluster } from "@/api/cluster"
import KoImport from "./ko-import.vue"
import Rule from "@/utils/rules"

export default {
  name: "ClusterImport",
  components: { LayoutContent, KoImport },
  data() {
    return {
      loadding: false,
      projects: [],
      hostDatas: [],
      dialogKoImportVisible: false,
      form: {
        name: "",
        apiServer: "",
        token: "",
        router: "",
        projectName: "kubeoperator",
        architectures: "amd64",
        isKoCluster: false,

        authenticationMode: "bearer",
        certDataStr: "-----BEGIN CERTIFICATE-----\n" + "-----END CERTIFICATE-----",
        keyDataStr: "-----BEGIN RSA PRIVATE KEY-----\n" + "-----END RSA PRIVATE KEY-----",
        configContent: "",
      },
      rules: {
        name: [Rule.RequiredRule],
        apiServer: [Rule.RequiredRule],
        token: [Rule.RequiredRule],
        projectName: [Rule.SelectRequiredRule],
        architectures: [Rule.SelectRequiredRule],
        router: [Rule.RequiredRule],
      },
    }
  },
  methods: {
    onSubmit() {
      this.$refs["form"].validate((valid) => {
        if (valid) {
          this.loadding = true
          importCluster(this.form)
            .then(() => {
              this.loadding = false
              this.$router.push({ name: "ClusterList" })
            })
            .catch(() => {
              this.loadding = false
            })
        } else {
          return false
        }
      })
    },
    onAuthenticationModeChange() {
      this.form.certDataStr = ""
      this.form.keyDataStr = ""
      this.form.token = ""
      this.form.configContent = ""
    },
    readFile(file) {
      const reader = new FileReader()
      reader.readAsText(file)
      reader.onload = () => {
        this.form.configContent = reader.result
      }
      return false
    },
    openMinifest() {
      let routeUrl = this.$router.resolve({
        name: "Manifests",
      })
      window.open(routeUrl.href, "_blank")
    },
    changeVisble(val) {
      this.dialogKoImportVisible = val
    },
    getProjects() {
      allProjects().then((data) => {
        this.projects = data.items
      })
    },
    onLoadInfo() {
      this.$refs["form"].validate((valid) => {
        if (valid) {
          this.dialogKoImportVisible = true
        } else {
          return false
        }
      })
    },
    onCancel() {
      this.$router.push({ name: "ClusterList" })
    },
  },
  created() {
    this.getProjects()
  },
}
</script>

<style lang="scss" scoped>
.import-banner {
  margin-bottom: 18px;

  .import-banner__title {
    display: flex;
    align-items: center;
    flex-wrap: wrap;
    gap: 8px;
  }
}

.import-form-panel {
  max-width: 760px;
}

.mono-textarea {
  ::v-deep .el-textarea__inner {
    font-family: var(--ko-font-mono);
    font-size: 12px;
    line-height: 1.5;
  }
}

.upload-inline {
  margin-top: 8px;
}
</style>
