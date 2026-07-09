<template>
  <!-- 根容器body，动态绑定主题类名：isDark为true则暗黑主题，否则亮色主题 -->
  <body :class="[isDark ? 'theme-dark' : 'theme-light']">
    <!-- 页面顶部头部区域 -->
    <header class="app-header">
      <!-- 页面大标题 -->
      <h1>📘我的博客管理</h1>
      <!-- 头部右侧操作区：搜索框+主题切换开关 -->
      <div class="header-actions">
        <!-- 全局搜索输入框
            v-model：双向绑定全局搜索关键词globalSearch
            @keyup.enter：按下回车键触发全局搜索方法
        -->
        <input 
          type="text" 
          placeholder="全局搜索"
          v-model="globalSearch"
          @keyup.enter="handleGlobalSearch"
        />
        <!-- 暗黑/亮色主题切换开关容器 -->
        <label class="theme-switch">
          <span>🌙</span>
          <!-- 复选框控制isDark布尔值，切换时触发changeTheme弹窗 -->
          <input type="checkbox" v-model="isDark" @change="changeTheme">
          <span>☀</span>
        </label>
      </div>
    </header>

    <!-- 主体弹性布局容器：侧边栏 + 右侧内容区域 -->
    <div class="main-layout">
      <!-- 左侧侧边栏功能菜单 -->
      <aside class="sidebar">
        <h3>功能菜单</h3>
        <!-- 切换到文章列表标签
            :class对象语法：当前选中tab添加active高亮样式
            @click直接赋值currentTab，控制右侧页面切换
        -->
        <button 
          class="tab-btn" 
          :class="{ active: currentTab === 'postList' }"
          @click="currentTab = 'postList'"
        >📄文章列表</button>
        <!-- 切换到写文章标签页 -->
        <button 
          class="tab-btn" 
          :class="{ active: currentTab === 'postWrite' }"
          @click="currentTab = 'postWrite'"
        >✍写文章</button>
        <!-- 切换到用户管理标签页 -->
        <button 
          class="tab-btn" 
          :class="{ active: currentTab === 'userManage' }"
          @click="currentTab = 'userManage'"
        >👥用户管理</button>
        <!-- keep-alive缓存提示文字，说明组件缓存淘汰规则 -->
        <p class="sidebar-tip">缓存池大小限制: 2 (超出自动淘汰)</p>
      </aside>

      <!-- 右侧主内容展示区域，根据currentTab渲染不同页面 -->
      <section class="content">
        <!-- 页面1：文章列表页面，v-if匹配才渲染 -->
        <div v-if="currentTab === 'postList'">
          <h2>文章列表</h2>
          <!-- 本地文章搜索框，绑定searchKey用于过滤文章数组 -->
          <input 
            class="search-input" 
            placeholder="按标题搜索..."
            v-model="searchKey"
          >
          <!-- 表格容器 -->
          <div class="data-table">
            <table>
              <!-- 表头 -->
              <thead>
                <tr>
                  <th>ID</th>
                  <th>标题</th>
                  <th>状态</th>
                  <th>操作</th>
                </tr>
              </thead>
              <tbody>
                <!-- v-for循环遍历过滤后的文章filterPosts，index作为key
                     item：单篇文章对象，index：数组下标
                -->
                <tr v-for="(item, index) in filterPosts" :key="index">
                  <td>{{ item.id }}</td>
                  <td><strong>{{ item.title }}</strong></td>
                  <td>
                    <!-- 三元表达式动态绑定状态样式类：已发布绿色、草稿黄色 -->
                    <span :class="item.status === '已发布' ? 'status-published' : 'status-draft'">
                      {{ item.status }}
                    </span>
                  </td>
                  <td>
                    <!-- 编辑按钮：传入当前文章对象，回填表单用于编辑 -->
                    <button class="btn-edit" @click="editPost(item)">✏编辑</button>
                    <!-- 删除按钮 .stop事件修饰符，阻止事件冒泡，删除对应下标文章 -->
                    <button class="btn-delete" @click.stop="delPost(index)">🗑删除</button>
                  </td>
                </tr>
                <!-- 无数据时展示空状态提示，跨4列居中 -->
                <tr v-if="filterPosts.length === 0">
                  <td colspan="4" style="text-align:center;padding:30px;color:#999;">暂无数据</td>
                </tr>
              </tbody>
            </table>
          </div>
          <!-- 展示过滤后文章总条数 -->
          <p>总文章数: {{ filterPosts.length }}</p>
          <p><small>提示: 点击操作按钮会触发事件修饰符.stop</small></p>

          <!-- Card封装组件，插槽实训演示 -->
          <Card>
            <!-- #header具名插槽：卡片头部内容 -->
            <template #header>卡片组件演示(插槽练习)</template>
            <!-- 默认插槽：卡片主体中间内容 -->
            这是卡片主体内容(默认插槽)
            <!-- #footer具名插槽：卡片底部区域 -->
            <template #footer>自定义底部按钮</template>
          </Card>
        </div>

        <!-- 页面2：写文章页面（新增文章/编辑文章共用表单） -->
        <div v-if="currentTab === 'postWrite'">
          <h2>✍写文章 <span style="font-size:14px;font-weight:normal">(草稿自动保存)</span></h2>
          <!-- 表单 @submit.prevent 阻止表单默认页面刷新，执行自定义提交方法 -->
          <form @submit.prevent="submitPost">
            <div class="form-group">
              <label>标题:</label>
              <!-- 双向绑定表单标题 -->
              <input type="text" v-model="form.title" placeholder="输入标题">
            </div>
            <div class="form-group">
              <label>分类:</label>
              <!-- 下拉选择框双向绑定分类字段 -->
              <select v-model="form.category">
                <option value="前端">前端</option>
                <option value="后端">后端</option>
                <option value="AI">AI</option>
              </select>
            </div>
            <div class="form-group">
              <label>内容:</label>
              <!-- 文本域绑定文章内容 -->
              <textarea rows="6" v-model="form.content" placeholder="请输入内容..."></textarea>
              <!-- 调用计算属性wordCount实时统计文字长度 -->
              <p>字数统计(计算属性):<strong>{{ wordCount }}</strong> 字</p>
            </div>
            <!-- 按钮弹性行容器 -->
            <div class="flex-row mt-10">
              <!-- submit类型按钮，触发表单提交事件 -->
              <button type="submit" class="btn-primary">提交发布</button>
              <!-- 普通按钮，点击重置表单数据 -->
              <button type="button" class="btn-secondary" @click="resetForm">取消</button>
            </div>
          </form>
          <!-- v-if条件渲染草稿保存提示，watch监听表单自动弹出提示 -->
          <p class="save-msg" v-if="saveTip">✅草稿已自动保存...</p>
        </div>

        <!-- 页面3：用户管理页面，keep-alive exclude排除，不缓存 -->
        <div v-if="currentTab === 'userManage'">
          <h2>用户管理</h2>
          <p style="color:#ff6b6b;font-size:13px;">⚠该组件被keep-alive的exclude排除，切换后不缓存</p>
          <!-- v-for遍历用户数组渲染用户项 -->
          <ul>
            <li class="user-item" v-for="(u, idx) in userList" :key="idx">
              {{ u.name }}-{{ u.role }}
              <button class="btn-delete" @click="delUser(idx)">删除</button>
            </li>
          </ul>
          <!-- 用户列表为空时展示空状态 -->
          <div class="empty-state" v-if="userList.length === 0">当前没有用户(v-if演示)</div>

          <h4>配置信息(v-for遍历对象)</h4>
          <!-- v-for遍历对象：val值、key键、idx索引 -->
          <ul>
            <li v-for="(val, key, idx) in configObj" :key="key">
              {{ idx+1 }}. {{ key }}: {{ val }}
            </li>
          </ul>
        </div>

        <!-- 底部实训任务说明文字 -->
        <div class="task-hint">
          ⚡<strong>实训任务清单:</strong><br>
          1. 主题切换 2. 菜单切换 3. v-for渲染文章 4. computed搜索过滤<br>
          5. 新增文章 6. 编辑回填 7. 删除数据 8. computed字数统计<br>
          9. watch草稿本地存储 10. Card/Modal插槽封装
        </div>
      </section>
    </div>

    <!-- 弹窗Modal子组件，.sync修饰符双向同步弹窗显示状态 -->
    <Modal :visible.sync="modalShow">
      <!-- 弹窗头部具名插槽 -->
      <template #header>系统提示</template>
      <p>这是具名插槽 + .sync 双向控制弹窗</p>
      <!-- 弹窗底部具名插槽 -->
      <template #footer>
        <button class="btn-secondary" @click="modalShow = false">关闭</button>
      </template>
    </Modal>
  </body>
