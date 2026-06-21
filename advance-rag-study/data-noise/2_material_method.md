## 材料与方法 11～12 cite

> **研究区域**

江汉平原（29°～32°N，111°～114°E）位于中国湖北省中南部，==总面积约4.6万平方千米==。该区地势低平，属典型的亚热带季风气候，年均气温15℃～17℃，年均降水量1000～1300 mm。区域内河网密布、湖泊众多，不仅是长江中下游重要的湿地生态水网，也是中国传统的国家级商品粮基地。

研究区包含19个县级行政单元，常住人口超千万。进入21世纪以来，受武汉都市圈扩张与区域工业化的强烈驱动，江汉平原经历了深刻的非农化转型，建设用地急剧扩张。这种高强度的人类活动导致自然湿地与传统农田的空间受到强烈挤压，使该区域成为探究气候波动与人类活动双重胁迫下植被演变机制的理想天然实验室。

![image-20260323144128668](/Users/caicai/Library/Application Support/typora-user-images/image-20260323144128668.png)



> Study Area

The Jianghan Plain (29°–32°N, 111°–114°E), covering approximately 46,000 km² in south-central Hubei Province, China, is characterized by low-lying alluvial terrain. It features a typical subtropical monsoon climate with a mean annual temperature of 15–17°C and annual precipitation ranging from 1,000 to 1,300 mm. Characterized by a dense river network and numerous lakes, the region constitutes a vital wetland ecological zone in the middle and lower reaches of the Yangtze River, as well as a traditional national commodity grain base.

Administratively comprising 19 county-level units with a resident population exceeding ten million, the region has historically been dominated by agriculture. However, since the early 21st century, driven by the rapid expansion of the Wuhan Metropolitan Area and regional industrialization, the plain has undergone a profound non-agricultural transformation, leading to an explosive expansion of construction land. This intense anthropogenic pressure has severely encroached upon natural wetlands and traditional croplands, making the region an ideal natural laboratory for investigating vegetation dynamics under the dual stresses of climate volatility and human activities.





> 数据来源

本研究使用的数据主要包括长时序 MODIS NDVI、气象栅格数据（气温和降水）以及土地利用覆盖数据。为保证多源数据在空间分析中的严格一致性，并聚焦于区域的宏观年代际趋势，所有栅格数据均在统一坐标系后重采样至 1000 m 空间分辨率。

在预处理方面，NDVI 数据首先采用最大值合成法（MVC）消除云层和气溶胶干扰。考虑到江汉平原农业物候期（如播种与收割）带来的短期剧烈波动，本研究进一步采用年均值合成法对数据进行平滑处理，以精准提取植被生态本底的宏观演变趋势。

![截屏2026-03-23 15.13.22](/Users/caicai/Desktop/截屏2026-03-23 15.13.22.png)



> Data Source

The datasets utilized in this study primarily comprise long-time-series MODIS NDVI, meteorological gridded data (temperature and precipitation), and land-use/land-cover data. To ensure strict spatial consistency across multi-source datasets and to focus on regional macro-scale decadal trends, all raster data were unified to a common coordinate system and resampled to a 1000 m spatial resolution.

Regarding preprocessing, the NDVI time-series was initially processed using the Maximum Value Composites (MVC) method to eliminate cloud and aerosol contamination. Given the severe short-term phenological fluctuations induced by agricultural cycles (e.g., sowing and harvesting) in the Jianghan Plain, an annual mean composite was further applied to smooth the data, thereby accurately extracting the macro-evolutionary trends of the regional ecological baseline.



> 研究方法

**植被指数分级法 (Vegetation Index Classification)** 

为准确刻画江汉平原植被覆盖的空间分布特征并追踪其演变轨迹，本研究采用分位数法（Quantile Method）对研究区NDVI数据进行等级划分。相较于传统的等距分类或经验阈值法，分位数法能够有效克服人为设定阈值带来的主观偏差，最大程度地保留数据的原始统计分布特征。本研究将植被覆盖客观划分为低覆盖、中低覆盖、中覆盖、中高覆盖和高覆盖五个等级，从而为后续的时空状态追踪与转移分析提供标准化的空间本底。==分类表格==

To accurately delineate the spatial distribution characteristics of vegetation cover in the Jianghan Plain and track its evolutionary trajectories, this study employed the Quantile Method to categorize the regional NDVI time-series data. Compared to traditional equal-interval classification or empirical threshold methods, the Quantile Method effectively mitigates the subjective bias introduced by artificial threshold settings, thereby maximally preserving the original statistical distribution characteristics of the datasets. Consequently, the regional vegetation cover was objectively classified into five distinct grades: low, medium-low, medium, medium-high, and high coverage. This approach establishes a robust and standardized spatial baseline for subsequent spatiotemporal state tracking and transition analysis.



**Theil-Sen Median趋势分析与Mann-Kendall检验 (Trend Analysis)** 

