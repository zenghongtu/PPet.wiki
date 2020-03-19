Ps：需要有基本的 JavaScript 开发知识，如果有 Electron 开发经验更好~

首先来看一下插件基本结构

```
module.exports = () => {
  // 插件运行逻辑，可以进行一些事件监听、网络请求等

  return () => {
   // 插件停止时执行，常见的用法是清理插件事件监听
  };
};
```

## 全局变量

### ppet（继承自 BrowserWindow 实例）

#### showMessage(text, timeout=4000, priority=0) - text 要说的话 - timeout 这句话持续的时间 - priority 这句话的优先级（当多句话同时触发时，以此进行比较）

#### 其他方法

参考 [BrowserWindow | Electron](https://www.electronjs.org/docs/api/browser-window)

### fetch

同 window.fetch

### app

参考 [app | Electron](https://www.electronjs.org/docs/api/app)

### 定时器、延时器

同 window 中的定时器、延时器

### process

同 node.js 中的 process
