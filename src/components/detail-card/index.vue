<template>
  <div class="ko-detail-card">
    <div v-for="item in items" :key="'card-' + item.key" class="ko-detail-card__row">
      <div class="ko-detail-card__label" :style="{ textAlign: align }">
        {{ item.key }}
      </div>
      <div class="ko-detail-card__value">
        <span v-if="item.value === 'valid'" class="ko-status-pill is-success">
          <span class="ko-status-dot" aria-hidden="true"></span>
          <span>{{ $t('setting.table.license.valid') }}</span>
        </span>
        <span v-else-if="item.value === 'invalid'" class="ko-status-pill is-danger">
          <span class="ko-status-dot" aria-hidden="true"></span>
          <span>{{ $t('setting.table.license.invalid') }}</span>
        </span>
        <span v-else-if="item.value === 'expired'" class="ko-status-pill is-danger">
          <span class="ko-status-dot" aria-hidden="true"></span>
          <span>{{ $t('setting.table.license.expired') }}</span>
        </span>
        <span v-else class="ko-detail-card__text">
          {{ item.value }}
        </span>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  name: 'DetailCard',
  props: {
    title: {
      type: String,
      default() {
        return this.$t('common.BasicInfo')
      }
    },
    items: {
      type: Array,
      default: () => []
    },
    align: {
      type: String,
      default: 'left'
    }
  }
}
</script>

<style lang="scss" scoped>
.ko-detail-card {
  border: 1px solid var(--ko-border);
  border-radius: var(--ko-radius-lg);
  overflow: hidden;

  &__row {
    display: flex;
    align-items: center;
    border-bottom: 1px solid var(--ko-border);
    font-size: 13px;

    &:last-child {
      border-bottom: none;
    }
  }

  &__label {
    width: 180px;
    flex-shrink: 0;
    padding: 10px 14px;
    background-color: var(--ko-surface-subtle);
    color: var(--ko-ink-3);
    font-weight: 500;
    border-right: 1px solid var(--ko-border);
  }

  &__value {
    flex: 1;
    padding: 10px 14px;
    color: var(--ko-ink-1);
    font-weight: 500;
    word-break: break-word;
  }
}
</style>
