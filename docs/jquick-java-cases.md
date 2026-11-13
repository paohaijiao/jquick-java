# JQuick-Java 业务案例集（50 例）

> 面向读者：后端架构师、技术负责人、业务产品经理。
>
> 本案例集以**引擎能力维度**组织，按「基础准入 → 加权评分 → 分段公式 → 规则组合 → 路由编排 → 综合决策」由浅入深递进，行业场景跨组打散。读者可通过这 50 个案例，系统性理解 JQuick-Java 能做什么、具备哪些能力，以及适用边界。
>
> 本案例集配套的 XML 规则与单元测试全部位于本仓库测试代码中，可直接运行（Java 8+）：
>
> | 分组 | XML 规则文件 | 规则代理接口 | 单元测试 |
> | --- | --- | --- | --- |
> | 组1 | `src/test/resources/cases/group01-admission.xml` | `com.github.paohaijiao.cases.group01.Group01Mapper` | `Group01Test` |
> | 组2 | `src/test/resources/cases/group02-scoring.xml` | `com.github.paohaijiao.cases.group02.Group02Mapper` | `Group02Test` |
> | 组3 | `src/test/resources/cases/group03-tiered.xml` | `com.github.paohaijiao.cases.group03.Group03Mapper` | `Group03Test` |
> | 组4 | `src/test/resources/cases/group04-discount.xml` | `com.github.paohaijiao.cases.group04.Group04Mapper` | `Group04Test` |
> | 组5 | `src/test/resources/cases/group05-routing.xml` | `com.github.paohaijiao.cases.group05.Group05Mapper` | `Group05Test` |
> | 组6 | `src/test/resources/cases/group06-complex.xml` | `com.github.paohaijiao.cases.group06.Group06Mapper` | `Group06Test` |
>
> 运行方式：`mvn clean test -Dtest="com.github.paohaijiao.cases.**"`。

JQuick-Java 是一款 Java 8+ 轻量级规则脚本引擎：在 XML 中编写规则逻辑，通过定义 Java 接口、以接口代理方式调用；支持规则热加载，修改规则无需重启应用服务；脚本可调用宿主工程的 Java 对象与静态方法，并内置脚本调用黑白名单进行安全管控；配套 IDEA 插件提供语法高亮与实时诊断。

---

# 组1｜基础条件准入校验（案例 01–10）

**本组能力简介**：基础布尔条件判断、阈值校验、名单过滤，输出明确的准入判定结果。适用于将散落在 Java 代码中的硬编码 `if-else` 迁移为可配置规则，运营或业务侧可动态调整准入阈值，调整后借助热加载即时生效，无需重新打包发布。

本组输出统一为枚举：`PASS`（准入）/ `REJECT`（拒绝）。

---

### 【金融】｜个人消费贷款年龄准入

- **业务目标**：借款人年龄须落在 `[18, 65]` 区间内，方可进入后续授信流程。
- **输入**：`age`（int，年龄）
- **输出**：`result`（String，枚举 `PASS` / `REJECT`）
- **用到 JQuick 能力点**：布尔比较运算、区间阈值校验（上下界闭区间）、枚举结果返回。
- **规则索引**：`case01LoanAgeAdmit` ↔ `Group01Test.case01LoanAgeAdmit`。

### 【保险】｜低保费产品健康告知准入

- **业务目标**：低保费、免体检产品在投保环节进行健康告知，吸烟或患有慢性疾病任一则拒保。
- **输入**：`isSmoker`（boolean，是否吸烟）、`hasChronicDisease`（boolean，是否有慢性疾病）
- **输出**：`result`（String，枚举 `PASS` / `REJECT`）
- **用到 JQuick 能力点**：多条件「或」组合、布尔入参判断、一票否决。
- **规则索引**：`case02InsuranceLowPremiumAdmit` ↔ `Group01Test.case02InsuranceLowPremiumAdmit`。

### 【电商】｜优惠券使用订单门槛准入

- **业务目标**：某满减券仅限订单金额满 100 元时使用，未达门槛在结算环节直接拦截。
- **输入**：`orderAmount`（double，订单金额）
- **输出**：`result`（String，枚举 `PASS` / `REJECT`）
- **用到 JQuick 能力点**：单阈值比较、金额型浮点入参、硬编码阈值外置为可热调整规则。
- **规则索引**：`case03CouponThresholdAdmit` ↔ `Group01Test.case03CouponThresholdAdmit`。

### 【制造】｜合格供应商黑名单过滤

- **业务目标**：新订单下发前校验供应商资质，评级为 D/E 或近批次质检分低于 60 分的供应商不得接单。
- **输入**：`supplierLevel`（String，供应商评级 `A`/`B`/`C`/`D`/`E`）、`qualityScore`（int，质检分 0–100）
- **输出**：`result`（String，枚举 `PASS` / `REJECT`）
- **用到 JQuick 能力点**：字符串枚举匹配（名单过滤）、多条件「或」组合、数值阈值联合判定。
- **规则索引**：`case04SupplierBlacklistAdmit` ↔ `Group01Test.case04SupplierBlacklistAdmit`。

### 【供应链】｜干线配送区域与重量准入

- **业务目标**：零担干线产品仅覆盖东部、南部、北部三大区域，且单票重量不超过 30kg。
- **输入**：`region`（String，区域编码 `EAST`/`SOUTH`/`NORTH`/`WEST`/`OTHER`）、`weight`（double，单票重量 kg）
- **输出**：`result`（String，枚举 `PASS` / `REJECT`）
- **用到 JQuick 能力点**：多条件「或」与「与」嵌套组合、白名单区域匹配、重量上限校验。
- **规则索引**：`case05DeliveryAreaAdmit` ↔ `Group01Test.case05DeliveryAreaAdmit`。

