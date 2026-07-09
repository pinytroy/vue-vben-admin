# Vben5 紧凑ERP风格改造方案

## 一、项目研究结论

### 1.1 主题系统架构

Vben5 的主题系统基于 **CSS变量 + Tailwind CSS v4** 构建，核心机制如下：

- **设计Token层**：`packages/@core/base/design/src/design-tokens/`
  - `default.css` - 默认亮色主题CSS变量
  - `dark.css` - 暗色主题CSS变量
- **Tailwind配置层**：`internal/tailwind-config/src/theme.css`
  - Tailwind v4 配置入口，使用 `@theme inline` 映射CSS变量
  - 定义了颜色、圆角、阴影、动画等语义化变量
- **偏好设置层**：`packages/@core/preferences/`
  - `config.ts` - 默认偏好配置（fontSize: 16, radius: '0.5'）
  - `update-css-variables.ts` - 动态更新CSS变量的逻辑
  - `types.ts` - 类型定义（ThemePreferences包含fontSize、radius等）

### 1.2 样式覆盖机制

应用启动时样式加载顺序（playground为例）：

1. `@vben/styles` → 引入 `@vben/tailwind-config/theme`
2. `@vben/styles/antdv-next` → Ant Design Vue 组件样式覆盖
3. 组件内 `<style>` → 组件级样式

### 1.3 关键组件分析

| 组件 | 位置 | 紧凑化切入点 |
|------|------|-------------|
| VbenForm | `packages/@core/ui-kit/form-ui/` | 表单项间距、标签宽度、输入框高度 |
| vxe-table | `playground/src/adapter/vxe-table.ts` | 已配置 `size: 'small'`，可进一步优化行高、padding |
| Ant Design Vue | `packages/styles/src/antdv-next/index.css` | 按钮、输入框、表格、弹窗等组件尺寸 |

### 1.4 当前默认配置

```typescript
// packages/@core/preferences/src/config.ts
theme: {
  fontSize: 16,      // 默认字体大小 16px
  radius: '0.5',     // 默认圆角 0.5rem (8px)
  // ...
}
```

---

## 二、改造目标

### 2.1 核心指标

| 项目 | 当前值 | 目标值 | 说明 |
|------|--------|--------|------|
| 基础字体大小 | 16px | **13px** | ERP系统标准字号 |
| 基础圆角 | 0.5rem (8px) | **0.25rem (4px)** | 更小的圆角，更专业的商务感 |
| 表格行高 | default | **small** | vxe-table 已配置small，需统一其他表格 |
| 表单项间距 | default | **紧凑** | 减少表单上下间距 |
| 按钮尺寸 | default | **small** | 全局按钮默认使用 small 尺寸 |
| 输入框高度 | default | **small** | 全局输入框默认使用 small 尺寸 |

### 2.2 改造范围

1. **全局基础样式**：字体、圆角、间距
2. **VbenForm组件**：紧凑模式表单布局
3. **vxe-table表格**：行高、padding、字体
4. **Ant Design Vue组件**：按钮、输入框、选择器、弹窗、抽屉等
5. **布局系统**：侧边栏、顶栏、标签页高度优化

---

## 三、具体改造方案

### 3.1 偏好设置默认值调整

**文件**：`playground/src/preferences.ts`

在 `overridesPreferences` 中覆盖主题相关默认配置：

```typescript
export const overridesPreferences = defineOverridesPreferences({
  app: {
    name: import.meta.env.VITE_APP_TITLE,
    compact: true,  // 开启紧凑模式
  },
  theme: {
    fontSize: 13,       // 字体 13px
    radius: '0.25',     // 圆角 4px (0.25rem)
    mode: 'light',      // ERP系统通常亮色主题
  },
  // 布局紧凑化
  header: {
    height: 44,         // 顶栏高度从 50 减到 44
  },
  tabbar: {
    height: 32,         // 标签页高度从 38 减到 32
  },
  sidebar: {
    width: 200,         // 侧边栏宽度从 224 减到 200
    collapseWidth: 52,  // 折叠宽度从 60 减到 52
  },
  copyright: appCopyrightPreferences,
});
```

### 3.2 全局紧凑样式覆盖

**文件**：新建 `playground/src/styles/compact.css`

在应用入口引入，覆盖全局CSS变量和组件样式：

#### 3.2.1 基础变量调整

```css
:root {
  /* 字体相关 */
  --font-size-base: 13px;
  --menu-font-size: calc(var(--font-size-base) * 0.923); /* 12px */
  
  /* 圆角 */
  --radius: 0.25rem; /* 4px */
  
  /* 间距变量（用于自定义紧凑间距） */
  --spacing-compact: 0.5rem;   /* 8px */
  --spacing-tight: 0.25rem;    /* 4px */
}
```

#### 3.2.2 VbenForm 紧凑样式

覆盖表单项的间距和布局：

