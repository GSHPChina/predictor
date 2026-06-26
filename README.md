# 个体死亡概率预测系统

基于流行病学数据的多维风险评估模型，综合人口统计、疾病史、生活方式和环境因素，估算个体未来死亡概率。

## 功能

- **5步表单**：基本信息 → 疾病史 → 生活方式 → 环境因素 → 预测结果
- **基准死亡率**：基于中国2020年生命表（Life Table），按年龄/性别插值
- **100种死因**：基于GBD 2019中国数据，覆盖15大类、100种细分死因
- **疾病风险**：14种慢性病 + 家族史 + 遗传突变的相对风险（RR）
- **生活方式**：吸烟、饮酒、运动、BMI、饮食、睡眠
- **环境因素**：空气质量、职业、出行、收入、教育、医保、治安
- **竞争风险模型**：`P(死亡) = 1 - Π(1 - qi × RR_i)`
- **结果展示**：
  - 预期剩余寿命
  - 未来 1/5/10/20 年死亡概率
  - Top 20 死因条形图 + 15大类汇总
  - 全部100种死因明细表（含每项数据来源）
  - 与同龄平均人群对比（Canvas图表）
  - 可改变风险因素及预期寿命改善

## 使用

直接用浏览器打开 `index.html`，无需服务器、无需安装。

```bash
# 或者用本地服务器
npx serve .
```

## 数据来源

| 类别 | 来源 |
|------|------|
| 死因构成 | GBD 2019 China, Lancet 2020; 中国死因监测数据集 |
| 肿瘤 | 中国国家癌症中心年报 2022 (Zheng RS, JNCC 2022) |
| 心血管 | Framingham 风险评分; Zhao D, JACC 2019; Wang W, Lancet 2019 |
| 呼吸系统 | Wang C, Lancet 2018; Raghu G, AJRCCM 2011 |
| 传染病 | WHO Global TB Report 2020; UNAIDS 2020 |
| 神经系统 | GBD 2016 Dementia/Parkinson Collaborators, Lancet Neurol |
| 意外伤害 | WHO Road Safety 2018; James SL, Lancet 2019 |
| 吸烟 | Jha P et al. NEJM 2013; US Surgeon General 2014 |
| 饮酒 | GBD 2020 Alcohol Collaborators, Lancet 2022 |
| BMI | Global BMI Collaboration, Lancet 2016 |
| 空气污染 | Burnett et al. Lancet 2014; Chen et al. PNAS 2013 |
| 计算方法 | Prentice RL, Biometrics 1978; Chiang CL, 1984 |

每种死因均附有独立的文献来源，详见结果页面中的展开列表。

## 免责声明

本工具基于统计模型和公开流行病学数据，**仅供参考**，不构成任何医学建议或临床诊断。个体健康状况请咨询专业医疗人员。

## License

MIT