### 【政务】｜困难家庭生活补贴准入

- **业务目标**：核定困难家庭生活补贴资格，要求家庭月人均收入不高于 3000 元且在本地连续居住满 3 年。
- **输入**：`householdIncome`（double，家庭月人均收入）、`residentYears`（int，本地居住年数）
- **输出**：`result`（String，枚举 `PASS` / `REJECT`）
- **用到 JQuick 能力点**：多条件「与」组合、收入上限与年限下限双阈值。
- **规则索引**：`case06SubsidyHouseholdAdmit` ↔ `Group01Test.case06SubsidyHouseholdAdmit`。

### 【人力】｜实习生转正录用准入

- **业务目标**：实习生转正须同时满足绩点 3.0 以上、无挂科记录、转正面试 60 分以上。
- **输入**：`gpa`（double，在校绩点）、`hasFailCourses`（boolean，是否有挂科）、`interviewScore`（int，面试分）
- **输出**：`result`（String，枚举 `PASS` / `REJECT`）
- **用到 JQuick 能力点**：多条件「与」组合、数值与布尔混合判定。
- **规则索引**：`case07InternAdmit` ↔ `Group01Test.case07InternAdmit`。

### 【物流】｜普货运输危险品过滤

- **业务目标**：普通货运渠道拒收爆炸品、有毒品、放射性物品，同时单票重量不得超过 1000kg。
- **输入**：`cargoCategory`（String，货物品类 `EXPLOSIVE`/`TOXIC`/`RADIOACTIVE`/`GENERAL`）、`weight`（double，单票重量 kg）
- **输出**：`result`（String，枚举 `PASS` / `REJECT`）
- **用到 JQuick 能力点**：危险品黑名单匹配、分阶段条件判断、重量上限校验。
- **规则索引**：`case08DangerousCargoAdmit` ↔ `Group01Test.case08DangerousCargoAdmit`。

### 【医疗】｜处方用药禁忌校验

- **业务目标**：开具处方前校验用药禁忌，患者孕期、对该药物过敏或年龄不满 1 周岁时禁止使用。
- **输入**：`patientAge`（int，患者年龄，岁）、`pregnant`（boolean，是否孕期）、`allergyDrug`（String，过敏药物名）、`drugName`（String，拟用药物名）
- **输出**：`result`（String，枚举 `PASS` / `REJECT`）
- **用到 JQuick 能力点**：字符串相等匹配（过敏药物比对）、多条件「或」组合、低龄阈值保护。
- **规则索引**：`case09DrugContraindicationAdmit` ↔ `Group01Test.case09DrugContraindicationAdmit`。

### 【能源】｜居民分布式光伏并网材料准入

- **业务目标**：居民光伏并网受理前校验接入电压不超过 380V、安规认证有效、申报材料齐全。
- **输入**：`voltageLevel`（int，接入电压 V）、`safetyCertValid`（boolean，安规认证是否有效）、`materialComplete`（boolean，材料是否齐全）
- **输出**：`result`（String，枚举 `PASS` / `REJECT`）
- **用到 JQuick 能力点**：数值上限与布尔条件联合「与」判定、多要素合规校验。
- **规则索引**：`case10GridConnectionAdmit` ↔ `Group01Test.case10GridConnectionAdmit`。

---

# 组2｜指标加权评分 & 等级评定（案例 11–20）

**本组能力简介**：对多个指标按可配置权重加权求和，输出综合分数并映射为等级；内部数值运算支持 `double` 与 BigDecimal 高精度运算，默认保留两位小数（可通过配置调整精度）。适用于信用评分、服务评级、绩效考核等需要量化排序的场景，权重与等级阈值均可随业务策略调整。

本组输出统一为复合结果：`score`（double，综合得分 0–100）、`level`（String，等级枚举）。

---

### 【金融】｜个人信用综合评分

- **业务目标**：基于还款历史、额度使用率、信用历史、信用类型组合、新增信用五项指标计算个人信用分并定信用等级。
- **输入**：`paymentHistory`（int）、`utilizationScore`（int）、`historyScore`（int）、`mixScore`（int）、`newCreditScore`（int，均为 0–100）
- **输出**：`score`（double）；`level`（String，`AAA`/`AA`/`A`/`B`/`C`，阈值 90/80/70/60）
- **用到 JQuick 能力点**：五指标加权求和（权重 35/30/15/10/10）、分段等级映射、整型提升为浮点运算。
- **规则索引**：`case11PersonalCreditScore` ↔ `Group02Test.case11PersonalCreditScore`。

### 【保险】｜车险投保风险评分

- **业务目标**：综合车主年龄、历史理赔次数、车龄、地区风险评估车险风险等级，支撑差异化定价。
- **输入**：`ageScore`（int，年龄得分）、`claimCount`（int，历史理赔次数）、`carAgeYears`（int，车龄）、`regionRiskScore`（int，地区风险分）
- **输出**：`score`（double）；`level`（String，`LOW`/`MEDIUM`/`HIGH`，阈值 80/60）
- **用到 JQuick 能力点**：原始值经扣分公式换算为指标分（含下限归零保护）、四指标加权（30/30/20/20）、风险等级映射。
- **规则索引**：`case12AutoInsuranceRiskScore` ↔ `Group02Test.case12AutoInsuranceRiskScore`。

### 【电商】｜店铺服务质量评分

- **业务目标**：按物流速度、服务态度、商品品质、售后处理对店铺服务进行评分分级，用于流量与报名资格。
- **输入**：`logisticsSpeed`（int）、`serviceAttitude`（int）、`productQuality`（int）、`afterSaleScore`（int）
- **输出**：`score`（double）；`level`（String，`EXCELLENT`/`GOOD`/`NORMAL`/`POOR`，阈值 90/75/60）
- **用到 JQuick 能力点**：四指标加权（25/30/25/20）、四档等级映射。
- **规则索引**：`case13ShopServiceScore` ↔ `Group02Test.case13ShopServiceScore`。