```css
/* 表单项紧凑间距 */
.vben-form {
  /* 表单项垂直间距从默认减少 */
  :deep(.ant-form-item) {
    margin-bottom: 12px;
  }
  
  /* 表单标签 */
  :deep(.ant-form-item-label) {
    padding-bottom: 4px;
    
    > label {
      height: 28px;
      line-height: 28px;
      font-size: 13px;
    }
  }
  
  /* 小尺寸表单控件 */
  :deep(.ant-input),
  :deep(.ant-select-selector),
  :deep(.ant-picker),
  :deep(.ant-input-number) {
    font-size: 13px;
  }
}
```

#### 3.2.3 vxe-table 进一步紧凑

```css
/* vxe-table 紧凑行高 */
.vxe-table {
  font-size: 13px;
  
  .vxe-body--row {
    height: 32px;
  }
  
  .vxe-header--row {
    height: 34px;
  }
  
  .vxe-cell {
    padding: 0 8px;
  }
  
  /* 工具栏紧凑 */
  .vxe-toolbar {
    padding: 6px 10px;
    font-size: 13px;
  }
  
  /* 分页紧凑 */
  .vxe-pager {
    font-size: 13px;
  }
}
```

#### 3.2.4 Ant Design Vue 组件紧凑化

```css
/* 按钮紧凑 */
.ant-btn {
  font-size: 13px;
  height: 28px;
  padding: 0 12px;
  border-radius: var(--radius);
  
  &.ant-btn-sm {
    height: 24px;
    padding: 0 8px;
    font-size: 12px;
  }
}

/* 输入框紧凑 */
.ant-input,
.ant-input-number,
.ant-select-selector,
.ant-picker {
  font-size: 13px;
  border-radius: var(--radius);
}

.ant-input-affix-wrapper {
  padding: 4px 11px;
  border-radius: var(--radius);
}

/* 表格紧凑 */
.ant-table {
  font-size: 13px;
  
  .ant-table-thead > tr > th,
  .ant-table-tbody > tr > td {
    padding: 8px 12px;
  }
  
  .ant-table-thead > tr > th {
    background: hsl(var(--muted));
  }
}

/* 弹窗紧凑 */
.ant-modal {
  font-size: 13px;
  
  .ant-modal-header {
    padding: 12px 20px;
  }
  
  .ant-modal-body {
    padding: 16px 20px;
  }
  
  .ant-modal-footer {
    padding: 10px 20px;
  }
}

/* 抽屉紧凑 */
.ant-drawer {
  font-size: 13px;
  
  .ant-drawer-header {
    padding: 12px 20px;
  }
  
  .ant-drawer-body {
    padding: 16px 20px;
  }
  
  .ant-drawer-footer {
    padding: 10px 20px;
  }
}

/* 标签紧凑 */
.ant-tag {
  font-size: 12px;
  padding: 0 6px;
  line-height: 20px;
  border-radius: calc(var(--radius) - 1px);
}

/* 卡片紧凑 */
.ant-card {
  font-size: 13px;
  
  .ant-card-head {
    min-height: 40px;
    padding: 0 16px;
    font-size: 14px;
  }
  
  .ant-card-body {
    padding: 12px 16px;
  }
}
```

#### 3.2.5 布局组件紧凑化

```css
/* 顶栏紧凑 */
.layout-header {
  height: 44px !important;
  
  .header-content {
    height: 44px;
  }
}

/* 标签页紧凑 */
.multiple-tabs {
  height: 32px !important;
  
  .tab-item {
    height: 28px;
    line-height: 28px;
    font-size: 12px;
  }
}

/* 侧边栏紧凑 */
.layout-sidebar {
  width: 200px !important;
  
  &.collapsed {
    width: 52px !important;
  }
  
  .menu-item {
    height: 36px;
    line-height: 36px;
    font-size: 13px;
  }
}
```

### 3.3 VbenForm 默认配置调整

**文件**：`playground/src/adapter/form.ts`

在 `initSetupVbenForm` 中添加紧凑模式的默认配置：

```typescript
async function initSetupVbenForm() {
  setupVbenForm<ComponentType>({
    config: {
      baseModelPropName: 'value',
      modelPropNameMap: {
        Checkbox: 'checked',
        Radio: 'checked',
        Switch: 'checked',
        Upload: 'fileList',
      },
      // 全局表单默认配置 - 紧凑模式
      defaultFormProps: {
        labelCol: { span: 6 },
        wrapperCol: { span: 18 },
        labelAlign: 'right',
        size: 'small',
      },
    },
    defineRules: {
      // ... existing rules
    },
  });
}
```

> 注意：需要确认 VbenForm 是否支持 `defaultFormProps` 配置项，如果不支持则通过样式覆盖实现。

### 3.4 vxe-table 配置优化

**文件**：`playground/src/adapter/vxe-table.ts`

在现有配置基础上进一步紧凑化：

```typescript
vxeUI.setConfig({
  grid: {
    align: 'center',
    border: false,
    columnConfig: {
      resizable: true,
    },
    formConfig: {
      enabled: false,
    },
    minHeight: 160, // 从 180 减到 160
    proxyConfig: {
      // ... existing config
    },
    round: false, // 关闭圆角
    showOverflow: true,
    size: 'small',
    // 行间距配置
    rowConfig: {
      height: 32,
    },
    // 表头配置
    headerRowConfig: {
      height: 34,
    },
    // 列配置
    columnConfig: {
      resizable: true,
    },
  } as VxeTableGridOptions,
  
  // 按钮尺寸
  size: 'small',
  
  // 表格尺寸
  table: {
    size: 'small',
  },
});
```

