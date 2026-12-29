# AI 全流程智能在线考试平台

[下载 exam-open.zip](https://github.com/xiaoqingxi666/ai-exam-platform/releases/download/initial-open-source/exam-open.zip) · [查看发布说明](https://github.com/xiaoqingxi666/ai-exam-platform/releases/tag/initial-open-source)

一个面向管理员、教师和学生的在线考试平台，围绕题库、组卷、考试、阅卷与成绩分析组织业务流程，并提供 AI 辅助功能。

## 项目介绍

平台将考试管理与日常练习集中到一个系统中。管理员可以维护用户与基础信息；教师可以管理试题、组织考试和查看结果；学生可以参加考试、练习并查看成绩。AI 辅助能力与题库和阅卷流程结合，帮助减轻重复性工作。

## 核心功能

### 题库管理
按科目、知识点、题型和难度组织试题，支持试题维护及 Excel 导入、导出，为组卷和练习提供题目来源。

### AI 辅助出题
根据科目、知识点、题型、难度和数量等条件生成试题，生成结果可供检查后使用。AI 内容可能存在错误，请在使用前进行人工审核。

### 试卷与考试
支持手动组卷和按规则自动组卷；教师可设置考试时间等信息并组织考试，学生在线答题，系统支持答题保存和考试结束后的处理。

### 阅卷、成绩与练习
支持客观题自动批改、主观题人工批改及 AI 辅助批改，结合成绩与统计信息帮助教师了解考试结果；学生可通过练习巩固知识。

## 技术栈

前端使用 Vue 3，后端使用 Spring Boot；项目运行涉及 MySQL 和 Redis。源码包包含前后端及相关配置、脚本，具体版本和部署方式请以源码包内说明为准。

## 项目运行截图

以下截图来自本地运行界面，展示的是初始或演示数据状态。

### 考试管理工作台

![考试管理工作台](exam-dashboard.png)

### AI 辅助出题

![AI 辅助出题界面](exam-ai.png)

## 获取与运行

[下载 exam-open.zip](https://github.com/xiaoqingxi666/ai-exam-platform/releases/download/initial-open-source/exam-open.zip)，解压后按包内的 README.md 配置和启动。

本次更新修复了 Windows PowerShell 5.1 对 Node.js 版本的误判。已发布试卷引用的题目无法单独或批量删除，删除关联草稿前仍需明确确认。

SHA-256 `9936e124bbadcaccd9004e3e660a1c19cc171d99944e04833ad7f38f1f69e271`

截图为旧界面，可能显示已移除的表格与 PDF 入口；请以 exam-open 版本为准。

准备 JDK 17、Maven、Node.js、MySQL 和 Redis 等环境，按照源码包内的 README 配置环境变量、数据库及服务，再启动前后端。AI 功能需要按源码说明配置相应的模型服务；请勿将密钥提交到公开仓库。
