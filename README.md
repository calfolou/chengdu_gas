# 成都燃气 Home Assistant 集成

<p align="center">
  <img src="https://raw.githubusercontent.com/calfolou/chengdu_gas/main/icon.png" alt="成都燃气" width="128" height="128">
</p>

在 Home Assistant 里看成都燃气的欠费、阶梯余量和月度账单。集成读取成都燃气微网厅默认燃气卡，适合想在能源面板一起看家庭用量和费用的用户。所有操作都用于查询。

<p align="center">
  <a href="https://my.home-assistant.io/redirect/hacs_repository/?owner=calfolou&repository=chengdu_gas&category=integration">
    <img src="https://my.home-assistant.io/badges/hacs_repository.svg" alt="在 HACS 中打开">
  </a>
</p>

## 能看什么

- 当前欠费、采暖用户标记、第一和第二阶梯余量及已用比例、三个阶梯的单价。
- 远传气表的累计读数（m³）和采集时间（`read_at`）。查不到有效远传数据时，读数实体显示为不可用。
- 最近一期账单的用气量、气费、欠费和结清状态。最近账单月份实体带有账单明细和月度汇总。更多历史可在「开发者工具 → 操作」运行「查询历史账单」并按页查看。
- 按账单月汇总的用气量和应收燃气费，可添加到 HA 能源面板。微网厅查询窗口滚动后，已经存进 HA 的历史仍可查看。
- 「欠费接口原文」传感器显示 `/micro/bill/arrearage` 解密后的 JSON；超过 HA 状态长度限制时，请查看 `decrypted_response` 属性。

## 安装与配置

### 通过 HACS 安装

1. 在 HACS 中选择「集成」，打开右上角菜单，选择「自定义仓库」。
2. 填写本仓库地址，类别选择「集成」，然后添加。
3. 在 HACS 的集成列表中找到「Chengdu Gas」，选择「下载」并选择一个已发布版本。
4. 重启 Home Assistant，进入「设置 → 设备与服务 → 添加集成」，搜索「成都燃气」或「Chengdu Gas」。
5. 输入成都燃气微网厅的手机号和登录密码。请先在微网厅选好默认燃气卡，HA 中的设备名称会显示卡号末四位。

仓库公开且被添加到 HACS 后，也可以直接通过 HACS 的自定义仓库流程安装。

### 手动安装

下载本仓库，将整个 `custom_components/cdgas` 目录复制到 HA 的配置目录。安装后应能找到 `<HA 配置目录>/custom_components/cdgas/manifest.json`。

每个配置条目对应添加时的默认卡。如果后来换了默认卡，原条目的更新会暂停。切回原卡可恢复更新，也可以用新默认卡添加一个条目。安装和配置流程曾在 Home Assistant Core 2026.10.2 上验证。

## 接入能源面板

在能源面板设置里添加「燃气消耗」，选同一卡的「成都燃气 · 月度账单用气量」统计。需要看费用时，再选「成都燃气 · 月度账单燃气费」。初次同步完成后才会出现这些统计项。

微网厅提供的是按月出账的数据。已结束账期的用量和费用记在账单月末，所以按天看时会集中在月底。迁移时请一起备份 HA 配置目录和 Recorder 数据库，以便保留已归档的账单和能源统计。

## 使用注意

默认每 6 小时刷新一次。已有数据时，如果接口暂时失败，HA 会保留上次的结果，标记 `data_stale`，并每 5 分钟尝试恢复。微网厅改版或账号登录方式变更，可能影响取数。

手机号和密码保存在 HA 的集成配置里。请妥善保管配置目录和备份，提交 Issue 时先遮住手机号、燃气卡号和账单信息。

## 免责声明

这是个人维护的第三方集成。请仅查询自己的账户或明确授权的账户。账单、阶梯余量和价格以成都燃气官方渠道为准。项目按现状提供，取数中断或账单差异请以官方查询结果处理。

代码使用 MIT 许可证。火焰图标来自 [Material Design Icons](https://github.com/Templarian/MaterialDesign-SVG/blob/master/svg/fire.svg)，这里加了橙色背景，图标适用 [Apache 2.0](custom_components/cdgas/brand/LICENSE-APACHE-2.0.txt)。
