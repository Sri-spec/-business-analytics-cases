# Business Analytics Case Studies Portfolio

A collection of comprehensive business case analyses applying analytical frameworks and quantitative methods to real-world business challenges. These case studies demonstrate strategic thinking, analytical rigor, and practical application of business analytics concepts from Georgia Tech's Master of Analytics program.

## 📊 Portfolio Overview

This repository showcases in-depth analysis of business problems across e-commerce, retail, digital marketing, and social media strategy domains. Each case study applies appropriate analytical frameworks, quantitative models, and strategic decision-making tools to deliver actionable recommendations.

### Program Context
- **Course**: MGT 6203 - Business Analytics  
- **Program**: Master of Analytics (OMSA)  
- **Institution**: Georgia Institute of Technology  
- **Focus**: Data-driven decision making, strategic analysis, business modeling

---

## 📁 Repository Structure

```
business-analytics-cases/
├── e-commerce-strategy/         # E-commerce business models and strategy
├── social-media-marketing/      # Social media platform selection
├── optimization-modeling/       # Mathematical optimization and ML applications
├── strategic-analysis/          # Business strategy and digital marketing
└── README.md                    # This file
```

---

## 🎯 Case Studies

### 1. **E-Commerce Strategy: Audio Advice** 
**Category**: E-commerce Strategy  
**File**: `e-commerce-strategy/AudioAdvice_casestudy.pdf`

**Business Challenge**: Audio Advice, a specialty audio equipment retailer, must decide whether to build a direct e-commerce platform or rely on Amazon Marketplace for online sales.

**Analytical Frameworks Applied**:
- **GE/McKinsey Matrix**: Evaluated market attractiveness and business strength across three channels (in-store, Amazon Marketplace, direct e-commerce)
- **Customer Lifetime Value (CLV)**: Calculated CLV for Amazon Marketplace ($1,600) vs. Direct E-commerce ($1,040) using retention rates, margins, and discount rates
- **Strategic Portfolio Analysis**: Assessed invest/divest decisions for each channel

**Key Methodologies**:
- Market attractiveness scoring (76% Amazon vs 68% direct e-commerce)
- Business attractiveness evaluation (100% Amazon vs 83% direct e-commerce)
- Financial modeling with CLV calculations
- Risk-reward analysis for capital allocation

**Recommendations**:
1. Continue investing in Amazon Marketplace (yellow box - selective growth)
2. Expand in-store retail presence (green box - invest/grow)
3. Delay direct e-commerce platform until brand recognition is established (orange box - divest)
4. Focus on brand building and customer experience
5. Optimize Amazon presence through SEO and digital marketing

**Business Impact**: Recommended strategy minimizes risk while maximizing short-term revenue and building long-term brand equity.

---

### 2. **Social Media Marketing: WestJet Airlines**
**Category**: Social Media Marketing  
**File**: `social-media-marketing/WestJet_MajorCase_Study.pdf`

**Business Challenge**: WestJet Airlines faces declining revenue and must choose between Snapchat or Pinterest to expand social media presence, enhance guest engagement, and drive revenue.

**Analytical Frameworks Applied**:
- **Weighted Decision Table**: Systematically evaluated platforms across 5 strategic criteria
- **Demographic Segmentation Analysis**: Compared user bases (Snapchat: 18-34, Pinterest: 25-44)
- **Strategic Criteria Framework**: Reach, engagement, credibility, goals, cost

**Key Methodologies**:
- Multi-criteria decision analysis with weighted scoring (scale 1-5)
- Reach weighted at 35% (highest priority)
- Engagement: 25%, Credibility: 20%, Goals: 10%, Cost: 10%
- Platform capability assessment
- Revenue generation potential analysis

**Platform Comparison**:
| Platform | Daily Users | Primary Demo | Key Strength | Market Value |
|----------|------------|--------------|--------------|--------------|
| Snapchat | 100M | 18-24 (45%) | Video engagement | Growing |
| Pinterest | 100M | 25-44, 85% women | Visual discovery | $11B |

**Strategic Criteria for Social Media Success**:
1. Go where WestJet guests are located
2. Demographic segmentation alignment
3. Platform suitability for airline operations
4. Consistent, timely content creation
5. Leadership engagement
6. Guest plight management strategy
7. Community building ("WestJetters")
8. User-generated content promotion

**Recommendations**: 
- Pinterest selected based on higher weighted score
- Better demographic alignment with target customers
- Superior visual storytelling for travel inspiration
- E-commerce integration for booking
- Community building potential