</template>

<script>
// 导入自定义卡片插槽组件
import Card from './components/Card.vue'
// 导入自定义弹窗插槽组件
import Modal from './components/Modal.vue'

export default {
  // 组件名称
  name: "App",
  // 注册局部子组件
  components: { Card, Modal },
  // 组件响应式原始数据
  data() {
    return {
      // 主题开关标记：false=亮色，true=暗黑
      isDark: false,
      // 顶部全局搜索输入内容
      globalSearch: "",
      // 当前激活菜单标识，控制页面切换
      currentTab: "postList",
      // 文章列表本地搜索关键词
      searchKey: "",
      // 原始文章数组数据源
      posts: [
        { id: 1, title: "Vue2 入门指南", category: "前端", content: "Vue基础教程", status: "已发布" },
        { id: 2, title: "KeepAlive 深度解析", category: "前端", content: "缓存组件原理", status: "草稿" },
        { id: 3, title: "作用域插槽实战", category: "前端", content: "插槽使用技巧", status: "已发布" }
      ],
      // 新增/编辑共用表单对象，editIndex标记编辑下标，-1代表新增
      form: {
        title: "",
        category: "前端",
        content: "",
        editIndex: -1
      },
      // 草稿保存提示开关
      saveTip: false,
      // 用户管理页面数据源
      userList: [
        { name: "张三", role: "管理员" },
        { name: "李四", role: "编辑" }
      ],
      // 演示v-for遍历对象的配置对象
      configObj: {
        appName: "博客系统",
        version: "2.1.0",
        author: "Vue Team"
      },
      // 弹窗显示控制变量
      modalShow: false
    }
  },
  // 计算属性：依赖数据变化自动重新计算，缓存结果
  computed: {
    // 任务4：根据searchKey过滤文章列表，用于表格渲染
    filterPosts() {
      // 无搜索关键词直接返回全部文章
      if (!this.searchKey) return this.posts
      // 过滤标题包含关键词的文章
      return this.posts.filter(item => item.title.includes(this.searchKey))
    },
    // 任务8：实时统计文本域内容字符长度
    wordCount() {
      return this.form.content.length
    }
  },
  // 侦听器：监听数据变化执行异步/复杂逻辑，开启deep深度监听对象内部属性
  watch: {
    // 监听整个form表单对象
    form: {
      // 数据变化触发回调
      handler(val) {
        // 开启保存提示
        this.saveTip = true
        // 将表单草稿序列化存入本地存储localStorage
        localStorage.setItem("blogDraft", JSON.stringify(val))
        // 1.5秒后自动隐藏保存提示
        setTimeout(() => this.saveTip = false, 1500)
      },
      deep: true // 深度监听对象内部字段修改
    }
  },
  // 组件挂载完成生命周期钩子，页面初次渲染执行一次
  mounted() {
    // 读取本地存储中缓存的草稿
    const draft = localStorage.getItem("blogDraft")
    // 存在草稿则解析并赋值给表单，自动回填上次未写完内容
    if (draft) this.form = JSON.parse(draft)
  },
  // 组件自定义方法集合
  methods: {
    // 切换明暗主题时触发弹窗提示
    changeTheme() {
      this.modalShow = true
    },
    // 全局搜索回车触发方法，弹出搜索内容
    handleGlobalSearch() {
      alert("全局搜索：" + this.globalSearch)
    },
    // 表单提交：新增文章 / 编辑文章共用逻辑
    submitPost() {
      // 标题非空校验，去除首尾空格判断
      if (!this.form.title.trim()) return alert("标题不能为空")
      // 组装提交后的文章对象，状态固定为已发布
      const newPost = {
        id: Date.now(), // 使用时间戳作为唯一ID
        title: this.form.title,
        category: this.form.category,
        content: this.form.content,
        status: "已发布"
      }
      // editIndex大于-1：代表编辑已有文章，覆盖原数组对应下标数据
      if (this.form.editIndex > -1) {
        this.posts[this.form.editIndex] = newPost
      } else {
        // 新增文章，push进数组末尾
        this.posts.push(newPost)
      }
      // 提交完成重置表单
      this.resetForm()
      // 自动切回文章列表页面
      this.currentTab = "postList"
    },
    // 编辑按钮回调：回填文章数据到表单，切换到写文章页面
    editPost(item) {
      this.currentTab = "postWrite"
      // 根据文章id查找在数组中的下标
      const idx = this.posts.findIndex(p => p.id === item.id)
      // 展开原文章对象，附加编辑下标存入表单
      this.form = { ...item, editIndex: idx }
    },
    // 删除文章：根据下标删除数组一条数据
    delPost(index) {
      this.posts.splice(index, 1)
    },
    // 重置表单为初始空状态，重置编辑标记
    resetForm() {
      this.form = { title: "", category: "前端", content: "", editIndex: -1 }
    },
    // 删除用户：根据下标删除用户数组数据
    delUser(idx) {
      this.userList.splice(idx, 1)
    }
  }
}
</script>

