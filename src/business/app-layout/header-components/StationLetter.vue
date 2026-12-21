<template>
  <div class="station-letter">
    <button
      type="button"
      class="letter-trigger"
      :aria-label="$t('message.message_in_station')"
      @click="openDrawer"
    >
      <i class="el-icon-bell letter-trigger__icon" aria-hidden="true"></i>
      <span>{{ $t("message.message_in_station") }}</span>
      <span v-if="count > 0" class="letter-badge">{{ count > 99 ? '99+' : count }}</span>
    </button>

    <el-drawer
      :title="$t('message.message_in_station')"
      :visible.sync="drawer"
      direction="rtl"
      size="420px"
      append-to-body
      :modal="true"
    >
      <div slot="title" class="drawer-header">
        <div class="drawer-header__left">
          <span class="drawer-header__title">{{ $t("message.message_in_station") }}</span>
          <el-tag v-if="count > 0" size="mini" type="danger">{{ count }}</el-tag>
        </div>
        <el-button
          v-if="hasUnread"
          type="text"
          size="mini"
          @click.stop="markAsAllRead()"
        >
          {{ $t("message.allRead") }}
        </el-button>
      </div>

      <div class="notice-list" v-infinite-scroll="next" v-loading="letterLoading">
        <div
          class="notice-item"
          :class="{ 'is-unread': item.readStatus === 'UNREAD' }"
          v-for="(item, index) in messages"
          :key="item.id || index"
          tabindex="0"
          role="button"
          @click="open(item)"
          @keydown.enter.prevent="open(item)"
        >
          <div class="notice-meta">
            <div class="notice-operator">
              <span
                class="notice-dot"
                :class="item.readStatus === 'UNREAD' ? 'is-unread' : 'is-read'"
                aria-hidden="true"
              ></span>
              <span class="notice-operator__text">{{ item.content.operator }}</span>
            </div>
            <span class="notice-time ko-mono">{{ item.createdAt | datetimeFormat }}</span>
          </div>
          <div class="notice-content">{{ item.content.title }}</div>
          <div class="notice-footer" v-if="item.readStatus === 'UNREAD'">
            <el-button
              class="read-button"
              type="text"
              size="mini"
              @click.stop="markAsRead(item)"
            >
              {{ $t("message.mark_as_read") }}
            </el-button>
          </div>
        </div>

        <div class="notice-empty" v-if="!letterLoading && messages.length === 0">
          <i class="el-icon-bell notice-empty__icon" aria-hidden="true"></i>
          <div>{{ $t("message.no_letter") }}</div>
        </div>
      </div>
    </el-drawer>

    <el-dialog :visible.sync="openDetail" :title="item.content.title" width="560px" append-to-body>
      <div v-if="item.msg && item.msg.name === 'LICENSE_EXPIRE'">
        <el-descriptions :column="1" border size="small">
          <el-descriptions-item :label="$t('commons.table.status')">{{ item.content.message }}</el-descriptions-item>
          <el-descriptions-item :label="$t('message.detail.time')">
            <span class="ko-mono">{{ item.createdAt | datetimeFormat }}</span>
          </el-descriptions-item>
        </el-descriptions>
      </div>
      <div v-else>
        <el-descriptions :column="1" border size="small">
          <el-descriptions-item :label="$t('cluster.project')">{{ item.content.projectName || '-' }}</el-descriptions-item>
          <el-descriptions-item :label="$t('message.detail.clusterName')">
            <span class="ko-mono">{{ item.content.resourceName || '-' }}</span>
          </el-descriptions-item>
          <el-descriptions-item :label="$t('commons.table.action')">{{ item.content.operator || '-' }}</el-descriptions-item>
          <el-descriptions-item :label="$t('commons.table.name')" v-if="item.content.detailName">{{ item.content.detailName }}</el-descriptions-item>
          <el-descriptions-item :label="$t('message.detail.time')">
            <span class="ko-mono">{{ item.createdAt | datetimeFormat }}</span>
          </el-descriptions-item>
        </el-descriptions>

        <div class="notice-err-block" v-if="item.content.errMsg && item.itemMsg && item.itemMsg.length > 0">
          <div class="notice-err-block__title">{{ $t('message.detail.detail') }}</div>
          <div v-if="item.itemMsg[0].type === 'unFormat'" class="notice-code">
            {{ item.itemMsg[0].info | errorFormat }}
          </div>
          <div v-else>
            <div v-for="(msg, index) in item.itemMsg" :key="index" class="notice-err-card">
              <div class="notice-err-card__head ko-mono">{{ msg.name }}</div>
              <div class="notice-err-card__body">
                <div v-if="msg.info.cmd" class="notice-code-section">
                  <div class="notice-code-label">cmd</div>
                  <pre class="notice-code">{{ msg.info.cmd }}</pre>
                </div>
                <div v-if="msg.info.msg" class="notice-code-section">
                  <div class="notice-code-label">message</div>
                  <pre class="notice-code">{{ msg.info.msg }}</pre>
                </div>
                <div v-if="msg.info.stderr" class="notice-code-section">
                  <div class="notice-code-label">stderr</div>
                  <pre class="notice-code is-error">{{ msg.info.stderr }}</pre>
                </div>
                <div v-if="msg.info.stdout" class="notice-code-section">
                  <div class="notice-code-label">stdout</div>
                  <pre class="notice-code">{{ msg.info.stdout }}</pre>
                </div>
              </div>
            </div>
          </div>
        </div>
      </div>

      <span slot="footer" class="dialog-footer">
        <el-button size="small" @click="openDetail = false">{{ $t("commons.button.cancel") }}</el-button>
        <el-button v-if="item.readStatus === 'UNREAD'" size="small" type="primary" @click="markAsRead(item)">
          {{ $t("message.mark_as_read") }}
        </el-button>
      </span>
    </el-dialog>
  </div>