**Business Impact**: Informed social media investment decision with clear ROI expectations and engagement metrics.

---

### 3. **Retail Optimization: Shelf Space Allocation**
**Category**: Optimization Modeling  
**File**: `optimization-modeling/_Retail shelf space optimization.pdf`

**Business Challenge**: Optimize retail shelf space allocation to maximize sales and profit while considering complementary products, customer sight lines, and space constraints.

**Analytical Models Applied**:
- **K-Means Clustering**: Rank items and complementary products generating high revenue
- **Greedy Algorithm**: Make optimal choices at each step for overall problem solution
- **Multi-Armed Bandit Algorithm**: Allocate fixed resources (shelf space) between competing choices to maximize expected gain

**Key Hypotheses Tested**:
1. Does more shelf space lead to more sales?
2. Does sales of one product lead to complementary product sales?
3. Does adjacency of complementary products impact sales?

**Data Requirements**:
- **Store Data**: Shelf number, width, product ID, dimensions, profit per mm, target shelf
- **Market Data**: Target demographics, geographic location, location impact on demographics

**Optimization Framework**:
- **Objective Function**: Maximize sales/profit
- **Constraints**: Total space, minimum/maximum product amounts
- **Factors Ignored**: Promotional effects, extra payments for premium placement (outliers)

**Methodology**:
1. Understand retailer needs through stakeholder interviews
2. Collect relevant data (shelf dimensions, product metrics, sales data)
3. Apply K-Means to identify high-revenue product clusters
4. Use greedy algorithm for complementary product placement
5. Deploy multi-armed bandit for space allocation
6. Test and validate through experimental design

**Key Insights**:
- Shoppers' sight lines naturally gravitate 15-30 degrees below eye level
- Waist-level placement maximizes initial visibility
- Middle shelves outperform top and bottom
- Complementary product adjacency drives additional sales
- Geographic location impacts product performance

**Business Impact**: Data-driven shelf allocation replacing heuristic planograms with mathematical optimization for increased revenue per square foot.

---

### 4. **Mobile Strategy: Starbucks App & Rewards**
**Category**: Strategic Analysis  
**File**: `strategic-analysis/Starbucks_Major-Case_Reflection.pdf`

**Business Challenge**: Analyze Starbucks' mobile app strategy and rewards program to understand how digital innovation drives customer loyalty, convenience, and revenue.

**Strategic Analysis**:
- **Mobile-First Strategy**: App evolution from digital card to comprehensive payment platform
- **Customer Convenience**: "Mobile Order & Pay" addresses busy customers' needs
- **Data-Driven Marketing**: Opt-in communication enables targeted promotions
- **Financial Performance**: 20% of sales through app, $627M profit impact

**Key Features Analyzed**:

**Customer-Facing**:
- Stars/rewards on purchases
- Mobile ordering
- Credit card integration
- Shake-to-pay convenience
- Gift sending capability
- Barista tipping

**Business-Facing**:
- Direct customer communication channel
- Purchase history and behavior data
- Geolocation tracking
- Personalized marketing (push notifications, SMS)
- Targeted mobile advertising
- Sustainable location planning

**Rewards vs. Discounts Strategy**:
- **Rewards**: Build loyalty through continuous patronage, thank loyal customers
- **Discounts**: Re-engage inactive customers, drive sales during slow periods
- Both strategies increase lifetime value and maintain competitive edge

**Digital Marketing Excellence**:
1. Ethical sourcing and environmental responsibility alignment with customer values
2. Free Wi-Fi, iTunes music, and content as engagement drivers
3. Free birthday coffee and unlimited tea refills building emotional bonds
4. Mobile payment surpassing PayPal and Apple Pay
5. Data-driven consumption behavior tracking for personalization

**Business Impact**: 
- $7M in app-based orders in first 3 months
- 23M new transactions
- Industry-leading mobile payment adoption
- Market leader in customer engagement technology

---

### 5. **Digital Marketing ROI: Bazaar.com Sponsored Search**
**Category**: Strategic Analysis  
**File**: `strategic-analysis/ROI_Bazaar_CaseStudy.pdf`

**Business Challenge**: Measure ROI on sponsored search advertising for Bazaar.com and determine effectiveness of paid vs. organic search traffic.

