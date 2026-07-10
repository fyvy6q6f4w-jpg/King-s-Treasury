<template>
  <div class="card-box">
    <!-- 头部具名插槽 -->
    <div class="card-header" v-if="$slots.header">
      <slot name="header"></slot>
    </div>
    <!-- 主体默认插槽 -->
    <div class="card-body">
      <slot></slot>
    </div>
    <!-- 底部具名插槽 -->
    <div class="card-footer" v-if="$slots.footer">
      <slot name="footer"></slot>
    </div>
  </div>
</template>

<script>
export default {
  name: "Card"
}
</script>

<style scoped>
.card-box {
  margin-top: 20px;
  border: 1px solid var(--border-color, #e8e8e8);
  border-radius: 10px;
  background: var(--modal-bg, #fff);
  overflow: hidden;
}
.card-header {
  padding: 12px 16px;
  background: rgba(64, 158, 255, 0.1);
  font-weight: 600;
  color: var(--text-color, #333);
  border-bottom: 1px solid var(--border-color, #e8e8e8);
}
.card-body {
  padding: 16px;
  color: var(--text-color, #333);
}
.card-footer {
  padding: 10px 16px;
  border-top: 1px solid var(--border-color, #e8e8e8);
  text-align: right;
  font-size: 14px;
  color: #999;
}
</style>