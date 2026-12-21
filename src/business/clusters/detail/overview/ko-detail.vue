<template>
  <div v-loading="loading">
    <el-dialog :visible.sync="dialogDetailVisible" :title="$t('cluster.cluster_detail')" :before-close="onCancel" width="760px" :close-on-click-modal="false" append-to-body>
      <div class="ko-detail-body">
        <div class="ko-section-heading">{{$t('cluster.creation.base_setting')}}</div>
        <div class="ko-kv-grid">
          <div class="ko-kv-item"><span class="ko-kv-label">{{$t('cluster.creation.name')}}</span><span class="ko-kv-value">{{clusterDetailInfo.name || '-'}}</span></div>
          <div class="ko-kv-item"><span class="ko-kv-label">{{$t('cluster.creation.name_type')}}</span><span class="ko-kv-value">{{clusterDetailInfo.nodeNameRule || '-'}}</span></div>
          <div class="ko-kv-item">
            <span class="ko-kv-label">{{$t('cluster.creation.provider')}}</span>
            <span class="ko-kv-value">{{clusterDetailInfo.provider === 'plan' ? $t('cluster.creation.provide_plan') : $t('cluster.creation.provide_bare_metal')}}</span>
          </div>
          <div class="ko-kv-item"><span class="ko-kv-label">{{$t('cluster.creation.version')}}</span><span class="ko-kv-value ko-mono">{{clusterDetailInfo.version || '-'}}</span></div>
          <div class="ko-kv-item"><span class="ko-kv-label">{{$t('cluster.creation.arch')}}</span><span class="ko-kv-value ko-mono">{{clusterDetailInfo.architectures || '-'}}</span></div>
          <div class="ko-kv-item"><span class="ko-kv-label">{{$t('cluster.creation.yum_repo')}}</span><span class="ko-kv-value">{{clusterDetailInfo.specConf.yumOperate || '-'}}</span></div>
        </div>

        <div class="ko-section-heading">{{$t('cluster.creation.step2')}}</div>
        <div class="ko-kv-grid">
          <div class="ko-kv-item"><span class="ko-kv-label">{{$t('cluster.creation.node_ip_num')}}</span><span class="ko-kv-value ko-mono">{{loadNodeIPNum(clusterDetailInfo.specConf.kubeNetworkNodePrefix)}}</span></div>
          <div class="ko-kv-item"><span class="ko-kv-label">CgroupDriver</span><span class="ko-kv-value ko-mono">{{clusterDetailInfo.specConf.cgroupDriver || '-'}}</span></div>
          <div class="ko-kv-item"><span class="ko-kv-label">{{$t('cluster.creation.pod_cidr')}}</span><span class="ko-kv-value ko-mono">{{clusterDetailInfo.specConf.kubePodSubnet || '-'}}</span></div>
          <div class="ko-kv-item"><span class="ko-kv-label">{{$t('cluster.creation.service_cidr')}}</span><span class="ko-kv-value ko-mono">{{clusterDetailInfo.specConf.kubeServiceSubnet || '-'}}</span></div>
          <div class="ko-kv-item"><span class="ko-kv-label">{{$t('cluster.creation.proxy_mode')}}</span><span class="ko-kv-value">{{clusterDetailInfo.specConf.kubeProxyMode || '-'}}</span></div>
          <div class="ko-kv-item">
            <span class="ko-kv-label">{{$t('cluster.creation.kubernetes_audit')}}</span>
            <span class="ko-kv-value">{{clusterDetailInfo.specConf.kubernetesAudit === 'yes' ? $t('commons.button.enable') : $t('commons.button.disable')}}</span>
          </div>
          <div class="ko-kv-item"><span class="ko-kv-label">NodePort {{$t('cluster.creation.port_range')}}</span><span class="ko-kv-value ko-mono">{{clusterDetailInfo.specConf.kubeServiceNodePortRange || '-'}}</span></div>
          <div class="ko-kv-item"><span class="ko-kv-label">NodePort {{$t('cluster.creation.address')}}</span><span class="ko-kv-value ko-mono">{{clusterDetailInfo.specConf.nodeportAddress || '-'}}</span></div>
        </div>

        <div class="ko-section-heading">{{$t('cluster.creation.step3')}}</div>
        <div class="ko-kv-grid">
          <div class="ko-kv-item"><span class="ko-kv-label">{{$t('cluster.creation.runtime_type')}}</span><span class="ko-kv-value ko-mono">{{clusterDetailInfo.specRuntime.runtimeType || '-'}}</span></div>
          <div v-if="clusterDetailInfo.specRuntime.runtimeType === 'docker'" class="ko-kv-item">
            <span class="ko-kv-label">{{$t('cluster.creation.docker_mirror_registry')}}</span>
            <span class="ko-kv-value">{{clusterDetailInfo.specRuntime.dockerMirrorRegistry === 'enable' ? $t('commons.button.enable') : $t('commons.button.disable')}}</span>
          </div>
          <div v-if="clusterDetailInfo.specRuntime.runtimeType === 'docker'" class="ko-kv-item">
            <span class="ko-kv-label">{{$t('cluster.creation.docker_remote_api')}}</span>
            <span class="ko-kv-value">{{clusterDetailInfo.specRuntime.dockerRemoteApi === 'enable' ? $t('commons.button.enable') : $t('commons.button.disable')}}</span>
          </div>
          <div v-if="clusterDetailInfo.specRuntime.runtimeType === 'docker'" class="ko-kv-item">
            <span class="ko-kv-label">{{$t('cluster.creation.docker_storage_dir')}}</span>
            <span class="ko-kv-value ko-mono">{{clusterDetailInfo.specRuntime.dockerStorageDir || '-'}}</span>
          </div>
          <div v-if="clusterDetailInfo.specRuntime.runtimeType === 'docker'" class="ko-kv-item">
            <span class="ko-kv-label">{{$t('cluster.creation.subnet')}}</span>
            <span class="ko-kv-value ko-mono">{{clusterDetailInfo.specRuntime.dockerSubnet || '-'}}</span>
          </div>
          <div v-if="clusterDetailInfo.specRuntime.runtimeType === 'containerd'" class="ko-kv-item">
            <span class="ko-kv-label">{{$t('cluster.creation.docker_storage_dir')}}</span>
            <span class="ko-kv-value ko-mono">{{clusterDetailInfo.specRuntime.containerdStorageDir || '-'}}</span>
          </div>
        </div>

        <div class="ko-section-heading">{{$t('cluster.creation.step4')}}</div>
        <div class="ko-kv-grid">
          <div class="ko-kv-item"><span class="ko-kv-label">{{$t('cluster.creation.network_type')}}</span><span class="ko-kv-value">{{clusterDetailInfo.specNetwork.networkType || '-'}}</span></div>
          <div class="ko-kv-item">
            <span class="ko-kv-label">{{$t('cluster.creation.flannel_backend')}}</span>
            <span class="ko-kv-value">
              <span v-if="clusterDetailInfo.specNetwork.networkType !== 'calico'">{{clusterDetailInfo.specNetwork.flannelBackend || '-'}}</span>
              <span v-else>{{clusterDetailInfo.specNetwork.calicoIpv4PoolIpip === 'off' ? 'bgp' : 'ipip'}}</span>
            </span>
          </div>
          <div v-if="clusterDetailInfo.specNetwork.networkType === 'flannel'" class="ko-kv-item">
            <span class="ko-kv-label">{{$t('cluster.creation.network_interface')}}</span>
            <span class="ko-kv-value ko-mono">{{clusterDetailInfo.specNetwork.networkInterface || '-'}}</span>
          </div>
          <div v-if="clusterDetailInfo.specNetwork.networkType === 'calico'" class="ko-kv-item">
            <span class="ko-kv-label">{{$t('cluster.creation.network_cidr')}}</span>
            <span class="ko-kv-value ko-mono">{{clusterDetailInfo.specNetwork.networkCidr || '-'}}</span>
          </div>
          <div v-if="clusterDetailInfo.specNetwork.networkType === 'calico'" class="ko-kv-item">
            <span class="ko-kv-label">{{$t('cluster.creation.network_interface')}}</span>
            <span class="ko-kv-value ko-mono">{{clusterDetailInfo.specNetwork.networkInterface || '-'}}</span>
          </div>
          <div v-if="clusterDetailInfo.specNetwork.networkType === 'cilium' && clusterDetailInfo.specNetwork.flannelBackend === 'Overlay'" class="ko-kv-item">
            <span class="ko-kv-label">{{$t('cluster.creation.tunnel_name')}}</span>
            <span class="ko-kv-value">{{clusterDetailInfo.specNetwork.ciliumTunnelMode || '-'}}</span>
          </div>
          <div v-if="clusterDetailInfo.specNetwork.networkType === 'cilium' && clusterDetailInfo.specNetwork.flannelBackend === 'Native Routing'" class="ko-kv-item">
            <span class="ko-kv-label">{{$t('cluster.creation.native_routing')}}</span>
            <span class="ko-kv-value ko-mono">{{clusterDetailInfo.specNetwork.ciliumNativeRoutingCidr || '-'}}</span>
          </div>
        </div>

        <div class="ko-section-heading">{{$t('cluster.creation.step5')}}</div>
        <div class="ko-kv-grid">
          <div class="ko-kv-item"><span class="ko-kv-label">ETCD {{$t('cluster.creation.etcd_data_dir')}}</span><span class="ko-kv-value ko-mono">{{clusterDetailInfo.specConf.etcdDataDir || '-'}}</span></div>
          <div class="ko-kv-item"><span class="ko-kv-label">ETCD {{$t('cluster.creation.etcd_snapshot_count')}}</span><span class="ko-kv-value ko-mono">{{clusterDetailInfo.specConf.etcdSnapshotCount}}</span></div>
          <div class="ko-kv-item"><span class="ko-kv-label">ETCD {{$t('cluster.creation.etcd_compaction_retention')}}</span><span class="ko-kv-value ko-mono">{{clusterDetailInfo.specConf.etcdCompactionRetention}}</span></div>
          <div class="ko-kv-item"><span class="ko-kv-label">ETCD {{$t('cluster.creation.etcd_max_request')}}</span><span class="ko-kv-value ko-mono">{{clusterDetailInfo.specConf.etcdMaxRequest}}</span></div>
          <div class="ko-kv-item"><span class="ko-kv-label">ETCD {{$t('cluster.creation.etcd_quota_backend')}}</span><span class="ko-kv-value ko-mono">{{clusterDetailInfo.specConf.etcdQuotaBackend}}</span></div>
        </div>

        <template v-if="clusterDetailInfo.specConf.lbMode === 'external'">
          <div class="ko-section-heading">{{$t('cluster.creation.step6_of_bare_metal')}}</div>
          <div class="ko-kv-grid">
            <div class="ko-kv-item"><span class="ko-kv-label">VIP</span><span class="ko-kv-value ko-mono">{{clusterDetailInfo.specConf.lbKubeApiserverIp || '-'}}</span></div>
            <div class="ko-kv-item"><span class="ko-kv-label">{{$t('cluster.creation.port')}}</span><span class="ko-kv-value ko-mono">{{clusterDetailInfo.specConf.kubeApiServerPort || '-'}}</span></div>
          </div>
        </template>
      </div>
      <div slot="footer" class="dialog-footer">
        <el-button @click="onCancel">{{$t('commons.button.close')}}</el-button>
      </div>
    </el-dialog>
  </div>
</template>

<script>
export default {
  name: "KoDetail",
  props: {
    clusterDetailInfo: Object,
    visible: Boolean,
  },
  data() {
    return {
      dialogDetailVisible: false,
      loading: false,
    }
  },
  methods: {
    onCancel() {
      this.dialogDetailVisible = false
      this.$emit("changeVisble", this.dialogDetailVisible)
    },
    loadNodeIPNum(maxNodeNum) {
      return Math.pow(2, 32 - maxNodeNum)
    },
  },
  created() {
    this.dialogDetailVisible = true
  },
}
</script>

<style lang="scss" scoped>
.ko-detail-body {
  max-height: 68vh;
  overflow-y: auto;
  padding-right: 4px;
}
</style>