<style>
/* 根作用域CSS变量，亮色主题全局配色变量 */
:root {
  --bg-color: #f5f7fa;
  --text-color: #2c3e50;
  --header-bg: #fff;
  --sidebar-bg: rgba(255,255,255,0.6);
  --content-bg: rgba(255,255,255,0.5);
  --border-color: #e8e8e8;
  --modal-bg: #fff;
}
/* body添加theme-dark类时，覆盖CSS变量，实现暗黑主题换肤 */
body.theme-dark {
  --bg-color: #1a1a2e;
  --text-color: #e0e0e0;
  --header-bg: #16213e;
  --sidebar-bg: rgba(255,255,255,0.06);
  --content-bg: rgba(255,255,255,0.05);
  --border-color: #4a4a6a;
  --modal-bg: #2a2a4a;
}
/* 全局通用重置样式，清除内外边距、统一盒模型 */
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
  font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
}
/* 页面body基础样式，过渡动画让主题切换平滑 */
body {
  min-height: 100vh;
  transition: background 0.3s, color 0.3s;
  background: var(--bg-color);
  color: var(--text-color);
}
/* 顶部头部布局：弹性盒左右分开，垂直居中 */
.app-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 16px 40px;
  background: var(--header-bg);
  box-shadow: 0 2px 8px rgba(0,0,0,0.06);
  transition: background 0.3s;
}
.app-header h1 {
  font-size: 24px;
  font-weight: 700;
}
/* 头部右侧操作栏弹性布局，元素间距20px */
.header-actions {
  display: flex;
  align-items: center;
  gap: 20px;
}
/* 头部输入框统一样式，使用主题变量配色 */
.header-actions input[type="text"] {
  padding: 8px 14px;
  border-radius: 6px;
  width: 220px;
  border: 1px solid var(--border-color);
  background: var(--modal-bg);
  color: var(--text-color);
}
/* 主题开关外层容器，禁止文字选中 */
.theme-switch {
  display: flex;
  align-items: center;
  gap: 6px;
  cursor: pointer;
  user-select: none;
}
/* 隐藏原生复选框，自定义开关样式 */
.theme-switch input[type="checkbox"] {
  width: 40px;
  height: 20px;
  appearance: none;
  background: #ccc;
  border-radius: 10px;
  position: relative;
  transition: 0.3s;
}
/* 勾选状态开关背景蓝色 */
.theme-switch input[type="checkbox"]:checked {
  background: #409eff;
}
/* 开关小圆滑块基础样式 */
.theme-switch input[type="checkbox"]::before {
  content: '';
  position: absolute;
  width: 16px;
  height: 16px;
  background: #fff;
  border-radius: 50%;
  top: 2px;
  left: 2px;
  transition: 0.3s;
}
/* 勾选时滑块右移 */
.theme-switch input[type="checkbox"]:checked::before {
  left: 22px;
}
/* 页面主体弹性布局，侧边栏+内容区横向排列 */
.main-layout {
  display: flex;
  padding: 20px;
  gap: 20px;
  max-width: 1200px;
  margin: 0 auto;
}
/* 左侧侧边栏固定宽度，弹性不压缩 */
.sidebar {
  width: 180px;
  padding: 20px;
  border-radius: 12px;
  height: fit-content;
  flex-shrink: 0;
  background: var(--sidebar-bg);
  box-shadow: 0 2px 8px rgba(0,0,0,0.08);
}
.sidebar h3 {
  font-size: 16px;
  margin-bottom: 12px;
  opacity: 0.8;
}
/* 侧边栏菜单按钮通用样式 */
.tab-btn {
  display: block;
  width: 100%;
  padding: 10px 12px;
  margin: 8px 0;
  border: none;
  border-radius: 8px;
  background: transparent;
  cursor: pointer;
  font-size: 14px;
  text-align: left;
  color: var(--text-color);
}
/* 激活菜单按钮高亮蓝色背景白色文字 */
.tab-btn.active {
  background: #409eff;
  color: #fff;
  font-weight: 600;
}
.sidebar-tip {
  font-size: 12px;
  color: #999;
  margin-top: 20px;
}
/* 右侧内容区域占满剩余宽度 */
.content {
  flex: 1;
  border-radius: 12px;
  padding: 24px;
  min-height: 400px;
  background: var(--content-bg);
  box-shadow: 0 2px 8px rgba(0,0,0,0.06);
}
.content h2 {
  margin-bottom: 16px;
}
/* 表格整体样式，合并边框 */
.data-table table {
  width: 100%;
  border-collapse: collapse;
}
.data-table th {
  padding: 10px;
  text-align: left;
  font-weight: 600;
  background: rgba(0,0,0,0.04);
}
.data-table td {
  padding: 10px;
  border-bottom: 1px solid var(--border-color);
}
/* 已发布状态文字绿色 */
.status-published {
  color: #67c23a;
}
/* 草稿状态文字黄色 */
.status-draft {
  color: #e6a23c;
}
/* 编辑文字按钮无背景无边框 */
.btn-edit {
  color: #409eff;
  background: none;
  border: none;
  cursor: pointer;
  margin-right: 6px;
}
/* 删除文字按钮红色 */
.btn-delete {
  color: #ff6b6b;
  background: none;
  border: none;
  cursor: pointer;
}
/* 表单分组上下间距 */
.form-group {
  margin-bottom: 12px;
}
.form-group label {
  display: block;
  margin-bottom: 4px;
  font-weight: 500;
}
/* 表单输入框、下拉、文本域统一样式 */
.form-group input,
.form-group select,
.form-group textarea {
  width: 100%;
  padding: 8px;
  border-radius: 6px;
  border: 1px solid var(--border-color);
  background: var(--modal-bg);
  color: var(--text-color);
}
/* 文章列表顶部搜索框 */
.search-input {
  margin-bottom: 16px;
  padding: 8px;
  width: 100%;
  border-radius: 6px;
  border: 1px solid var(--border-color);
  background: var(--modal-bg);
  color: var(--text-color);
}
/* 主蓝色按钮样式 */
.btn-primary {
  padding: 8px 24px;
  background: #409eff;
  color: #fff;
  border: none;
  border-radius: 6px;
  cursor: pointer;
}
/* 次要灰色按钮 */
.btn-secondary {
  padding: 8px 20px;
  background: #ccc;
  border: none;
  border-radius: 6px;
  cursor: pointer;
  color: #222;
}
/* 暗黑模式下次要按钮变色 */
.theme-dark .btn-secondary {
  background: #4a4a6a;
  color: #e0e0e0;
}
/* 弹性行辅助类 */
.flex-row {
  display: flex;
  gap: 10px;
}
/* 上外边距10px辅助类 */
.mt-10 {
  margin-top: 10px;
}
/* 草稿保存提示文字绿色 */
.save-msg {
  color: #67c23a;
  margin-top: 10px;
}
.theme-dark .save-msg {
  color: #7bed9f;
}
/* 用户列表单项底部分隔线 */
.user-item {
  padding: 8px 0;
  border-bottom: 1px solid var(--border-color);
}
/* 空状态浅底色 */
.empty-state {
  padding: 20px;
  border-radius: 8px;
  background: rgba(0,0,0,0.03);
}
/* 实训任务提示黄色底色 */
.task-hint {
  background: #fff3cd;
  padding: 12px 16px;
  border-radius: 8px;
  margin-top: 20px;
  font-size: 14px;
  color: #856404;
}
/* 暗黑模式任务提示适配深色 */
.theme-dark .task-hint {
  background: #3a3a2a;
  color: #f0e68c;
}
</style>