**Analytical Framework**:
- **ROI Analysis**: Net Income / Cost of Investment × 100
- **Branded vs. Non-Branded Search**: Strategic implications for paid advertising
- **Organic vs. Sponsored Traffic**: Effectiveness comparison

**Key Metrics**:
- Cost per Click (CPC): $0.60
- Probability of Purchase: 12%
- Margin per Conversion: $21
- Claimed ROI: 320% (challenged in analysis)

**Critical Findings**:

**Traffic Analysis**:
- **Google**: 80%+ of total traffic (1,854,699 visits)
  - Organic: 84% (1,572,186)
  - Sponsored: 16% (282,513)
- **Bing**: ~15% of total traffic (233,080 visits)
- Organic traffic 5× higher than sponsored even during active campaigns

**Search Strategy Insights**:

**Branded Search**:
- Customers already aware of Bazaar brand
- High probability of organic click without paid ads
- Lower CPC due to less competition
- High conversion rate

**Non-Branded Search**:
- Reaches customers unaware of brand
- Generates leads and builds brand awareness
- Higher CPC due to competition
- Opportunity to capture ready-to-convert consumers

**Key Assumptions**:
1. Search grows new demand
2. Search harvests existing market demand
3. Brand affinity influences search behavior
4. Click-through rates reflect pre-existing market preferences

**Recommendations**:
1. Continue Google focus (80% traffic share justifies budget allocation)
2. Maintain strong SERP placement through SEO
3. Evaluate paid ad effectiveness given 84% organic traffic
4. Personalize ads through behavioral and demographic segmentation
5. Focus on non-branded search for new customer acquisition
6. Monitor brand awareness to optimize paid/organic mix

**Challenges to ROI Calculation**:
- Exhibit 2 lacks complete financial information
- Search engine algorithm transparency issues (Google monopoly)
- Difficulty attributing conversions to specific channels
- Need for attribution modeling

**Business Impact**: Data-driven reallocation of digital marketing spend from paid to organic search optimization, improving ROI.

---

### 6. **Predictive Modeling: Credit Approval for Micro-Lending**
**Category**: Optimization Modeling  
**File**: `optimization-modeling/credit_approval.pdf`

**Business Challenge**: Build classification model to predict loan default probability for micro-credit institution serving women entrepreneurs in the informal sector.

**Real-World Context**: 
- **Organization**: Micro-credit bank for women entrepreneurs (India)
- **Client Base**: Women in informal sector (hand loom weavers, small-scale manufacturers)
- **Loan Range**: $15 - $1,500 for business capital
- **Group Lending**: 5-7 women form borrowing groups
- **Challenge**: No access to sophisticated default prediction mechanisms

**Problem Statement**: 
Traditional banks don't serve this population due to lack of formal credit history. Predicting defaults is critical to:
- Improve financial viability of institution
- Minimize non-performing loans
- Prevent denial of credit access to deserving women
- Avoid pushing women deeper into poverty due to loan denials

**Classification Model Approach**:

**Mainstream Predictors**:
1. Loan history (past borrowing and repayment)
2. Savings patterns
3. Track record with institution
4. Geographic location
5. Demographics

**Ground Reality Predictors** (social context):
- Sudden illness/health emergencies
- Business losses due to market conditions
- Childbirth and family responsibilities
- Market volatility affecting raw material costs
- Seasonal occupation fluctuations

**Dataset**: Credit card approval data (654 observations, 11 features)
- Used as proxy for micro-lending classification
- Binary outcome: Approved/Denied
- Mix of demographic and financial variables

**Methodology**:
- Exploratory data analysis
- Feature engineering
- Classification model development
- Model validation and testing
- Performance metrics evaluation

**Social Impact Focus**:
- **Mission**: Enable access to credit for economically marginalized women
- **Impact**: Sustained credit access → business growth → poverty reduction → children's education
- **Innovation**: Applying advanced analytics to grassroots financial institutions
- **Equity**: Providing credit assessment tools typically available only to mainstream banks

**Business Impact**: 
- Better credit decisions reducing default risk
- Expanded access to capital for deserving women entrepreneurs
- Financial sustainability for micro-lending institution
- Breaking cycle of poverty through data-driven lending

---

## 💡 Key Analytical Skills Demonstrated

### Strategic Frameworks
✅ **GE/McKinsey Matrix**: Multi-criteria strategic portfolio analysis  
✅ **Weighted Decision Tables**: Systematic evaluation with prioritized criteria  
✅ **Customer Lifetime Value (CLV)**: Financial modeling for customer value  
✅ **ROI Analysis**: Marketing investment effectiveness measurement  

