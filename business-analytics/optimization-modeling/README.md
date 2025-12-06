# Optimization Modeling Case Studies

This directory contains two case studies demonstrating the application of mathematical optimization and machine learning algorithms to business problems.

## 📁 Case Studies

### 1. Retail Shelf Space Optimization
**File**: `_Retail shelf space optimization.pdf`

**Problem**: How should a retailer allocate limited shelf space to maximize sales and profit?

**Analytical Approaches**:
- **K-Means Clustering**: Identify high-revenue products and complementary item groups
- **Greedy Algorithm**: Make optimal local choices for global optimization
- **Multi-Armed Bandit Algorithm**: Allocate fixed resources among competing product choices

**Key Insights**:
- Shoppers' sight lines gravitate 15-30 degrees below eye level
- Middle shelves outperform top and bottom shelves
- Complementary product adjacency drives additional sales
- Geographic location impacts product performance

**Methodology**:
1. Stakeholder needs assessment
2. Data collection (shelf dimensions, product metrics, sales data)
3. Clustering to identify revenue patterns
4. Algorithm application for optimal allocation
5. Experimental design and validation

**Business Impact**: Replace heuristic planograms with data-driven optimization for increased revenue per square foot.

---

### 2. Credit Approval Prediction for Micro-Lending
**File**: `credit_approval.pdf`

**Problem**: Predict loan default probability for micro-credit institution serving women entrepreneurs in India's informal sector.

**Real-World Context**:
- **Population**: Women entrepreneurs (hand loom weavers, small manufacturers)
- **Loan Range**: $15 - $1,500
- **Challenge**: No access to formal credit history or sophisticated default prediction

**Predictors Considered**:

**Mainstream Factors**:
- Loan history
- Savings patterns
- Track record
- Geographic location
- Demographics

**Ground Reality Factors**:
- Health emergencies
- Business losses
- Childbirth
- Market volatility
- Seasonal occupation fluctuations

**Classification Model Approach**:
- Exploratory data analysis on credit card dataset (proxy)
- Binary classification: Approve/Deny
- Model validation and performance metrics

**Social Impact**:
- Enable credit access for marginalized women
- Reduce default risk for lending institution
- Support poverty reduction through business capital access
- Break cycles of dependency on exploitative money lenders

**Business Impact**: Better credit decisions improving institutional sustainability while expanding access to deserving entrepreneurs.

---

## 🔧 Techniques Demonstrated

### Optimization Algorithms
✅ K-Means Clustering for pattern identification  
✅ Greedy algorithms for sequential decision-making  
✅ Multi-armed bandit for resource allocation under uncertainty  

### Predictive Modeling
✅ Classification models for binary outcomes  
✅ Feature engineering with domain knowledge  
✅ Model validation and performance assessment  

### Business Applications
✅ Retail space planning  
✅ Financial risk assessment  
✅ Social impact analytics  

---

## 📊 Key Learning Outcomes

1. **Algorithm Selection**: Matching analytical technique to business problem
2. **Practical Constraints**: Incorporating real-world limitations (space, resources)
3. **Domain Knowledge**: Integrating business understanding with technical models
4. **Social Context**: Applying analytics to underserved populations
5. **Implementation**: Translating models to actionable business processes

---

**Part of Business Analytics Portfolio** | [Back to Main README](../README.md)
