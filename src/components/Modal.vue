<template>
  <!-- 遮罩层，点击遮罩关闭弹窗 -->
  <div class="modal-mask" v-if="visible" @click.self="closeModal">
    <!-- 弹窗主体容器 -->
    <div class="modal-box">
      <!-- 弹窗头部：具名插槽header -->
      <div class="modal-header">
        <slot name="header">
          <span>提示</span>
        </slot>
      </div>
      <!-- 弹窗内容区：默认插槽 -->
      <div class="modal-body">
        <slot></slot>
      </div>
      <!-- 弹窗底部：具名插槽footer -->
      <div class="modal-footer">
        <slot name="footer">
          <button class="btn-primary" @click="closeModal">确定</button>
        </slot>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  name: "Modal",
  // 接收父组件传的显示状态
  props: {
    visible: {
      type: Boolean,
      default: false
    }
  },
  methods: {
    // 关闭弹窗：通过 .sync 修饰符同步给父组件
    closeModal() {
      this.$emit('update:visible', false)
    }
  }
}
</script>

<style scoped>
/* 全屏遮罩层，半透明黑色背景 */
.modal-mask {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background: rgba(0, 0, 0, 0.5);
  display: flex;
  justify-content: center;
  align-items: center;
  z-index: 9999;
}
/* 弹窗主体白色卡片 */
.modal-box {
  background: var(--modal-bg, #fff);
  border-radius: 12px;
  min-width: 360px;
  max-width: 500px;
  box-shadow: 0 8px 32px rgba(0, 0, 0, 0.2);
  overflow: hidden;
  animation: modalFadeIn 0.25s ease;
}
/* 弹窗弹出动画 */
@keyframes modalFadeIn {
  from {
    opacity: 0;
    transform: translateY(-20px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}
/* 头部样式 */
.modal-header {
  padding: 16px 20px;
  border-bottom: 1px solid var(--border-color, #eee);
  font-weight: 600;
  font-size: 16px;
  color: var(--text-color, #333);
}
/* 内容区样式 */
.modal-body {
  padding: 24px 20px;
  color: var(--text-color, #333);
  line-height: 1.6;
}
/* 底部操作区 */
.modal-footer {
  padding: 12px 20px;
  border-top: 1px solid var(--border-color, #eee);
  text-align: right;
}
/* 弹窗内按钮样式 */
.btn-primary {
  padding: 6px 20px;
  background: #409eff;
  color: #fff;
  border: none;
  border-radius: 6px;
  cursor: pointer;
}
</style>