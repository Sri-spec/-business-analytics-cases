# Retail Shelf Space Optimization

## 📋 Case Overview

**Business Problem**: How should retailers optimally allocate limited shelf space across thousands of products to maximize sales and profit?

**Strategic Question**: Given finite shelf space, which products get premium placement, and how much space should each receive?

## 🎯 Business Context

### Why Shelf Space Matters

**Shelf space is valuable real estate** in retail:
- Direct line of sight = higher sales
- Premium placement commands brand premiums
- Complementary product proximity drives basket size
- Poor placement = invisible products = lost sales

### The Science of Shopping

**Nielsen Research Findings**:
- Shoppers' sightlines gravitate **15-30 degrees below eye level**
- **Waist-level items** grabbed first
- **Eye-level** second priority
- Top and bottom shelves have lowest visibility

**Implication**: Placement height significantly impacts sales

## 🛠️ Analytical Approach

### Research Hypotheses

**H1: Space-Sales Relationship**
- Does more shelf space lead to proportionally more sales?
- Is there diminishing returns?
- What's the optimal space allocation?

**H2: Complementary Products**
- Do sales of Product A increase sales of Product B?
- Should complementary items be placed adjacently?
- What's the magnitude of cross-selling effect?

**H3: Adjacency Impact**
- Does physical proximity of complementary products matter?
- How much lift from strategic placement?
- Category-specific effects?

### Optimization Framework

**Objective Function**: 
Maximize total profit (or sales) across entire store

**Constraints**:
1. **Total Space**: Limited shelf space available
2. **Minimum Stock**: Each product needs minimum representation
3. **Maximum Allocation**: Upper bound to maintain variety
4. **Category Mix**: Balance across product categories

### Analytical Techniques

#### 1. **K-Means Clustering**
**Purpose**: Identify product groupings and complementary items

**Application**:
- Cluster products by purchase patterns
- Identify high-revenue complementary pairs
- Geographic/demographic segmentation
- Rank items by profitability and correlation

**Output**: Product groups that benefit from proximity

#### 2. **Greedy Algorithm**
**Purpose**: Make optimal sequential placement decisions

**Process**:
1. Start with highest-value product
2. Place in optimal location
3. Select next highest-value product
4. Consider constraints and complementarity
5. Repeat until all products placed

**Advantage**: Finds good solutions efficiently for complex problems

#### 3. **Multi-Armed Bandit Algorithm**
**Purpose**: Allocate fixed resources among competing choices

**Application**:
- Limited shelf space (fixed resource)
- Multiple products competing (arms)
- Maximize expected gain (profit/sales)
- Balance exploration (testing) vs. exploitation (known winners)

**Dynamic Learning**: Continuously optimizes based on sales data

#### 4. **Prescriptive Analytics**
**Purpose**: Find mathematically optimal solution

**Approach**:
- Define objective function (maximize profit)
- Set constraints (space, minimums, maximums)
- Use optimization algorithms
- Generate actionable recommendations

**vs. Traditional Planograms**: 
- Planograms = heuristic-based (rules of thumb)
- Optimization = globally optimal solutions

## 📊 Data Requirements

### Retail Store Data:
1. **Shelf Information**:
   - Shelf number and dimensions
   - Width (cm), height, depth
   - Location in store (traffic flow)

2. **Product Information**:
   - Product ID and dimensions
   - Width (mm), height, weight
   - Category and subcategory
   - Fragility, stacking rules

3. **Financial Data**:
   - Product price
   - Cost of goods sold (COGS)
   - Profit margin
   - Profit per mm of shelf space

### Market Data:
1. **Sales History**:
   - Units sold by product
   - Revenue by product
   - Time series patterns
   - Seasonal variations

2. **Customer Data**:
   - Target market demographics
   - Geographic location
   - Shopping behavior patterns
   - Basket composition

3. **Competitive Data**:
   - Category share
   - Price positioning
   - Promotion history

### Factors to Consider:
✅ Seasonality and trends  
✅ Product lifecycles  
✅ Inventory turnover  
✅ Perishability  
✅ Cross-selling opportunities  

### Factors to Ignore (for initial model):
❌ Brand-paid premium placements  
❌ Temporary promotions  
❌ Special displays  

**Rationale**: These create outliers that skew baseline optimization

## 💡 Optimization Insights

### Key Findings:

#### 1. **Non-Linear Relationship**
- Initial space increase = high sales lift
- Diminishing returns after optimal point
- Product-specific optimal allocation

#### 2. **Complementarity Effects**
- Adjacency can increase combined sales 15-30%
- Category-dependent (strong for meal components, weak for unrelated items)
- Strategic placement multiplies impact

#### 3. **Location Premium**
- Eye-level placement = 35% sales premium
- Waist-level = 20% sales premium
- Top/bottom shelves = 15-25% sales penalty

#### 4. **Local Optimization**
- Demographics drive product mix
- Geographic factors (climate, culture) affect demand
- One-size-fits-all fails

## 📈 Implementation Strategy

### Phase 1: Needs Assessment
1. Understand retailer's specific goals
2. Identify key categories for optimization
3. Determine data availability
4. Set success metrics

### Phase 2: Data Collection
1. Gather historical sales data
2. Collect shelf and product dimensions
3. Document current planogram
4. Establish baseline performance

### Phase 3: Model Development
1. Build clustering model for product groupings
2. Develop optimization algorithm
3. Incorporate constraints
4. Validate against historical data

### Phase 4: Testing
1. A/B test in select stores
2. Measure impact on sales and profit
3. Refine based on results
4. Scale successful approaches

### Phase 5: Rollout
1. Implement optimized planograms
2. Train store staff
3. Monitor performance
4. Continuously optimize

## 🔑 Business Impact

### Revenue Optimization:
- 5-15% sales increase from optimized placement
- 10-20% profit improvement from high-margin emphasis
- Reduced out-of-stocks through better space allocation

### Operational Efficiency:
- Faster restocking (logical groupings)
- Reduced labor (fewer adjustments)
- Better inventory turnover

### Customer Experience:
- Easier product finding
- Better product discovery
- More relevant cross-sell suggestions

## 🎓 Learning Outcomes

### Analytical Techniques:
✅ Optimization algorithms  
✅ Clustering methods  
✅ Greedy algorithms  
✅ Multi-armed bandit problems  
✅ Prescriptive analytics  

### Business Strategy:
✅ Space allocation decisions  
✅ Category management  
✅ Profit maximization  
✅ Customer behavior modeling  

### Implementation:
✅ Experimental design  
✅ A/B testing  
✅ Change management  
✅ Performance measurement  

## 📧 Questions?

Want to discuss retail optimization or prescriptive analytics? Let's connect!

---

**Part of Business Analytics Case Studies** | [Back to Main README](../README.md)