</template>

<script>
import {listUserMessages, markAllRead, readUserMessage} from "@/api/user-message"
import {ansibleErrFormat} from "@/utils/format_ansible_err"

export default {
  name: "StationLetter",
  data () {
    return {
      count: 0,
      drawer: false,
      paginationConfig: {
        currentPage: 1,
        pageSize: 8,
        total: 0,
      },
      messages: [],
      letterLoading: false,
      openDetail: false,
      item: {
        content: {},
        msg: {},
        itemMsg: [],
      },
      timer: null,
    }
  },
  computed: {
    hasUnread() {
      return this.messages.some((m) => m.readStatus === "UNREAD") || this.count > 0
    },
  },
  methods: {
    openDrawer () {
      this.drawer = true
      this.load()
    },
    load () {
      this.letterLoading = true
      listUserMessages(this.paginationConfig.currentPage, this.paginationConfig.pageSize)
        .then((res) => {
          this.messages = res.items || []
          this.count = res.total || 0
          this.paginationConfig.total = res.total || 0
        })
        .finally(() => {
          this.letterLoading = false
        })
    },
    loadWithOutLoading () {
      listUserMessages(this.paginationConfig.currentPage, this.paginationConfig.pageSize).then((res) => {
        this.messages = res.items || []
        this.count = res.total || 0
        this.paginationConfig.total = res.total || 0
      })
    },
    markAsRead (item) {
      readUserMessage(item.id).finally(() => {
        this.load()
        this.openDetail = false
      })
    },
    markAsAllRead () {
      this.$confirm(this.$t("commons.confirm_message.markAsRead"), this.$t("commons.message_box.prompt"), {
        confirmButtonText: this.$t("commons.button.confirm"),
        cancelButtonText: this.$t("commons.button.cancel"),
        type: "warning"
      }).then(() => {
        markAllRead().finally(() => {
          this.load()
        })
      })
    },
    open (item) {
      this.openDetail = true
      this.item = Object.assign({}, item, {
        itemMsg: item.content && item.content.errMsg ? ansibleErrFormat(item.content.errMsg) : [],
      })
    },
    next () {
      if (this.paginationConfig.pageSize >= this.paginationConfig.total) {
        return
      }
      this.paginationConfig.pageSize = this.paginationConfig.pageSize + 8
      this.load()
    },
  },
  created () {
    this.load()
    this.timer = setInterval(this.loadWithOutLoading, 60000)
  },
  beforeDestroy () {
    clearInterval(this.timer)
  },
}
</script>