### 【制造】｜供应商综合评分

- **业务目标**：从质量、交期、价格、服务四个维度对在册供应商打分定级，作为份额分配依据。
- **输入**：`qualityScore`（int）、`deliveryScore`（int）、`priceScore`（int）、`serviceScore`（int）
- **输出**：`score`（double）；`level`（String，`A`/`B`/`C`/`D`，阈值 90/80/70）
- **用到 JQuick 能力点**：四指标加权（40/25/20/15）、等级映射。
- **规则索引**：`case14SupplierScore` ↔ `Group02Test.case14SupplierScore`。

### 【供应链】｜承运商服务评分

- **业务目标**：按准时率、货损率、运输成本、网点覆盖对承运商评分定级，支撑线路招标。
- **输入**：`onTimeScore`（int）、`damageRateScore`（int，货损控制得分）、`costScore`（int）、`coverageScore`（int）
- **输出**：`score`（double）；`level`（String，`A`/`B`/`C`/`D`，阈值 90/80/70）
- **用到 JQuick 能力点**：四指标加权（35/25/20/20）、等级映射。
- **规则索引**：`case15CarrierScore` ↔ `Group02Test.case15CarrierScore`。

### 【政务】｜政务服务满意度评定

- **业务目标**：办事群众从效率、态度、透明度、便利性四方面评价政务服务，形成满意度等级。
- **输入**：`efficiencyScore`（int）、`attitudeScore`（int）、`transparencyScore`（int）、`convenienceScore`（int）
- **输出**：`score`（double）；`level`（String，`VERY_SATISFIED`/`SATISFIED`/`BASIC`/`DISSATISFIED`，阈值 90/75/60）
- **用到 JQuick 能力点**：四指标加权（30/25/25/20）、语义化等级映射。
- **规则索引**：`case16GovernmentSatisfactionScore` ↔ `Group02Test.case16GovernmentSatisfactionScore`。

### 【人力】｜候选人面试综合评分

- **业务目标**：面试官从专业能力、学习潜力、沟通能力、文化匹配四维度对候选人评分，输出录用建议等级。
- **输入**：`professionalScore`（int）、`learningScore`（int）、`communicationScore`（int）、`cultureFitScore`（int）
- **输出**：`score`（double）；`level`（String，`STRONG_HIRE`/`HIRE`/`HOLD`/`NO_HIRE`，阈值 85/75/60）
- **用到 JQuick 能力点**：四指标加权（40/25/20/15）、录用建议等级映射。
- **规则索引**：`case17CandidateInterviewScore` ↔ `Group02Test.case17CandidateInterviewScore`。

### 【物流】｜快递网点服务评分

- **业务目标**：按时效、快件完好、服务质量、网点密度对末端网点评分定级，用于考核与补贴。
- **输入**：`timelyDelivery`（int）、`packageIntegrity`（int）、`serviceQuality`（int）、`coverageDensity`（int）
- **输出**：`score`（double）；`level`（String，`A`/`B`/`C`/`D`，阈值 90/80/70）
- **用到 JQuick 能力点**：四指标加权（30/25/25/20）、等级映射。
- **规则索引**：`case18OutletScore` ↔ `Group02Test.case18OutletScore`。

### 【医疗】｜医院科室绩效考核

- **业务目标**：从医疗质量、患者满意度、运行效率、科研产出四方面考核科室并定级。
- **输入**：`medicalQuality`（int）、`patientSatisfaction`（int）、`efficiencyScore`（int）、`researchScore`（int）
- **输出**：`score`（double）；`level`（String，`EXCELLENT`/`QUALIFIED`/`BASIC`/`UNQUALIFIED`，阈值 85/70/60）
- **用到 JQuick 能力点**：四指标加权（35/25/20/20）、等级映射。
- **规则索引**：`case19DepartmentScore` ↔ `Group02Test.case19DepartmentScore`。

### 【能源】｜用电客户信用评分

- **业务目标**：按缴费及时性、合规用电、负荷稳定、安全记录对用电客户进行信用评分定级。
- **输入**：`paymentTimeliness`（int）、`complianceScore`（int）、`stabilityScore`（int）、`safetyScore`（int）
- **输出**：`score`（double）；`level`（String，`A`/`B`/`C`/`D`，阈值 90/75/60）
- **用到 JQuick 能力点**：四指标加权（40/25/20/15）、等级映射。
- **规则索引**：`case20PowerCustomerCreditScore` ↔ `Group02Test.case20PowerCustomerCreditScore`。

---

# 组3｜分段公式、阶梯计算（案例 21–30）

**本组能力简介**：实现区间分段函数，不同区间套用不同计算公式，支持超额累进（仅对超出区间的部分按高档计算）与全额累进两种口径。适用于阶梯费率、阶梯扣费、阶梯补贴、累进计税等场景。分段界点与各段公式均在 XML 中维护，费率政策调整时修改规则即可。

本组输出为计算结果（金额 / 天数 / 比例），返回类型在各案例中单独说明。

---

### 【金融】｜个人综合所得年度个税计算

- **业务目标**：按七级超额累进税率计算年度应纳税额，公式为「应纳税所得额 × 适用税率 − 速算扣除数」。
- **输入**：`taxableIncome`（double，年度应纳税所得额，元）
- **输出**：`tax`（double，应纳税额；税率 3/10/20/25/30/35/45%，速算扣除数 0/2520/16920/31920/52920/85920/181920，界点 36000/144000/300000/420000/660000/960000）
- **用到 JQuick 能力点**：七区间分段函数、速算扣除数法实现超额累进、多档级联判断。
- **规则索引**：`case21IncomeTax` ↔ `Group03Test.case21IncomeTax`。

