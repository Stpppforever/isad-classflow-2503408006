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
