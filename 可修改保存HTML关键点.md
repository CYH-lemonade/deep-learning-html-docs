# 可修改保存的单文件 HTML 关键实现

本文分析当前深度学习汇报网页 `/root/deep-learning-report.html` 中的实时编辑、浏览器保存与 HTML 导出实现。

## 一、整体方案

当前方案采用纯前端实现，无需后端：

1. 进入编辑模式后，通过 `contenteditable` 让页面文字可直接修改。
2. 使用输入事件监听修改，并在停止输入约 700 毫秒后自动保存。
3. 使用 `localStorage` 保存全部幻灯片的 HTML 内容。
4. 页面重新加载时读取 `localStorage`，恢复最近保存的内容。
5. 点击“导出 HTML”时克隆页面，移除编辑控件与编辑属性，再通过 `Blob` 下载为完整 HTML 文件。

## 二、编辑工具栏

工具栏提供三项操作：

- **编辑内容**：切换编辑模式。
- **保存**：立即保存到浏览器。
- **导出 HTML**：下载包含当前修改的独立 HTML 文件。

```html
<div class="edit-toolbar" aria-label="页面编辑工具">
  <span class="save-state" id="saveState">未修改</span>
  <button class="edit-button primary" id="editMode" type="button">
    编辑内容
  </button>
  <button class="edit-button" id="saveContent" type="button">
    保存
  </button>
  <button class="edit-button" id="exportHtml" type="button">
    导出 HTML
  </button>
</div>
```

工具栏采用固定定位，编辑状态由 `body.editing` 控制。

```css
body.editing [contenteditable="true"] {
  outline: 1px dashed rgba(102, 228, 220, .5);
  outline-offset: 5px;
  border-radius: 4px;
}

body.editing [contenteditable="true"]:focus {
  outline: 1px solid var(--cyan);
  background: rgba(102, 228, 220, .035);
}
```

虚线轮廓用于提示可编辑区域，聚焦时轮廓变为实线。

## 三、启用和关闭内容编辑

通过 `editableSelector` 限定可以修改的元素，避免用户误修改按钮、容器或页面结构。

```javascript
const editableSelector =
  ".slide h1, .slide h2, .slide h3, " +
  ".slide p, .slide b, .slide span, .slide small";

function editableElements() {
  return [...document.querySelectorAll(editableSelector)];
}

function setEditing(enabled) {
  document.body.classList.toggle("editing", enabled);

  editableElements().forEach(element => {
    element.setAttribute(
      "contenteditable",
      enabled ? "true" : "false"
    );
  });

  editButton.textContent =
    enabled ? "完成编辑" : "编辑内容";
}
```

关键点：

- `contenteditable="true"` 是浏览器原生提供的文本编辑能力。
- 不允许编辑幻灯片容器或排版结构，只允许修改标题、段落和文本片段。
- 编辑模式通过文案和样式切换，默认关闭。

## 四、读取并保存幻灯片内容

保存的不是整个页面，而是每个幻灯片的 `innerHTML` 数组。这样保留了幻灯片中的标题、段落、图标、标签和排版标签。

```javascript
function readSlides() {
  return [...document.querySelectorAll(".slide")]
    .map(slide => slide.innerHTML);
}
```

保存时将数组转成 JSON 字符串，再写入浏览器的 `localStorage`：

```javascript
const STORAGE_KEY = "deep-learning-report-content-v1";

function saveContent(showStatus = true) {
  try {
    localStorage.setItem(
      STORAGE_KEY,
      JSON.stringify(readSlides())
    );

    if (showStatus) {
      saveState.textContent = "已保存";
    }
  } catch (error) {
    saveState.textContent = "保存失败";
  }
}
```

### 为什么使用 `JSON.stringify`

`localStorage`只能保存字符串。序列化后会得到类似：

```json
[
  "<section class=\"slide\">...</section>",
  "<section class=\"slide\">...</section>"
]
```

保存数组也便于验证幻灯片数量，避免旧版本数据恢复到错误的页面结构。

## 五、防抖式实时保存

不能让每一次输入都立即执行磁盘或存储操作。当前实现使用定时器防抖：停止输入 700 毫秒后再保存一次。

```javascript
let saveTimer = null;

document.addEventListener("input", event => {
  if (!editing) return;
  if (!event.target.closest(".slide")) return;

  saveState.textContent = "修改中...";
  clearTimeout(saveTimer);

  saveTimer = setTimeout(() => {
    saveContent(true);
  }, 700);
});

editButton.addEventListener("click", () => {
  setEditing(!editing);
});

saveButton.addEventListener("click", () => {
  saveContent(true);
});
```

关键点：