### 【保险】｜大额医疗费用分段报销

- **业务目标**：对大额医疗费用按金额段适用递增报销比例，费用越高报销比例越高。
- **输入**：`medicalExpense`（double，医疗费用总额）
- **输出**：`reimburse`（double，报销金额；比例 50/60/70/80%，界点 1 万/5 万/20 万）
- **用到 JQuick 能力点**：四区间全额累进分段公式、比例计算。
- **规则索引**：`case22MedicalReimburse` ↔ `Group03Test.case22MedicalReimburse`。

### 【电商】｜阶梯运费计算

- **业务目标**：快递运费按重量分段，首重 1kg 收 8 元，续重单价随重量段递增（2/3/4 元/kg）。
- **输入**：`weight`（double，包裹重量 kg）
- **输出**：`fee`（double，运费；段界 1/5/20kg，前段基数 8/16/61 元）
- **用到 JQuick 能力点**：分段函数、首重 + 续重累计计算、基数 + 超出量公式。
- **规则索引**：`case23TieredFreight` ↔ `Group03Test.case23TieredFreight`。

### 【制造】｜工厂分时电量阶梯计费

- **业务目标**：工厂月度电费按用电量分四段累计计费，单价随用量上升（0.8/0.9/1.1/1.3 元/kWh）。
- **输入**：`kwh`（double，月度用电量）
- **输出**：`fee`（double，电费；段界 1000/3000/5000kWh，前段基数 800/2600/4800 元）
- **用到 JQuick 能力点**：四档超额累进分段、基数累计法。
- **规则索引**：`case24TieredElectricityFee` ↔ `Group03Test.case24TieredElectricityFee`。

### 【供应链】｜阶梯采购量折扣计价

- **业务目标**：按采购数量适用阶梯折扣率，批量越大折扣越深，输出成交总金额。
- **输入**：`quantity`（int，采购件数）、`listUnitPrice`（double，目录单价）
- **输出**：`totalAmount`（double，成交总额；折扣 0/5/8/12%，门槛 100/500/1000 件）
- **用到 JQuick 能力点**：数量段折扣选择、整型数量提升参与金额运算、折后总价公式。
- **规则索引**：`case25TieredPurchaseAmount` ↔ `Group03Test.case25TieredPurchaseAmount`。

### 【政务】｜灵活就业社保缴费阶梯补贴

- **业务目标**：对灵活就业人员按连续参保月数分档发放社保补贴。
- **输入**：`contributionMonths`（int，连续参保月数）
- **输出**：`subsidy`（int，补贴金额 0/1200/2400/3600 元，门槛 13/37/60 月）
- **用到 JQuick 能力点**：三档阶梯补贴、整数分段映射。
- **规则索引**：`case26TieredSocialSubsidy` ↔ `Group03Test.case26TieredSocialSubsidy`。

### 【人力】｜工龄阶梯年假核定

- **业务目标**：按累计工龄核定法定年假天数：满 1 年 5 天、满 10 年 10 天、满 20 年 15 天。
- **输入**：`workYears`（int，累计工作年限）
- **输出**：`days`（int，年假天数 5/10/15）
- **用到 JQuick 能力点**：阶梯分段、整数结果返回、默认档 + 级联覆盖。
- **规则索引**：`case27TieredAnnualLeave` ↔ `Group03Test.case27TieredAnnualLeave`。

### 【物流】｜阶梯仓储保管费

- **业务目标**：货物在仓保管按天数分段计价，存放越久日均单价越低（2.0/1.5/1.0/0.8 元/天），按段累计。
- **输入**：`storageDays`（int，保管天数）
- **输出**：`fee`（double，仓储费；段界 7/30/90 天，前段基数 14/48.5/108.5 元）
- **用到 JQuick 能力点**：四档超额累进、整型提升为浮点保证精度、基数累计法。
- **规则索引**：`case28TieredStorageFee` ↔ `Group03Test.case28TieredStorageFee`。

### 【医疗】｜门诊费用起付线分段报销

- **业务目标**：门诊报销设 800 元起付线，超出部分按费用段递增比例报销（40/50/60%）。
- **输入**：`expense`（double，门诊总费用）
- **输出**：`reimburse`（double，报销金额；段界 800/3000/10000 元，前段基数 0/880/4380 元）
- **用到 JQuick 能力点**：起付线（免赔额）建模、超额累进分段、基数 + 超出量公式。
- **规则索引**：`case29OutpatientReimburse` ↔ `Group03Test.case29OutpatientReimburse`。

### 【能源】｜居民阶梯燃气费

- **业务目标**：居民燃气按用气量分三档累计计费，超基数部分单价递增（2.5/3.0/3.8 元/方）。
- **输入**：`cubicMeters`（double，月度用气量，立方米）
- **输出**：`fee`（double，燃气费；档界 300/600 方，基数 750/1650 元）
- **用到 JQuick 能力点**：三档超额累进分段、基数累计法。
- **规则索引**：`case30TieredGasFee` ↔ `Group03Test.case30TieredGasFee`。

---

# 组4｜动态优惠、组合规则、多规则叠加（案例 31–38）

**本组能力简介**：多条规则按业务形态组合执行，支持规则之间设置互斥关系（命中其一则另一条不生效，按金额择优）或允许叠加（优惠累加），并可对叠加结果设置封顶比例。适用于营销活动、权益、折扣等多规则并存的场景。规则组合策略与封顶阈值在 XML 中表达，运营调整活动玩法无需改动应用代码。

