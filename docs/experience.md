# Bug 修复经验总结

> 本文档记录 bug 修复过程中积累的经验教训，供后续开发参考。每次修复 bug 后应追加条目，处理新 bug 前应先查阅是否有可借鉴的经验。

---

## 1. React useEffect 中 setTimeout 被 cleanup 清除

**日期**: 2026-05-08
**场景**: 经文跳转高亮功能（scrollToVerse）
**现象**: `scrollIntoView` 和高亮动画始终不执行，但 effect 内部日志显示逻辑分支已正确进入。

### 根因

在 useEffect 中，先调用 `setState`（触发重渲染），再设置 `setTimeout`。当 setState 导致 effect 重新执行时，React 先执行上一次 effect 的 cleanup 函数（`clearTimeout`），把还没执行的定时器清除了。

```typescript
// 错误写法
useEffect(() => {
  if (!condition) return;
  setState(null);          // 触发重渲染 → effect 重新执行 → cleanup 清除 timer
  const timer = setTimeout(() => {
    doSomething();         // 永远不会执行！
  }, 300);
  return () => clearTimeout(timer);
}, [state]);

// 正确写法
useEffect(() => {
  if (!condition) return;
  const timer = setTimeout(() => {
    doSomething();
    setState(null);        // 在回调内部清除，确保 doSomething 先执行
  }, 300);
  return () => clearTimeout(timer);
}, [state]);
```

### 经验法则

1. **在 useEffect 中，setState 和 setTimeout 不要同时使用**——如果 setState 在 setTimeout 之前调用，cleanup 会清除 timer。
2. **setState 应放在 setTimeout 回调内部**，确保副作用先执行，再清除状态。
3. **调试时不要只看 effect 入口日志**，还要看 setTimeout 回调是否真正执行。如果入口日志有但回调没有，大概率是 cleanup 问题。

---

## 2. React 状态同步时序：props 更新先于数据就绪

**日期**: 2026-05-08
**场景**: 跨章节经文跳转（SearchResults → Reader）
**现象**: 跨章节跳转时高亮不生效，同章节跳转正常。

### 根因

React 的批量更新机制导致多个状态在同一个渲染周期内变化。当 `handleResultClick` 更新 tab 的 `book`/`chapter` 时，Reader 的 `initialBook`/`initialChapter` props 立即变化，内部 `book`/`chapter` state 同步更新。但 `useBibleData` 的数据获取是异步的，此时 `verses` 还是旧章节数据。

如果 effect 只检查 `book`/`chapter` 是否匹配目标就执行，会在旧 DOM 上操作并清除 `scrollToVerse`，导致新数据加载后无法再触发。

```typescript
// 错误判断：book/chapter 已更新但 verses 还是旧数据
if (scrollToVerse.bookId !== book || scrollToVerse.chapter !== chapter) return;
// ↑ 此时 book/chapter 已经是新值，检查通过，但 verses 是旧数据！

// 正确判断：验证 verses 的实际数据是否匹配
const firstVerse = verses.find(v => v.version === primaryVersion);
if (firstVerse && (firstVerse.bookId !== scrollToVerse.bookId ||
    firstVerse.chapter.toString() !== scrollToVerse.chapter)) {
  return; // verses 数据还是旧章节的，等数据更新后再执行
}
```

### 经验法则

1. **不要信任"元数据"状态来判断数据是否就绪**——`book`/`chapter` 等标识状态可能先于实际数据更新。应验证数据本身（如 verses 数组的内容）是否与目标匹配。
2. **跨组件/跨 hook 的状态同步存在时序差**——props 更新是同步的，数据获取是异步的。effect 中必须考虑"状态已更新但数据未就绪"的中间态。
3. **调试时记录完整状态快照**——同时记录 `book`、`chapter`、`verses.length`、`firstVerse`、`loading` 等关联状态，才能发现时序问题。

---

## 3. 调试策略：从"不工作"到"找到根因"

**日期**: 2026-05-08
**场景**: 上述两个 bug 的调试过程

### 踩过的坑

