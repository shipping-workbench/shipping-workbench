# 在线航运业务工作台（第一阶段基础版）

## 当前完成内容
- 基于 V4.7 原有界面和业务逻辑改造。
- 保留航次、合同时间、Laycan / Narrow Laycan、ETA、八大节点、双时区、节假日提醒、费用字段。
- 增加 Supabase 云端数据读取、写入和 Realtime 更新。
- 保留原有 JSON 导出/导入；导入 V4.7 JSON 后会同步到云端。
- 增加云端连接状态提示。
- 云端表按航次 ID 存储 JSONB，便于第一阶段最大限度保留 V4.7 数据结构。
- 增加数据库操作审计触发器。

## 重要：当前访问模型的安全风险
本版本按你的要求启用匿名公开读、写、改、删。任何知道网址的人都可以查看、创建、修改和删除全部航次数据。anon key 会出现在网页源代码中，它不是密码，也不能作为权限保护。
**不要在此公开版中录入真实客户身份、合同原件、银行信息、商业机密或不适合公开的数据。**
审计表不开放给匿名 API，但数据库管理员可在 Supabase 后台查看。公开用户仍可能通过大量写请求造成滥用；此基础版尚未实现可靠的匿名用户身份、细粒度权限、应用层限流和冲突锁。

## 部署步骤

### A. 创建 Supabase 项目
1. 打开 https://supabase.com/ 创建项目。
2. 进入 SQL Editor。
3. 打开 `supabase-schema.sql`，复制全部 SQL 并运行。
4. 在 Project Settings -> API 中复制 Project URL 和 anon/public key。
5. 检查 Database -> Replication / Publications，确认 `voyage_records` 已启用 Realtime。

### B. 配置前端
1. 打开 `supabase-config.js`。
2. 将 `https://YOUR_PROJECT_ID.supabase.co` 替换为你的 Project URL。
3. 将 `YOUR_SUPABASE_ANON_KEY` 替换为 anon/public key。
4. 不要把 service_role key 放入网页；它具有绕过 RLS 的高权限，绝不能公开。

### C. GitHub Pages
1. 创建一个 GitHub repository，例如 `shipping-workbench`。
2. 上传本文件夹中的 `index.html`、`supabase-config.js`。
3. 在 Settings -> Pages 中选择 Deploy from a branch，选择 `main` 和 `/ (root)`。
4. 等待 GitHub Pages 发布，使用页面显示的网址访问。

## V4.7 数据迁移
1. 在原 V4.7 工作台中点击“导出备份”，下载 JSON。
2. 部署并配置在线版，打开 GitHub Pages 网址。
3. 点击在线版的“导入备份”，选择刚才下载的 JSON。
4. 导入后在线版会调用云端 upsert，把每条航次写入 `voyage_records`。
5. 在另一台设备或无痕窗口打开同一网址，确认航次能同步出现。

注意：不同网址/域名的 localStorage 不互通，所以必须通过 V4.7 的 JSON 导出/在线版 JSON 导入完成迁移。

## 当前阶段限制
- 多人同时编辑同一航次时，当前为最后写入覆盖；尚未做字段级合并或乐观锁。
- Realtime 订阅用于刷新航次数据；浏览器离线时只保留本地缓存，重新联网后需重新载入/再次保存。
- 国家假日数据仍依赖现有前端查询逻辑；本阶段没有增加后台定时抓取服务。
- 操作日志记录数据库行级变化，但由于公开匿名写入，无法可靠识别真实操作者身份。
- 目前云端结构先采用每个航次一行 JSONB，以最大限度兼容 V4.7；后续稳定后再拆分合同、船舶、费用和任务子表。