### 3.5 样式入口引入

**文件**：`playground/src/bootstrap.ts`

在现有样式引入后添加紧凑样式：

```typescript
import '@vben/styles';
import '@vben/styles/antdv-next';
import '#/styles/compact.css'; // 新增：紧凑风格样式
```

---

## 四、文件改动清单

| 序号 | 文件路径 | 改动类型 | 说明 |
|------|----------|----------|------|
| 1 | `playground/src/preferences.ts` | 修改 | 覆盖默认偏好设置（字体、圆角、布局尺寸等） |
| 2 | `playground/src/styles/compact.css` | 新建 | 全局紧凑样式（CSS变量、antd组件、vxe-table等） |
| 3 | `playground/src/bootstrap.ts` | 修改 | 引入紧凑样式文件 |
| 4 | `playground/src/adapter/form.ts` | 修改 | VbenForm 紧凑默认配置 |
| 5 | `playground/src/adapter/vxe-table.ts` | 修改 | vxe-table 进一步紧凑配置 |

---

## 五、实施步骤

### 步骤1：调整偏好设置默认值
- 修改 `playground/src/preferences.ts`
- 设置 fontSize: 13, radius: '0.25'
- 调整 header、tabbar、sidebar 尺寸

### 步骤2：创建全局紧凑样式
- 新建 `playground/src/styles/compact.css`
- 覆盖CSS变量（字体、圆角）
- 添加 Ant Design Vue 组件紧凑样式
- 添加 VbenForm 紧凑样式
- 添加 vxe-table 进一步紧凑样式
- 添加布局组件紧凑样式

### 步骤3：引入样式文件
- 修改 `playground/src/bootstrap.ts`
- 在样式引入部分添加紧凑样式

### 步骤4：优化VbenForm配置
- 修改 `playground/src/adapter/form.ts`
- 添加表单默认紧凑配置（如支持）

### 步骤5：优化vxe-table配置
- 修改 `playground/src/adapter/vxe-table.ts`
- 调整行高、最小高度、关闭圆角等

### 步骤6：验证与微调
- 启动 playground 验证效果
- 检查表单、表格、弹窗、按钮等组件
- 根据视觉效果微调间距和尺寸

---

## 六、潜在依赖与风险

### 6.1 依赖项

| 依赖 | 说明 |
|------|------|
| `@vben/preferences` | 偏好设置系统，已支持 fontSize 和 radius 动态调整 |
| `@vben/styles/antdv-next` | antd 样式覆盖层，紧凑样式需在此基础上叠加 |
| `@vben/common-ui` | VbenForm 组件，需确认其默认配置API |
| `@vben/plugins/vxe-table` | vxe-table 插件封装 |

### 6.2 风险点

| 风险 | 影响范围 | 应对方案 |
|------|----------|----------|
| 字体过小导致可读性下降 | 全局界面 | 13px 是ERP系统标准字号，可接受；如用户反馈可调整为 13.5px 或 14px |
| 部分组件样式覆盖不完整 | 特定antd组件 | 逐步发现逐步补充，优先级：表单、表格、弹窗、按钮 |
| 布局高度调整导致错位 | 侧边栏、顶栏、标签页 | 仔细测试各布局模式（侧边栏导航、顶部导航、混合导航） |
| vxe-table 行高过小影响操作 | 表格单元格 | 保持 small 尺寸，行高不低于 30px 确保点击区域 |
| 第三方组件不受控 | 某些非antd组件 | 针对具体组件单独处理 |

### 6.3 注意事项

1. **暗色模式兼容**：紧凑样式需同时支持亮色和暗色模式
2. **响应式适配**：移动端不应应用过于紧凑的样式
3. **可访问性**：确保紧凑模式下仍满足基本的可访问性要求
4. **主题切换兼容**：切换内置主题时紧凑样式应保持有效
5. **样式优先级**：紧凑样式应在基础样式之后引入，确保优先级正确

---

## 七、验证标准

### 7.1 功能验证

- [ ] 字体大小全局为 13px
- [ ] 全局圆角为 4px (0.25rem)
- [ ] VbenForm 表单项间距紧凑
- [ ] vxe-table 行高紧凑（32px左右）
- [ ] 按钮、输入框等组件为 small 尺寸
- [ ] 顶栏、标签页、侧边栏高度/宽度符合紧凑标准
- [ ] 弹窗、抽屉内边距减小

### 7.2 兼容性验证

- [ ] 亮色主题下显示正常
- [ ] 暗色主题下显示正常
- [ ] 切换内置主题（如violet、green等）样式正常
- [ ] 侧边栏折叠/展开正常
- [ ] 各布局模式（sidebar-nav、top-nav、mixed-nav）正常

### 7.3 响应式验证

- [ ] 桌面端显示正常
- [ ] 平板端显示正常
- [ ] 移动端显示正常（不应用过度紧凑）
