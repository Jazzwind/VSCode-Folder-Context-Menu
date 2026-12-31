# 通过 VSCode 打开当前文件夹

在 Windows 文件夹的空白处单击右键，选择“通过 VSCode 打开”。在 Windows 11 上，可能需要先选择“显示更多选项”。

## 使用前

先在资源管理器地址栏输入 `%LOCALAPPDATA%\Programs\Microsoft VS Code`，确认其中有 `Code.exe`。本文件适用于 VS Code 的默认用户安装位置。

导入前检查 `HKEY_CURRENT_USER\Software\Classes\Directory\Background\shell\VSCode`。如果该项已存在，请先导出备份，避免覆盖原有命令。

- 双击 [vscode_menu.reg](vscode_menu.reg) 并确认导入，只为当前用户添加菜单。
- [remove_vscode_menu.reg](remove_vscode_menu.reg) 会删除上述整个 VSCode 菜单项。如果曾备份同名项，可在删除后恢复备份。

导入文件采用 UTF-16 LE 编码。`hex(2)` 表示可展开的字符串，命令为 `"%LOCALAPPDATA%\Programs\Microsoft VS Code\Code.exe" "%V"`。`%V` 代表当前文件夹。
