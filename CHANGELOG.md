# 更新日志

## 未发布
### 改动文件
- classflow.js：移除 showStats 遗留 console.log 调试输出
- .gitignore：排除 vendor/、选课名单.json、.DS_Store
- 05-实施成果/验证记录.md：记录本次清理与验证
- 其余项目文件：首次纳入 Git 管理

### 改动原因
- 清理答题统计排查时遗留的调试输出
- 避免第三方依赖、运行生成的名单文件和系统杂项进入版本库
- 建立项目初始版本管理与验证留痕

### 验证命令与结果
- node --check classflow.js：无报错
- node --check classflow-cloud.js：无报错
- grep -n "showStats questions" classflow.js：无输出
- 名单导入、考勤标记、上传、弹幕、练习页面回归：待补测

## 过程化课堂数据留存约定
- 路径：05-实施成果/
- 格式：Markdown（.md），记录操作步骤、验证命令、结果与截图文件名
- 字段：时间、操作项、涉及文件、验证命令、结果、操作人
- 名单类数据：仅保留虚构测试样例；真实姓名、学号、联系方式不入库
- 提交频率：每完成一个功能点或修复点，确认无敏感信息后提交一次

### 2026-12-17 盘账复核补充
- 复核 `classflow.js`、`classflow-cloud.js`：`node --check` 均无报错。
- 教师校验保留前端 SHA-256 哈希演示方案（`teacherCodeHash`、`calcSha256`、异步 `checkTeacherCode`），不回退明文 `teacherCode`。
- 说明：前端哈希仅用于本机演示，不是服务端安全鉴权，不能当作真正访问控制。
- 复核 `pages/`、`style.css`：已在 `ef7a8b1` 纳入版本库；重复从 `origin/feat/a3-teacher-auth` 检出后工作区无变化。
- 选课名单继续由 `.gitignore` 排除，真实姓名、学号、联系方式不入库；`vendor/` 不主动提交。
- 页面人工交互回归仍待补测，不记为已全部通过。
