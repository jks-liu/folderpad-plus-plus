2026年10月4日

根据AGENTS.md实现插件，有什么问题尽管问。notepad++已安装。

- 修复bug：用鼠标拖动其面板大小后，文件列表消失
- 语言设置只能放在面板中吗，notepad++插件有专门的页面用于设置吗？

2026年10月5日

- 将语言设置从面板移到独立设置窗口
- 添加新功能：右键tab时执行打开文件操作，但默认路径设为tab对应文件夹

2026年10月7日

- 添加文件夹时默认路径是当前打开文件的文件夹

插件添加到官方源`https://github.com/notepad-plus-plus/nppPluginList`有什么要求吗？步骤是怎样的？

好的，按照你列出的要求做最后的发布准备工作

2026年10月8日

- 添加新功能：左键双击tab在资源管理器中打开对应的文件夹


2026年10月12日

我使用github，通常使用形如`releases/vx.x.x`的annotated tag作为正式发部。
目前我的方法是本地编译，再手动发布。
GitHub有相关机制（比如CI），让其看到类似`releases/vx.x.x`的tag就自动编译并发布吗？

2026年11月25日
当前要求annotated tag吗？还是普通tag就行

点击列表选择文件后，插件UI总是闪烁一下，很不友好，尤其是文件多的时候。
添加“右键点击文件关闭”的功能。

添加一个install脚本（或者exe），双击（或命令行）后自动通过uac获取admin权限并将dll复制到插件位置，必要时提示关闭正在运行的软件。

选择tab后默认打开此tab最后打开的文件。

将Other分为2个tab，一个对应打开的文件，一个对应新建的文件（即尚未保存到真实文件）


2026年12月1日

```
Run ./tools/validate-release-tag.ps1 -Tag $env:RELEASE_TAG -ExpectedCommit $env:RELEASE_COMMIT
Exception: D:\a\folderpad-plus-plus\folderpad-plus-plus\tools\validate-release-tag.ps1:27
Line |
  27 |      throw "Missing or empty release notes: $notes"
     |      ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
     | Missing or empty release notes: D:\a\folderpad-plus-plus\folderpad-plus-plus\docs\releases\1.3.3.md
Error: Process completed with exit code 1.
```
请去除这个github ci限制
