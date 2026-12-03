# 数据字典与录入规范

## 供应商 suppliers
- supplier_id：内部唯一编号，例如 SUP-0001。
- company_name：公司法定或公开名称；不确定时保留原文并标记待核实。
- country：国家。
- supplier_type：矿山生产商 / 贸易商 / 加工厂 / 综合集团 / 待核实。
- commodities：产品类别，多个值用分号分隔。
- relationship_status：未联系 / 已联系 / 已回复 / 询价中 / 样品阶段 / 合作中 / 暂停 / 不符合要求。
- operating_status：正常运营已核实 / 试生产 / 建设中 / 勘探 / 暂停或停产 / 状态待核实。
- confidence：高 / 中 / 低。
- last_verified_date：最后核实日期。
- next_action：下一步动作。

## 矿山项目 mine_projects
- project_id：项目唯一编号，例如 MINE-0001。
- operator / owner：运营方和所有权主体分开记录。
- development_stage：勘探 / 可研 / 建设 / 试生产 / 商业运营 / 暂停 / 待核实。
- capacity_value + capacity_unit：产能数值及单位。
- capacity_basis：实际产量 / 设计产能 / 规划产能 / 公告目标 / 待核实。
- production_evidence：证明实际生产的证据摘要及链接。
- export_to_china_status：已出口 / 曾出口 / 未证实 / 未出口 / 待核实。

## 证据 research_log
每条关键事实单独一行。记录 source_title、source_url_or_file、publisher、published_date、accessed_date、claim、confidence、verification_notes。
来源优先级：政府/监管/交易所公告、公司正式披露、港口/铁路/海关数据、可信行业媒体、其他媒体、社交媒体/未经证实信息。
新闻稿中的“计划投产”不能证明已稳定商业生产。

## 邮件与联系人
contacts、interactions 可以记录业务联系人和沟通摘要。个人手机号、私人邮箱、合同、报价等敏感信息不要上传公开仓库。GitHub 仓库必须设为 Private。