- 监听整个页面的 `input`事件。
- 只处理位于 `.slide`中的输入。
- 每次输入都会取消上一个定时器。
- 停止输入后保存一次，减少重复写入。
- 手动保存按钮可绕过防抖立即保存。

## 六、刷新后恢复内容

页面初始化时读取保存数据，再逐页写回：

```javascript
function restoreContent() {
  try {
    const stored = JSON.parse(
      localStorage.getItem(STORAGE_KEY)
    );

    if (
      !Array.isArray(stored) ||
      stored.length !==
        document.querySelectorAll(".slide").length
    ) {
      return;
    }

    [...document.querySelectorAll(".slide")]
      .forEach((slide, index) => {
        slide.innerHTML = stored[index];
      });

    saveState.textContent = "已恢复";
  } catch (error) {
    saveState.textContent = "恢复失败";
  }
}

restoreContent();
setEditing(false);
```

恢复逻辑只接受数组长度与当前幻灯片数量一致的数据，能减少旧内容数量变化造成的异常。

## 七、导出为独立 HTML

导出时先保存浏览器数据，再克隆整个文档：

```javascript
exportButton.addEventListener("click", () => {
  saveContent(false);

  const exported =
    document.documentElement.cloneNode(true);

  exported
    .querySelector("body")
    ?.classList.remove("editing");

  exported
    .querySelector(".edit-toolbar")
    ?.remove();

  exported
    .querySelectorAll("[contenteditable]")
    .forEach(element =>
      element.removeAttribute("contenteditable")
    );

  exported
    .querySelectorAll("[spellcheck]")
    .forEach(element =>
      element.removeAttribute("spellcheck")
    );

  const blob = new Blob(
    ["<!DOCTYPE html>\n", exported.outerHTML],
    { type: "text/html;charset=utf-8" }
  );

  const url = URL.createObjectURL(blob);
  const link = document.createElement("a");

  link.href = url;
  link.download = "深度学习汇报.html";
  document.body.appendChild(link);
  link.click();
  link.remove();

  setTimeout(
    () => URL.revokeObjectURL(url),
    1000
  );
});
```

导出 HTML 的关键是：

1. 克隆页面，而不是破坏当前浏览器中的页面。
2. 删除编辑工具栏。
3. 删除 `contenteditable` 和 `spellcheck` 属性。
4. 使用 `Blob` 将文档序列化为 HTML。
5. 使用临时对象地址和下载链接触发浏览器下载。

导出的文件仍保留原页面的样式、脚本、翻页逻辑和当前修改内容。

## 八、保存边界和注意事项

### 浏览器保存与文件保存的区别

`localStorage` 保存的是浏览器中的副本，并不会直接覆盖磁盘上的原始 HTML 文件。

- 刷新或重新打开同一来源的页面：能够恢复修改。
- 使用“导出 HTML”：可获得包含修改的独立文件。
- 清除浏览器缓存或更换浏览器：不会自动携带原保存数据。
- 不同域名、端口或协议可能拥有独立的 `localStorage`。

### 文件来源限制

通过 `file:///`直接打开时，浏览器对存储行为的处理可能因浏览器而异。发布到本地服务器或静态网站时，保存行为通常更加稳定。

示例：

```bash
python -m http.server 8000
```

然后访问：

```text
http://localhost:8000/deep-learning-report.html
```

### 安全限制

保存前应避免把用户输入直接拼接到页面脚本或执行代码的上下文中。当前实现保存的是页面 HTML，而不是执行输入中的脚本，因此不需要为文本修改建立复杂的模板替换逻辑；若扩展为富文本或用户脚本编辑，应额外进行净化和权限控制。

## 九、扩展方向

当前实现适合演示和单人编辑，后续可按需升级：

- 支持新增、删除和复制幻灯片。
- 添加撤销与重做。
- 保存文档标题和幻灯片顺序。
- 使用 IndexedDB 保存更大的富文本内容。
- 添加版本号和“恢复默认内容”。
- 使用后端接口实现账号、协作和云端保存。
- 使用在线文档或协作框架实现多人实时编辑。

## 十、核心代码清单

本功能主要集中在 HTML 文件末尾的脚本区块中：

1. `editableSelector`：限定可编辑元素。
2. `setEditing()`：切换编辑状态。
3. `readSlides()`：读取页面中的每页内容。
4. `saveContent()`：保存到 `localStorage`。
5. `restoreContent()`：加载已保存内容。
6. 输入事件防抖：实现七百毫秒延迟自动保存。
7. 导出逻辑：克隆并清理页面，再生成下载文件。

这套方案的特点是：无依赖、可离线运行、实现成本低，并且能够同时提供浏览器持久保存和独立 HTML 导出。