1. **过早优化假设**——前 4 次修复都假设问题在 effect 的触发时机（何时执行），实际根因在 effect 的执行结果（setTimeout 被 cleanup 清除）。
2. **日志位置不够深**——只在 effect 入口打日志，看到 "EXECUTING" 就以为逻辑正确，没发现 setTimeout 回调从未执行。
3. **忽略 React 的 cleanup 机制**——在 useEffect 中使用 setTimeout 时，没有考虑 setState 触发重渲染后 cleanup 会清除 timer。

### 有效的调试方法

1. **在 setTimeout 回调内部也打日志**——确认回调是否真正执行，而不仅仅是 effect 入口。
2. **在 store 层面追踪状态变化**——在 `setScrollToVerse` 实现中加日志，追踪何时被调用、调用栈是什么，发现 `setScrollToVerse(null)` 在 setTimeout 之前被调用。
3. **记录完整状态快照**——同时记录多个关联状态（scrollToVerse、loading、book、chapter、firstVerse），而不是只看单个状态，才能发现时序问题。
4. **逐步缩小范围**——先确认 effect 是否触发，再确认条件分支是否正确，再确认 DOM 操作是否执行，最后确认结果是否被覆盖。

### 经验法则

1. **日志要覆盖完整执行链路**——effect 入口 → 条件判断 → setTimeout 回调 → DOM 操作，每一层都要有日志。
2. **"逻辑正确但结果不对"时，检查副作用时序**——特别是 cleanup、setState 顺序、异步回调是否被取消。
3. **在 Zustand store 的 setter 中加日志**——可以追踪状态变化的来源和调用栈，比只在组件中观察更有效。
4. **不要假设"这次应该修好了"**——每次修复后必须构建部署验证，避免在错误假设上叠加更多修复。

---
## 重装中断的PostgreSQL

- **日期**：2026-07-15
- **标签**：#Homebrew #PostgreSQL #安装中断
- **场景**：在未安装 Docker 的 macOS 上通过 Homebrew 安装 PostgreSQL 17 与 pgvector，为本地 Prisma 开发环境提供数据库。
- **现象**：首次安装报错 `Error: unknown install step: link_dir`；再次执行 `brew install` 显示已安装，但启动时报 `could not access directory`，手动初始化又报 `postgres.bki does not exist`。
- **根因**：旧版 Homebrew 已创建 Cellar/opt 记录后才在 post-install 阶段失败，formula 因此被标记为已安装，但数据目录初始化和共享文件链接没有完整执行；普通 `brew install` 会跳过这个半安装状态，无法自动修复。
- **解法**：先更新 Homebrew，再对损坏 formula 执行重装，让 bottle 解压、链接和 post-install 全部重新执行。

```bash
brew update
brew reinstall postgresql@17
brew services start postgresql@17
```

- **经验法则**：当 Homebrew 安装中断后出现“已安装”但缺文件或缺数据目录时，先检查 Cellar、日志和 formula 状态；确认没有旧数据后使用 `brew reinstall`，不要只重复 `brew install` 或盲目手工 `initdb`。
- **反模式**：在共享文件缺失时直接运行 `initdb`，只会得到 `postgres.bki does not exist`，因为问题位于 formula 本体而非数据目录。

---
## 补齐种子前置数据

- **日期**：2026-07-15
- **标签**：#Prisma #Seed #数据完整性
- **场景**：初始化空数据库并导入 CUV、KJV、地点、旅程、事件和主题种子数据。
- **现象**：经文脚本成功退出却跳过 `Song of Solomon` 或 `Revelation of John`；旅程脚本也成功退出，但因核心地点尚未导入，只生成 46 个残缺站点。
- **根因**：经文 JSON 的书卷名与脚本映射表采用了不同别名，未知书卷分支只警告并继续；旅程脚本依赖 `seed_locations.ts` 预置的地点，却没有显式检查该前置条件，因此错误的执行顺序不会导致非零退出码。
- **解法**：补充书卷别名，并按地点 → 经文地点关联 → 旅程的顺序执行；对已经生成的残缺旅程先清理后重建。

```javascript
"Song of Solomon": { id: "Sng", name: "雅歌" }
"Revelation of John": "Rev"
```

- **经验法则**：当种子脚本“成功但有跳过警告”时，先把警告视为数据失败；导入结束后必须核对版本总数、66 卷 distinct 数量和关联记录数，并明确执行依赖顺序。
- **反模式**：只根据进程退出码判断种子成功，会把整卷缺失或关联不完整的数据带入运行环境。
