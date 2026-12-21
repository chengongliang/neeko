<template>
  <div class="ko-form-panel license-panel" v-loading="loading">
    <div class="ko-section-heading">
      <span>{{$t('setting.table.license.title')}}</span>
      <span v-if="form.status === 'valid'" class="ko-status-pill is-success">
        <span class="ko-status-dot" aria-hidden="true"></span>
        <span>{{ form.license.edition || form.status }}</span>
      </span>
      <span v-else class="ko-status-pill is-neutral">
        <span class="ko-status-dot" aria-hidden="true"></span>
        <span>{{$t('setting.table.license.communityEdition')}}</span>
      </span>
    </div>

    <DetailCard :title="cardTitle" :items="detailItems" />

    <div class="ko-form-footer">
      <el-button size="small" type="primary" icon="el-icon-upload2" @click="dialogVisible = true">{{ $t('commons.button.import') }}</el-button>
    </div>

    <el-dialog
      :title="$t('setting.table.license.title')"
      :visible.sync="dialogVisible"
      width="480px"
      append-to-body
    >
      <div class="license-apply-row">
        <el-button type="text" icon="el-icon-link" @click="applyLicensee()">{{ $t('setting.apply_licensee') }}</el-button>
      </div>
      <el-upload :on-change="onUploadChange" action="" :auto-upload="false" class="license-upload" drag>
        <i class="el-icon-upload"></i>
        <div class="el-upload__text">{{$t('commons.form.file_upload_help')}}</div>
        <div class="el-upload__tip" slot="tip">{{$t('cluster.detail.backup.local_recover_tips')}}</div>
      </el-upload>
      <div slot="footer" class="dialog-footer">
        <el-button @click="dialogVisible = false">{{ $t('commons.button.cancel') }}</el-button>
        <el-button type="primary" @click="importLicense()">{{ $t('commons.button.import') }}</el-button>
      </div>
    </el-dialog>
  </div>
</template>

<script>
import {getLicense, importLicense} from "@/api/license"
import DetailCard from "@/components/detail-card/index";
export default {
  name: "License",
  components: {DetailCard},
  data() {
    return {
      loading: false,
      form: {
        message: '',
        status: '',
        license: {
          corporation: '',
          product: '',
          edition: '',
          count: '',
          expired: ''
        }
        },
        dialogVisible: false,
        licenseData: {},
        licenseFile: {},
        file: {}
      }
  },
  created() {
    this.loading = true
    getLicense().then( data => {
      this.loading = false
      this.form.license = data.license,
      this.form.status = data.status
    }).finally(() => {
      this.loading = false
    })
  },
  methods: {
    importLicense() {
      const formData = new FormData()
      formData.append('file', this.file.raw)
      importLicense(formData).then(res => {
        if (res.status) {
          this.$message({
            type: 'success',
            message: this.$t('commons.msg.import_success')
          });
          setTimeout(() => location.reload(), 500)
        } else {
          this.$message.error(res.message)
        }
      })
    },
    onUploadChange(file) {
      this.file = file
    },
    applyLicensee() {
      window.open("https://jinshuju.net/f/qc6g44")
    }
  },
  computed: {
    cardTitle() {
      return ''
    },
    detailItems() {
      if (this.form.status == 'invalid') {
        return [
          {
            key: this.$t('setting.license'),
            value: this.$t('setting.table.license.communityEdition')
          }
        ]
      }
      return [
        {
          key: this.$t('setting.table.license.corporation'),
          value: this.form.license.corporation
        },
        {
          key: this.$t('setting.table.license.count'),
          value: this.form.license.count
        },
        {
          key: this.$t('setting.table.license.expiration'),
          value: this.form.license.expired
        },
        {
          key: this.$t('setting.table.license.edition'),
          value: this.form.license.edition
        },
        {
          key: this.$t('setting.table.license.status'),
          value: this.form.status
        }
      ]
    },

  }
}
</script>

<style lang="scss" scoped>
.license-panel {
  max-width: 620px;
}

.license-apply-row {
  margin-bottom: 10px;
}

.license-upload {
  ::v-deep .el-upload,
  ::v-deep .el-upload-dragger {
    width: 100%;
  }
}
</style>