在像元尺度上，本研究采用Theil-Sen Median斜率估计结合Mann-Kendall非参数检验，量化2000—2020年NDVI的长时间序列演变趋势。Theil-Sen法通过计算时间序列中所有数据点对斜率的中位数来评估趋势大小，该方法不依赖于数据的正态分布假设，且对异常值和短期噪声具有极强的鲁棒性。随后，运用MK检验评估该趋势的统计显著性水平（设置置信度为 90%）。通过二者耦合，将研究区植被变化精准划分为显著上升、不显著上升、稳定、不显著下降和显著下降五类空间演变模式。==公式==，==分类表格==

To accurately delineate the spatial distribution characteristics of vegetation cover in the Jianghan Plain and track its evolutionary trajectories, this study employed the Quantile Method to categorize the regional NDVI time-series data. Compared to traditional equal-interval classification or empirical threshold methods, the Quantile Method effectively mitigates the subjective bias introduced by artificial threshold settings, thereby maximally preserving the original statistical distribution characteristics of the datasets. Consequently, the regional vegetation cover was objectively classified into five distinct grades: low, medium-low, medium, medium-high, and high coverage. This approach establishes a robust and standardized spatial baseline for subsequent spatiotemporal state tracking and transition analysis.



**变异系数分析 (Coefficient of Variation, CV)** 

为评估江汉平原植被覆盖在人类活动与气候双重扰动下的生态稳定性，本研究引入变异系数（CV）进行像元级波动特征测度。CV定义为时间序列标准差与其均值的比值，作为一种无量纲统计指标，它有效消除了不同区域植被基数（绝对量）差异带来的影响，能够真实反映生态系统的相对波动程度。CV值越低，表明植被覆盖年际变化越平稳，抗干扰能力强；CV值越高，则指示该区域受城镇扩张、农业轮作或水文剧烈波动等外部扰动强烈，生态系统表现出较高的脆弱性与易变性。==公式==，==分类表格==

To evaluate the ecological stability of vegetation cover in the Jianghan Plain under the dual disturbances of anthropogenic activities and climate variability, this study introduced the Coefficient of Variation (CV) to quantify pixel-level fluctuation characteristics. Defined as the ratio of the standard deviation of a time series to its mean, the CV serves as a dimensionless statistical metric. It effectively eliminates the biases introduced by differences in absolute vegetation baselines across heterogeneous regions, thereby accurately reflecting the relative volatility of the ecosystem. A lower CV value indicates smoother interannual variations in vegetation cover, implying stronger ecological resilience against disturbances. Conversely, a higher CV value suggests that the region is subjected to intense external perturbations—such as urban sprawl, agricultural crop rotation, or severe hydrological fluctuations—indicating that the local ecosystem exhibits high vulnerability and volatility.



**偏相关分析 (Partial Correlation Analysis)** 

植被生长通常受降水、气温等多种气候因子的协同驱动，且各气象要素之间往往存在较强的共线性。为精准解耦并量化单一气候因子对NDVI的独立驱动作用，本研究采用二阶偏相关分析模型。该方法能够在严格控制一个气候协变量（如气温）的统计影响下，计算NDVI与另一目标变量（如降水）的净相关系数，并辅以 $t$ 检验评估其显著性。这一方法有效排除了复杂气候因子间的相互干扰，从而揭示气候波动对区域植被演变的真实的、独立的贡献。 ==公式==，==分类表格==

Vegetation dynamics are typically driven synergistically by multiple climatic factors, such as precipitation and temperature, with strong multicollinearity frequently existing among these meteorological variables. To precisely decouple and quantify the independent driving effect of an individual climatic factor on NDVI, a second-order partial correlation analysis model was employed in this study. This method enables the calculation of the net correlation coefficient between NDVI and a target variable (e.g., precipitation) while strictly controlling for the statistical influence of a climatic covariate (e.g., temperature). The statistical significance of these correlations was subsequently evaluated using a $t$-test. This approach effectively isolates the mutual interference among complex climatic factors, thereby uncovering the genuine and independent contributions of climatic fluctuations to regional vegetation evolution.



**土地利用转移矩阵与植被响应量化 (Transition Matrix & NDVI Difference)** 

为深度剖析人类活动对植被覆盖的胁迫机制，本研究引入土地利用转移矩阵，并将其与NDVI空间差值分析进行创新性耦合。转移矩阵能够精准捕捉研究期内（2000—2010年及2010—2020年）各类土地利用类型（尤其是耕地向建设用地转化）的空间流向与转移规模。在此基础上，本研究定向提取发生地类转换像元的NDVI变化前后差值，从而直接、定量地核算出不同土地开发模式及城市化进程对区域植被绿度造成的生态影响。==公式==

To comprehensively dissect the coercive mechanisms of anthropogenic activities on vegetation cover, this study introduced a land-use transition matrix, innovatively coupling it with an NDVI spatial difference analysis. This transition matrix precisely captures the spatial trajectories and conversion magnitudes among various land-use types—particularly the conversion from cropland to construction land—across the two study periods (2000–2010 and 2010–2020). Building upon this framework, we specifically extracted the pre- and post-conversion NDVI differences for pixels that experienced land-cover changes. This targeted approach enables a direct and quantitative assessment of the ecological impacts induced by distinct land development paradigms and the urbanization process on regional vegetation greenness.