本组输出统一为复合结果：`finalAmount`（double，最终应付金额）、`totalDiscount`（double，优惠总额）、`applied`（String，命中规则编码，多条以竖线 `|` 拼接，无命中为 `NONE`）。

> 工程提示：引擎对复合结果按返回对象的文本形式进行回传转换，因此多值字段使用竖线而非逗号拼接，避免与结果条目的分隔符冲突。

---

### 【金融】｜信用卡权益组合

- **业务目标**：新客礼遇（立减 20 元）优先级最高且与其他权益互斥；非新客时，餐饮 5% 与周末 2% 两项权益允许叠加。
- **输入**：`amount`（double，交易金额）、`isDining`（boolean）、`isWeekend`（boolean）、`isNewCustomer`（boolean）
- **输出**：`finalAmount`、`totalDiscount`、`applied`（`WELCOME` / `DINING|WEEKEND` / `NONE`）
- **用到 JQuick 能力点**：优先级互斥分支、多规则叠加、命中标记动态拼接。
- **规则索引**：`case31CreditCardBenefits` ↔ `Group04Test.case31CreditCardBenefits`。

### 【保险】｜续保优惠叠加与封顶

- **业务目标**：续保客户无理赔享 10%、持有 2 单及以上多保单享 8%、投保满 5 年忠诚客户享 7%，三项可叠加，总优惠封顶 30%。
- **输入**：`premium`（double，标准保费）、`noClaim`（boolean）、`policyCount`（int，保单数）、`loyaltyYears`（int，连续投保年数）
- **输出**：`finalAmount`、`totalDiscount`、`applied`（如 `NO_CLAIM|MULTI_POLICY|LOYALTY` / `NONE`）
- **用到 JQuick 能力点**：三规则叠加、比例累加与封顶截断、门槛条件（单数 / 年限）判定。
- **规则索引**：`case32RenewalDiscount` ↔ `Group04Test.case32RenewalDiscount`。

### 【电商】｜券、满减与会员折扣组合

- **业务目标**：满 200 减 30 券与满 500 减 80 满额立减互斥、按优惠金额择优；会员 95 折允许与择优结果叠加。
- **输入**：`amount`（double，订单金额）、`hasCoupon`（boolean）、`isMember`（boolean）、`hasFullReduction`（boolean）
- **输出**：`finalAmount`、`totalDiscount`、`applied`（`MEMBER|FULL_REDUCTION` / `COUPON` / `NONE`）
- **用到 JQuick 能力点**：互斥规则按金额择优、会员规则叠加、阶梯门槛（200/500）校验。
- **规则索引**：`case33CouponAndMemberDiscount` ↔ `Group04Test.case33CouponAndMemberDiscount`。

### 【制造】｜设备采购组合优惠

- **业务目标**：批量采购返利（标价 5%）与以旧换新补贴（固定 5000 元）互斥择优；预付货款 3% 优惠允许叠加。
- **输入**：`listPrice`（double，设备标价）、`earlyPayment`（boolean）、`bulkPurchase`（boolean）、`tradeIn`（boolean）
- **输出**：`finalAmount`、`totalDiscount`、`applied`（`EARLY_PAYMENT|BULK` / `EARLY_PAYMENT|TRADE_IN` / `NONE`）
- **用到 JQuick 能力点**：比例折扣与固定额补贴跨口径比较择优、规则叠加。
- **规则索引**：`case34EquipmentPurchaseDiscount` ↔ `Group04Test.case34EquipmentPurchaseDiscount`。

### 【供应链】｜长期、批量、淡季三重优惠

- **业务目标**：长期合同 4%、批量订单（满 10 万元）3%、淡季下单 2% 三项可叠加，总折扣封顶 8%。
- **输入**：`amount`（double，订单金额）、`longTerm`（boolean）、`bulkEligible`（boolean）、`offSeason`（boolean）
- **输出**：`finalAmount`、`totalDiscount`、`applied`（`LONG_TERM|BULK|OFF_SEASON` / `NONE`）
- **用到 JQuick 能力点**：三规则叠加、金额门槛校验、封顶截断。
- **规则索引**：`case35SupplyChainDiscount` ↔ `Group04Test.case35SupplyChainDiscount`。

### 【物流】｜寄件优惠组合

- **业务目标**：新客首 5 件免费与单量 10% 折扣（满 50 件触发）互斥择优；错峰寄件 5% 优惠允许叠加。
- **输入**：`parcels`（int，件数）、`unitPrice`（double，单件价格）、`newCustomer`（boolean）、`offPeak`（boolean）
- **输出**：`finalAmount`、`totalDiscount`、`applied`（`OFF_PEAK|VOLUME` / `NEW_CUSTOMER` / `NONE`）
- **用到 JQuick 能力点**：免费件数（封顶 5 件）与比例折扣择优、规则叠加、件数门槛。
- **规则索引**：`case36ParcelDiscount` ↔ `Group04Test.case36ParcelDiscount`。

### 【医疗】｜体检套餐优惠组合

- **业务目标**：早鸟预约 9 折与团体预约（满 10 人）85 折互斥择优；加项代金券 200 元允许叠加。
- **输入**：`packagePrice`（double，套餐价格）、`peopleCount`（int，预约人数）、`earlyBird`（boolean）、`hasAddonVoucher`（boolean）
- **输出**：`finalAmount`、`totalDiscount`、`applied`（`ADDON_VOUCHER|GROUP_BOOKING` / `EARLY_BIRD` / `NONE`）
- **用到 JQuick 能力点**：比例折扣互斥择优、固定额代金券叠加、人数门槛。
- **规则索引**：`case37CheckupDiscount` ↔ `Group04Test.case37CheckupDiscount`。

### 【能源】｜充电站复合优惠

