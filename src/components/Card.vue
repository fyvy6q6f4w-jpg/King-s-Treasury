<template>
  <div class="card">
    <!-- 具名插槽：头部 -->
    <div class="card-header" v-if="$slots.header">
      <slot name="header"></slot>
    </div>
    <!-- 默认插槽：主体 -->
    <div class="card-body">
      <slot></slot>
    </div>
    <!-- 具名插槽：底部 -->
    <div class="card-footer" v-if="$slots.footer">
      <slot name="footer"></slot>
    </div>
  </div>
</template>

<script>
/* eslint-disable vue/multi-word-component-names */
export default {
  name: "Card"
}
</script>

<style scoped>
.card {
  border: 1px solid var(--border-color);
  border-radius: 8px;
  overflow: hidden;
  margin-bottom: 16px;
  transition: border-color 0.3s;
}
.card-header {
  padding: 12px 16px;
  font-weight: bold;
  border-bottom: 1px solid var(--border-color);
  background: var(--header-bg);
}
.card-body {
  padding: 16px;
}
.card-footer {
  padding: 12px 16px;
  border-top: 1px solid var(--border-color);
  background: var(--header-bg);
}
</style>