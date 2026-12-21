<template>
  <layout-content :header="$t('project.project')" :description="$t('project.header_description')" v-loading="loading">
    <div class="auth-layout">
      <div class="auth-tree-panel">
        <el-tree
          class="filter-tree"
          :default-expand-all="true"
          :data="resources"
          :props="props"
          node-key="id"
          :default-expanded-keys="expendKey"
          :current-node-key="currentKey"
          ref="tree"
          :highlight-current="true"
          @node-click="toPage"
        >
          <span class="custom-tree-node" slot-scope="{ node, data }">
            <i v-if="data.type === 'CLUSTER'" class="iconfont iconcluster tree-icon"></i>
            <i v-if="data.type === 'PROJECT'" class="iconfont iconproject tree-icon"></i>
            <i v-if="data.type === 'PROJECT_LIST'" class="iconfont iconprojectmanage tree-icon"></i>
            <span class="tree-label" :title="node.label">{{ node.label }}</span>
          </span>
        </el-tree>
      </div>
      <div class="auth-content-panel">
        <management :auth-obj.sync="authObj" v-if="authObj.type !== 'PROJECT_LIST'"></management>
        <project-list @refresh="getTree" v-if="authObj.type === 'PROJECT_LIST'"></project-list>
      </div>
    </div>
  </layout-content>
</template>

<script>
import LayoutContent from "@/components/layout/LayoutContent"
import {getResourceTree} from "@/api/authorization"
import Management from "@/business/authorization/management"
import ProjectList from "@/business/authorization/projects"
import store from "@/store"

export default {
  name: "ProjectAuthorizationList",
  components: { ProjectList, Management, LayoutContent },
  props: ["expendType", "expendName"],
  data () {
    return {
      resources: [{
        id: 0,
        label: this.$t("project.list"),
        type: "PROJECT_LIST",
        children: []
      }],
      props: {
        children: "children",
        label: "label"
      },
      expendKey: [0],
      currentKey: 0,
      loading: false,
      authObj: {
        type: "PROJECT_LIST",
        projectName: "",
        clusterName: "",
      },
      permission: ""
    }
  },
  methods: {
    toPage (data) {
      this.setParam(data.type, data.label)
      this.type = data.type
      this.name = data.label
    },
    async getTree () {
      const { roles } = await store.dispatch("user/getCurrentUser")
      this.permission = roles[0]
      this.getResources()
    },
    getResources() {
      this.loading = true
      getResourceTree().then(data => {
        this.loading = false
        if (this.permission === "ADMIN") {
          this.resources[0].children = data
        } else {
          this.resources = data
          this.authObj.type = "PROJECT"
          this.expendType = "PROJECT"
          this.expendName = data[0].label
        }
        if (this.authObj.type !== "PROJECT_LIST" && this.expendName !== undefined && this.expendType !== undefined) {
          this.setParam(this.expendType, this.expendName)
          this.getExpendItem(data)
        }
      })
    },
    getExpendItem (data) {
      for (const d of data) {
        if (d.type === this.expendType && d.label === this.expendName) {
          this.expendKey = [d.id]
          this.currentKey = d.id
          this.$nextTick(function () {
            this.$refs["tree"].setCurrentKey(this.currentKey)
          })
        } else {
          if (d.children !== null) {
            this.getExpendItem(d.children)
          }
        }
      }
    },
    setParam (type, name) {
      if (type !== "CLUSTER") {
        this.authObj = {
          type: type,
          projectName: name
        }
      } else {
        let data = this.resources
        if (this.permission === "ADMIN") {
          data = this.resources[0].children
        }
        for (const resource of data) {
          const projectName = resource.label
          if (resource.children !== null) {
            for (const cluster of resource.children) {
              if (cluster.label === name) {
                this.authObj = {
                  type: type,
                  projectName: projectName,
                  clusterName: name
                }
              }
            }
          }
        }
      }
    }
  },
  watch: {},
  created () {
    this.getTree()
  },
}
</script>

<style lang="scss" scoped>
.auth-layout {
  display: grid;
  grid-template-columns: 240px minmax(0, 1fr);
  gap: 18px;
  align-items: start;

  @media (max-width: 960px) {
    grid-template-columns: 1fr;
  }
}

.auth-tree-panel {
  padding: 12px 10px;
  background-color: var(--ko-surface-subtle);
  border: 1px solid var(--ko-border);
  border-radius: var(--ko-radius-lg);

  ::v-deep .el-tree {
    background-color: transparent;
  }

  ::v-deep .el-tree-node__content {
    height: 34px;
    border-radius: var(--ko-radius-md);
    padding-right: 8px;

    &:hover {
      background-color: #E2E8F0;
    }
  }

  ::v-deep .el-tree--highlight-current .el-tree-node.is-current > .el-tree-node__content {
    background-color: var(--ko-primary-soft);
    color: var(--ko-primary);
    font-weight: 600;
  }
}

.custom-tree-node {
  display: inline-flex;
  align-items: center;
  gap: 8px;
  min-width: 0;
  overflow: hidden;
}

.tree-icon {
  font-size: 14px;
  flex-shrink: 0;
}

.tree-label {
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
}

.auth-content-panel {
  min-width: 0;
}
</style>