- **业务目标**：谷电时段按充电量给予每度 0.3 元减免；会员 92 折与 5 元场站券互斥择优，且可与谷电减免叠加。
- **输入**：`energyKwh`（double，充电量）、`pricePerKwh`（double，单价）、`valleyPeriod`（boolean）、`isMember`（boolean）、`hasStationCoupon`（boolean）
- **输出**：`finalAmount`、`totalDiscount`、`applied`（`VALLEY_PERIOD|STATION_COUPON` / `MEMBER` / `NONE`）
- **用到 JQuick 能力点**：按量减免 + 比例折扣 + 固定券三种形态组合、会员与券互斥择优、跨规则叠加。
- **规则索引**：`case38ChargingDiscount` ↔ `Group04Test.case38ChargingDiscount`。

---

# 组5｜路由选择、分支编排、工单路由（案例 39–44）

**本组能力简介**：基于业务数据动态选择处理节点、策略模板或审批通道，实现工单自动分派。引擎只负责"依据数据计算目标"，不承担节点之间的流程推进与状态持久化。适用于审批分流、理赔分派、热线派单、分诊分级等需要动态选路的场景。

本组输出为路由目标编码；案例 42 额外返回节点编排明细。

---

### 【金融】｜贷款审批通道路由

- **业务目标**：根据信用分、负债比例、贷款金额及黑名单记录，将贷款申请路由至自动通过、人工复核、专项审批委员会或拒绝通道。
- **输入**：`creditScore`（int）、`debtRatio`（double，负债比例）、`loanAmount`（double）、`blackRecord`（boolean）
- **输出**：`route`（String，`AUTO_APPROVE` / `MANUAL_REVIEW` / `SPECIAL_COMMITTEE` / `REJECT`）
- **用到 JQuick 能力点**：多条件优先级级联（黑名单优先、优质自动、低分红线）、阈值组合路由。
- **规则索引**：`case39LoanApprovalRoute` ↔ `Group05Test.case39LoanApprovalRoute`。

### 【保险】｜理赔工单分级路由

- **业务目标**：按理赔金额、是否有人伤、是否疑似欺诈，将理赔工单分派至快赔通道、普通专员、高级核赔或反欺诈调查。
- **输入**：`claimAmount`（double）、`injury`（boolean）、`fraudFlag`（boolean）
- **输出**：`route`（String，`FAST_TRACK` / `SPECIALIST` / `SENIOR_ADJUSTER` / `FRAUD_INVESTIGATION`）
- **用到 JQuick 能力点**：金额分段 + 人伤标记 + 欺诈优先的组合路由。
- **规则索引**：`case40ClaimRoute` ↔ `Group05Test.case40ClaimRoute`。

### 【政务】｜12345 热线工单分派

- **业务目标**：紧急工单（紧急度 ≥ 4）优先派值班指挥中心；其余按诉求类别分派环保、城管、交管等部门，无法识别的入综合窗口。
- **输入**：`category`（String，诉求类别 `NOISE`/`SANITATION`/`TRAFFIC`/`OTHER`）、`urgency`（int，紧急度 1–5）
- **输出**：`route`（String，`EMERGENCY_DISPATCH` / `ENVIRONMENT_BUREAU` / `CITY_MANAGEMENT` / `TRAFFIC_POLICE` / `GENERAL_OFFICE`）
- **用到 JQuick 能力点**：紧急优先级前置、类别枚举匹配、默认兜底分支。
- **规则索引**：`case41HotlineRoute` ↔ `Group05Test.case41HotlineRoute`。

### 【人力】｜入职手续节点编排

- **业务目标**：根据岗位类型、是否需领用设备、是否远程入职，动态确定办理节点清单与线上 / 现场办理模式。
- **输入**：`positionType`（String，`MANAGER`/`REGULAR`/`INTERN` 等）、`needEquipment`（boolean）、`remote`（boolean）
- **输出**：`mode`（String，`REMOTE` / `ONSITE`）；`nodes`（String，节点编码竖线拼接，如 `HR|IT|ADMIN|EXECUTIVE_OFFICE|REMOTE_SETUP`）
- **用到 JQuick 能力点**：节点按条件动态累加、复合结果返回、岗位差异化编排。
- **规则索引**：`case42OnboardingRoute` ↔ `Group05Test.case42OnboardingRoute`。

### 【医疗】｜急诊预检分诊路由

- **业务目标**：依据体温、意识水平、是否大出血、呼吸频率，将急诊患者快速分派至红区（抢救）、黄区（优先）或绿区（普通）。
- **输入**：`temperature`（double，体温 ℃）、`consciousnessLevel`（int，意识等级 1 清醒 / 2 反应迟钝 / 3 无反应）、`severeBleeding`（boolean）、`respiratoryRate`（int，次/分）
- **输出**：`route`（String，`RED_ZONE` / `YELLOW_ZONE` / `GREEN_ZONE`）
- **用到 JQuick 能力点**：多生命体征「或」组合分级、危急指标优先、阈值路由。
- **规则索引**：`case43EmergencyTriageRoute` ↔ `Group05Test.case43EmergencyTriageRoute`。

### 【能源】｜光伏并网申请路由

- **业务目标**：按装机容量、屋顶安全状况、材料齐全情况，将并网申请路由至补材料指引、结构审计、快通道、标准勘察或专项评审。
- **输入**：`capacityKw`（double，装机容量 kW）、`rooftopSafe`（boolean）、`materialsComplete`（boolean）
- **输出**：`route`（String，`COUNTER_GUIDE` / `STRUCTURAL_AUDIT` / `FAST_TRACK` / `STANDARD_SURVEY` / `SPECIAL_REVIEW`）
- **用到 JQuick 能力点**：材料 / 安全前置闸门 + 容量分段的多级路由。
- **规则索引**：`case44GridApplyRoute` ↔ `Group05Test.case44GridApplyRoute`。