<style scoped lang="scss">
.letter-trigger {
  display: inline-flex;
  align-items: center;
  gap: 6px;
  height: 34px;
  padding: 0 10px;
  border-radius: var(--ko-radius-md);
  border: 1px solid transparent;
  background: transparent;
  color: var(--ko-ink-2);
  font-size: 13px;
  font-weight: 500;
  font-family: inherit;
  cursor: pointer;
  transition: background-color 0.15s ease, color 0.15s ease;

  &:hover {
    background-color: var(--ko-surface-subtle);
    color: var(--ko-ink-1);
  }

  &__icon {
    color: var(--ko-ink-3);
    font-size: 15px;
  }
}

.letter-badge {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  min-width: 18px;
  height: 18px;
  padding: 0 5px;
  border-radius: 999px;
  background-color: var(--ko-danger);
  color: #FFFFFF;
  font-size: 11px;
  font-weight: 600;
  line-height: 1;
}

.drawer-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  width: 100%;
  padding-right: 12px;

  &__left {
    display: flex;
    align-items: center;
    gap: 8px;
  }

  &__title {
    font-size: 16px;
    font-weight: 600;
    color: var(--ko-ink-1);
  }
}

.notice-list {
  overflow-y: auto;
  height: calc(100vh - 64px);
  padding: 8px 14px 20px;

  .notice-item {
    padding: 12px 14px;
    border: 1px solid var(--ko-border);
    border-radius: var(--ko-radius-lg);
    margin-bottom: 10px;
    background-color: var(--ko-surface);
    cursor: pointer;
    transition: border-color 0.15s ease, background-color 0.15s ease;

    &.is-unread {
      background-color: #F8FAFF;
      border-color: var(--ko-primary-border);
    }

    &:hover {
      border-color: var(--ko-primary);
    }
  }

  .notice-meta {
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 8px;
    margin-bottom: 6px;
  }

  .notice-operator {
    display: inline-flex;
    align-items: center;
    gap: 6px;
    min-width: 0;

    &__text {
      font-size: 12px;
      font-weight: 600;
      color: var(--ko-ink-2);
      overflow: hidden;
      text-overflow: ellipsis;
      white-space: nowrap;
    }
  }

  .notice-dot {
    width: 7px;
    height: 7px;
    border-radius: 50%;
    flex-shrink: 0;

    &.is-unread {
      background-color: var(--ko-primary);
    }

    &.is-read {
      background-color: #CBD5E1;
    }
  }

  .notice-time {
    font-size: 11px;
    color: var(--ko-ink-3);
    flex-shrink: 0;
  }

  .notice-content {
    font-size: 13px;
    line-height: 1.5;
    color: var(--ko-ink-1);
    font-weight: 500;
  }

  .notice-footer {
    display: flex;
    justify-content: flex-end;
    margin-top: 6px;
  }

  .read-button {
    padding: 2px 0;
  }
}

.notice-empty {
  text-align: center;
  padding: 48px 16px;
  color: var(--ko-ink-3);
  font-size: 13px;

  &__icon {
    font-size: 28px;
    margin-bottom: 8px;
    color: #CBD5E1;
  }
}

.notice-err-block {
  margin-top: 16px;

  &__title {
    font-size: 13px;
    font-weight: 600;
    color: var(--ko-ink-1);
    margin-bottom: 8px;
  }
}

.notice-err-card {
  border: 1px solid var(--ko-border);
  border-radius: var(--ko-radius-lg);
  overflow: hidden;
  margin-bottom: 10px;

  &__head {
    padding: 8px 12px;
    background-color: var(--ko-surface-subtle);
    border-bottom: 1px solid var(--ko-border);
    font-size: 12px;
    font-weight: 600;
    color: var(--ko-ink-1);
  }

  &__body {
    padding: 10px 12px;
  }
}

.notice-code-section + .notice-code-section {
  margin-top: 8px;
}

.notice-code-label {
  font-size: 11px;
  font-weight: 600;
  text-transform: uppercase;
  letter-spacing: 0.04em;
  color: var(--ko-ink-3);
  margin-bottom: 4px;
}

.notice-code {
  margin: 0;
  padding: 10px 12px;
  border-radius: var(--ko-radius-md);
  background-color: #0F172A;
  color: #E2E8F0;
  font-family: var(--ko-font-mono);
  font-size: 12px;
  line-height: 1.5;
  white-space: pre-wrap;
  word-break: break-word;

  &.is-error {
    color: #FCA5A5;
  }
}
</style>
