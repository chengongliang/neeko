<template>
  <div class="node-detail-scroll">
    <div class="ko-section-heading">{{$t('cluster.detail.node.base_infomation')}}</div>
    <div class="ko-kv-grid">
      <div class="ko-kv-item"><span class="ko-kv-label">Name</span><span class="ko-kv-value ko-mono">{{DetaiInfo.metadata.name}}</span></div>
      <div class="ko-kv-item"><span class="ko-kv-label">Kernel Version</span><span class="ko-kv-value ko-mono">{{DetaiInfo.status.nodeInfo.kernelVersion}}</span></div>
      <div class="ko-kv-item"><span class="ko-kv-label">OS Image</span><span class="ko-kv-value">{{DetaiInfo.status.nodeInfo.osImage}}</span></div>
      <div class="ko-kv-item"><span class="ko-kv-label">Container Runtime</span><span class="ko-kv-value ko-mono">{{DetaiInfo.status.nodeInfo.containerRuntimeVersion}}</span></div>
      <div class="ko-kv-item"><span class="ko-kv-label">Kubelet Version</span><span class="ko-kv-value ko-mono">{{DetaiInfo.status.nodeInfo.kubeletVersion}}</span></div>
      <div class="ko-kv-item"><span class="ko-kv-label">KubeProxy Version</span><span class="ko-kv-value ko-mono">{{DetaiInfo.status.nodeInfo.kubeProxyVersion}}</span></div>
      <div class="ko-kv-item"><span class="ko-kv-label">Operating System</span><span class="ko-kv-value">{{DetaiInfo.status.nodeInfo.operatingSystem}}</span></div>
      <div class="ko-kv-item"><span class="ko-kv-label">Architecture</span><span class="ko-kv-value ko-mono">{{DetaiInfo.status.nodeInfo.architecture}}</span></div>
    </div>

    <div class="ko-section-heading">{{$t('cluster.detail.node.label')}}</div>
    <table class="myTable ko-dialog-table">
      <tbody>
        <tr v-for="(value, name) in DetaiInfo.metadata.labels" :key="name">
          <td class="ko-mono">{{name}}</td>
          <td class="ko-mono">{{value}}</td>
        </tr>
      </tbody>
    </table>

    <div class="ko-section-heading">{{$t('cluster.detail.node.status')}}</div>
    <el-table :data="DetaiInfo.status.conditions" border size="small">
      <el-table-column prop="type" min-width="110" show-overflow-tooltip label="Type" />
      <el-table-column prop="status" width="84" label="Status">
        <template v-slot:default="{row}">
          <el-tag size="mini" :type="(row.type === 'Ready' ? row.status === 'True' : row.status === 'False') ? 'success' : 'warning'">
            {{ row.status }}
          </el-tag>
        </template>
      </el-table-column>
      <el-table-column prop="lastTransitionTime" width="150" label="Time">
        <template v-slot:default="{row}">
          <span class="ko-time-cell">{{ row.lastTransitionTime | datetimeFormat }}</span>
        </template>
      </el-table-column>
      <el-table-column prop="reason" show-overflow-tooltip min-width="120" label="Reason" />
      <el-table-column prop="message" show-overflow-tooltip min-width="160" label="Message" />
    </el-table>
  </div>
</template>

<script>
export default {
  name: "NodeDetail",
  props: {
    DetaiInfo: Object,
  },
}
</script>

<style lang="scss" scoped>
.node-detail-scroll {
  max-height: 64vh;
  overflow-y: auto;
  padding-right: 4px;
}
</style>