### Quantitative Methods
✅ **Optimization Modeling**: K-means clustering, greedy algorithms, multi-armed bandit  
✅ **Classification Models**: Predictive analytics for credit risk  
✅ **Financial Modeling**: Revenue projections, cost-benefit analysis  
✅ **Statistical Analysis**: Hypothesis testing, correlation analysis  

### Business Acumen
✅ **Market Analysis**: Competitive dynamics, market attractiveness  
✅ **Digital Marketing**: SEO/SEM, social media strategy, mobile-first  
✅ **Customer Strategy**: Segmentation, targeting, loyalty programs  
✅ **Risk Assessment**: Strategic risk evaluation, scenario planning  

### Communication
✅ **Executive Recommendations**: Clear, actionable strategic guidance  
✅ **Data Visualization**: Visual frameworks for complex decisions  
✅ **Stakeholder Alignment**: Balancing multiple objectives  
✅ **Business Writing**: Professional case analysis documentation  

---

## 🎓 Learning Outcomes

### Strategic Thinking
- Applied multiple analytical frameworks to real business problems
- Balanced quantitative analysis with qualitative business judgment
- Developed actionable recommendations with clear implementation paths
- Considered multiple stakeholder perspectives

### Analytical Rigor
- Used appropriate tools for each business context
- Validated assumptions with data
- Recognized limitations of models and data
- Challenged existing analyses (e.g., Bazaar ROI calculation)

### Business Context
- Understood industry-specific challenges (retail, airlines, e-commerce)
- Considered operational constraints and feasibility
- Balanced short-term revenue needs with long-term brand building
- Applied ethics and social responsibility (micro-lending, sustainability)

### Real-World Application
- Translated academic concepts to business practice
- Developed implementable solutions
- Considered organizational readiness and change management
- Created measurable success metrics

---

## 🌍 Social Impact Emphasis

### Micro-Credit Banking Case
The credit approval case study demonstrates commitment to using analytics for social good:
- **Population Served**: Economically marginalized women entrepreneurs
- **Impact**: Breaking poverty cycles through access to capital
- **Innovation**: Bringing sophisticated analytics to grassroots organizations
- **Equity**: Leveling the playing field for informal sector workers

**Mission**: Making advanced analytical capabilities accessible to organizations driving social change and economic empowerment.

---

## 📊 Business Domains Covered

| Domain | Case Studies | Key Techniques |
|--------|-------------|----------------|
| E-commerce | Audio Advice | GE Matrix, CLV, Portfolio Analysis |
| Airlines/Travel | WestJet | Weighted Decisions, Segmentation |
| Retail | Shelf Optimization | K-Means, Optimization Algorithms |
| Food Service | Starbucks | Mobile Strategy, Rewards Programs |
| Digital Marketing | Bazaar | ROI Analysis, SEO/SEM |
| Financial Services | Credit Approval | Classification, Predictive Models |

---

## 🔧 Tools & Methodologies

**Strategic Frameworks**: GE/McKinsey Matrix, Weighted Decision Tables, Portfolio Analysis  
**Financial Models**: CLV calculation, ROI analysis, Cost-benefit analysis  
**Optimization**: K-means clustering, Greedy algorithms, Multi-armed bandit  
**Predictive Analytics**: Classification models, Statistical inference  
**Digital Marketing**: SEO/SEM analysis, Social media analytics  

---

## 📈 Progression of Complexity

1. **Foundational**: Single framework application (GE Matrix)
2. **Intermediate**: Multi-criteria analysis (Weighted Decision Tables)
3. **Advanced**: Optimization modeling with multiple algorithms
4. **Expert**: Comprehensive strategy with integrated frameworks

Each case study builds upon previous analytical skills while introducing new tools and frameworks.

---

## 📧 Contact

**Srividhya G Ammanur**  
Master of Analytics Student, Georgia Tech  
📧 sammanur@gmail.com  
🔗 [LinkedIn](https://linkedin.com/in/srividhya-ammanur)  
💻 [GitHub](https://github.com/Sri-spec)

---

## 📝 Repository Notes

- All case studies completed as part of Georgia Tech OMSA coursework
- Analyses use real business scenarios with actual company data where applicable
- Recommendations are based on data-driven analysis and strategic frameworks
- Focus on actionable insights and implementation feasibility
- Social impact consideration integrated into analytical approach

---

*Last Updated: December 2024*