---

# 组6｜综合复杂决策（案例 45–50）

**本组能力简介**：在同一条规则中混合使用条件闸门、加权打分、分段公式与路由选择，贴近真实生产中的复合决策。典型决策链路为：**先做硬性资质闸门 → 再做量化加权评分 → 按分段公式确定费率 / 补贴 / 薪资 → 最后路由到对应处理通道**。本组同时用于展示引擎的适用边界：引擎完成一次请求内的纯计算决策，数据在调用前由宿主应用准备，决策结果返回后由宿主应用落库、发消息、推进流程。

本组输出为复合结果，各案例字段单独说明，准入失败时统一返回 `admit = REJECT`，策略字段返回 `NONE`。

---

### 【电商】｜大促商品报名综合决策

- **业务目标**：对报名大促的商品，先以店铺合规与黑名单做准入闸门；再按服务、价格、库存三项加权评分；按分数确定佣金费率（分段）与活动分级（核心场 / 普通场 / 候补）。
- **输入**：`serviceScore`（int）、`compliant`（boolean，店铺是否合规）、`priceScore`（int，价格力分）、`inventoryScore`（int，库存分）、`blackShop`（boolean）
- **输出**：`admit`（String，`PASS`/`REJECT`）、`score`（double，权重 40/35/25）、`tier`（String，`S`/`A`/`B`/`NONE`）、`commissionRate`（double，0.02/0.03/0.05/1.0）、`route`（String，`CORE_ACTIVITY`/`NORMAL_ACTIVITY`/`WAITLIST`/`REJECT_QUEUE`）
- **用到 JQuick 能力点**：准入闸门 + 加权评分 + 分段费率 + 分级路由四能力串联，单请求内一次完成复合决策。
- **规则索引**：`case45PromotionDecision` ↔ `Group06Test.case45PromotionDecision`。

### 【制造】｜供应商年度综合决策

- **业务目标**：以 ISO 资质与质量底线为准入闸门；按质量、交期、价格、服务四维加权评分；按分数确定年度返利率（分段）与合作策略（战略 / 优选 / 标准 / 试用）。
- **输入**：`qualityScore`（int）、`deliveryScore`（int）、`priceScore`（int）、`serviceScore`（int）、`isoCert`（boolean）
- **输出**：`admit`、`score`（double，权重 40/25/20/15）、`rebate`（double，0.03/0.02/0.01/0）、`strategy`（String，`STRATEGIC`/`PREFERRED`/`STANDARD`/`TRIAL`/`NONE`）
- **用到 JQuick 能力点**：资质闸门、四维加权、分段返利、策略映射的混合编排。
- **规则索引**：`case46SupplierDecision` ↔ `Group06Test.case46SupplierDecision`。

### 【供应链】｜承运商准入与定价综合决策

- **业务目标**：以准入资质为闸门；按准时、安全、成本、覆盖四维加权评分；按分数确定结算价调整幅度（分段下浮）与线路使用策略。
- **输入**：`onTimeScore`（int）、`safetyScore`（int）、`costScore`（int）、`coverageScore`（int）、`qualified`（boolean）
- **输出**：`admit`、`score`（double，权重 35/30/20/15）、`priceAdjust`（double，−0.03/−0.02/−0.01/0）、`strategy`（String，`CORE_LINE`/`STANDARD`/`BACKUP`/`NONE`）
- **用到 JQuick 能力点**：资质闸门、加权评分、负向分段（价格下浮）、线路策略路由。
- **规则索引**：`case47CarrierDecision` ↔ `Group06Test.case47CarrierDecision`。

### 【物流】｜大客户合作综合决策

- **业务目标**：以合同签署与逾期率红线为准入闸门；按信用、单量、投诉、稳定性四维加权评分；按分数确定阶梯折扣与服务包等级。
- **输入**：`creditScore`（int）、`volumeScore`（int）、`complaintScore`（int，投诉控制得分，越高越好）、`stabilityScore`（int）、`contractSigned`（boolean）、`overdueRate`（double，历史逾期比例）
- **输出**：`admit`、`score`（double，权重 40/30/20/10）、`discount`（double，0.08/0.05/0.03/0）、`servicePack`（String，`PLATINUM`/`GOLD`/`SILVER`/`STANDARD`/`NONE`）
- **用到 JQuick 能力点**：双要素闸门（合同 + 逾期红线）、加权评分、阶梯折扣、服务包映射。
- **规则索引**：`case48KeyAccountDecision` ↔ `Group06Test.case48KeyAccountDecision`。

### 【政务】｜企业扶持资格综合决策

- **业务目标**：以本地注册经营为准入闸门；按创新能力、纳税贡献、就业带动三维加权评分；按分数确定补贴比例（分段）与审批通道（自动 / 区级 / 市级）。
- **输入**：`innovationScore`（int）、`taxScore`（int）、`employmentScore`（int）、`localEntity`（boolean）
- **输出**：`admit`、`score`（double，权重 40/30/30）、`subsidyRate`（double，0.30/0.20/0.10/0）、`approvalRoute`（String，`AUTO_APPROVAL`/`DISTRICT_APPROVAL`/`CITY_APPROVAL`/`NONE`）
- **用到 JQuick 能力点**：属地闸门、三维加权、分段补贴比例、审批通道路由。
- **规则索引**：`case49SupportDecision` ↔ `Group06Test.case49SupportDecision`。

### 【人力】｜核心岗位录用综合决策

- **业务目标**：以背调结果与面试轮次为准入闸门；按专业能力、发展潜力、文化匹配三维加权评分；将期望薪资对标薪资带宽分段（带宽内 80%/100%/120%）；按分数与薪资带确定录用通道。
- **输入**：`professionalScore`（int）、`potentialScore`（int）、`cultureScore`（int）、`expectedSalary`（int，期望薪资）、`bandMax`（int，岗位薪资带宽上限）、`referencePass`（boolean，背调是否通过）、`roundsPassed`（int，通过面试轮数）
- **输出**：`admit`、`score`（double，权重 45/35/20）、`salaryBand`（String，`BAND1`/`BAND2`/`BAND3`/`OUT_OF_BAND`/`NONE`）、`route`（String，`FAST_OFFER`/`STANDARD_OFFER`/`HOLD_POOL`/`REJECT`）
- **用到 JQuick 能力点**：背调闸门、三维加权、薪资分段（带宽比例公式）、评分与薪资带联合路由——完整展示一次真实录用决策的全链路。
- **规则索引**：`case50OfferDecision` ↔ `Group06Test.case50OfferDecision`。

---

# JQuick-Java 能力总览 & 适用边界总结

## 一、能力清单总览

以下能力点在 50 个案例中均有实际落地：

| 能力域 | 具体能力 | 对应分组 |
| --- | --- | --- |
| 规则承载方式 | XML 编写规则；定义 Java 接口、接口代理调用；规则与业务代码解耦 | 全部 |
| 条件判断 | 布尔比较（大于 / 小于 / 等于 / 区间）、多条件「与 / 或」组合、`if-else if-else` 分支 | 组1、组5、组6 |
| 准入校验 | 阈值准入、黑白名单过滤、一票否决、多要素合规闸门 | 组1、组6 |
| 数值计算 | 加减乘除四则运算、整型 / 浮点自动提升、高精度数值运算、结果保留位数可配置 | 组2、组3、组6 |
| 加权评分 | 多指标按可配置权重加权求和、综合得分输出 | 组2、组6 |
| 等级评定 | 分数到等级枚举的分段映射、语义化评级 | 组2、组6 |
| 分段 / 阶梯计算 | 区间分段函数、超额累进与全额累进、起付线 / 免赔额、基数累计法、速算扣除数法 | 组3、组6 |
| 规则组合 | 规则叠加、互斥择优（比例与固定额跨口径比较）、优先级前置、叠加封顶 | 组4 |
| 路由编排 | 动态选择处理通道 / 策略模板、工单自动分派、节点清单动态编排、分诊分级 | 组5、组6 |
| 复合决策 | 闸门 → 评分 → 分段费率 → 路由的多能力串联，单请求内输出结构化决策结果 | 组6 |
| Java 互操作 | 脚本内构造 Java 对象（如 `HashMap`）、调用实例方法与静态方法、复用宿主工程工具类 | 组2–6 |
| 运维与安全 | 规则热加载（调整规则无需重启服务）、脚本调用黑白名单安全管控 | 全部 |
| 开发体验 | 配套 IDEA 插件：语法高亮、实时诊断、自动补全 | 全部 |

## 二、典型适合场景

JQuick-Java 的定位是**嵌入宿主应用的轻量级决策计算层**，以下场景能够充分发挥其价值：

1. **计算类**：费用、利息、补贴、佣金、税额等需要按公式精确计算的逻辑。
2. **条件判断类**：业务校验、合规检查、资格核定等布尔决策。
3. **评分评级类**：信用分、服务分、绩效分、风险评级等多指标量化场景。
4. **准入校验类**：授信准入、报名准入、供应商准入、黑白名单过滤。
5. **动态公式类**：费率、价格、折扣等频繁调整、需要运营或业务侧自主维护的公式。
6. **规则路由类**：审批分流、工单分派、策略模板选择、分诊分级。

这些场景的共同特征是：**输入数据明确、决策过程为纯内存计算、需要频繁调整且调整后希望快速生效**。将此类逻辑从 Java 代码迁移至 XML 规则，可显著降低硬编码带来的发版成本与规则分散风险。

## 三、明确不适合的场景（适用边界）

为保证规则可维护、执行可预期，以下工作**不应放在 JQuick 脚本内完成**：

1. **数据库查询**：脚本内不直接访问数据库、不做数据存取；决策所需数据由宿主应用在调用前准备好后作为入参传入。
2. **远程 HTTP / RPC 调用**：脚本内不发起网络请求、不调用外部服务，避免网络不确定性与故障传导。
3. **BPMN 式流程编排**：脚本不负责跨节点、跨时段的流程推进、回退、会签与状态机；它只在单次调用内输出"该走哪条路"，流程的落地与推进由宿主应用或专用流程引擎承担。
4. **长事务与批量处理**：脚本不持有事务、不执行大批量数据加工；脚本应在毫秒级完成并返回。
5. **独立服务部署**：JQuick-Java 以依赖（jar）形式嵌入业务应用，本身不是独立部署的规则中心，不对外提供独立的服务接口与管理控制台。

## 四、与同类概念的区分

JQuick-Java 是一款独立设计的轻量级规则脚本引擎，使用自有 XML 规则格式与脚本语法。它**不是 Drools、QLExpress 或 Easy Rules**，不使用也不兼容上述产品的规则文件与语法。选型与使用时应以本项目官方文档（<https://www.jquick.org/jquick-java>）为准。

## 五、使用建议

1. 规则按业务域分文件维护，单条规则保持单一职责，复杂决策通过组6所示的"闸门 → 评分 → 分段 → 路由"链路在一条规则内清晰分段。
2. 阈值、权重、费率、封顶等易变要素一律写在规则中，借助热加载支持灰度调整；调整后通过配套单元测试固化预期。
3. 脚本仅做决策计算；落库、消息通知、流程推进等副作用统一放在宿主应用侧，依据规则返回结果执行。
4. 通过调用黑白名单收敛脚本可访问的 Java 能力，最小授权，确保规则运行安全。
