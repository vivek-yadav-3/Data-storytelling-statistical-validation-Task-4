
## 🎯 Objective

Synthesize all analysis into a compelling **business narrative** and use statistical methods to validate key findings from the website A/B test.

---

## 📊 Dataset Description

- **1,000 users** randomly split: 500 Control (old layout) vs 500 Treatment (new layout)
- **Metrics tracked**: Conversion rate (binary), Session duration (seconds)
- **User segments**: New (50%), Returning (30%), Premium (20%)

---

## 🔬 Hypotheses & Results

### Hypothesis 1 – Conversion Rate (Two-Proportion Z-Test)
- **H₀**: New layout conversion rate = Old layout conversion rate  
- **H₁**: New layout conversion rate > Old layout (one-tailed)
- **Result**: Fail to Reject H₀ | Z = 0.4517 | p = 0.3258 > 0.05
- **Business insight**: Insufficient evidence. Recommend scaling to 2,000+ users.

### Hypothesis 2 – Session Duration (Welch's T-Test)
- **H₀**: Mean session time is equal across layouts  
- **H₁**: Mean session time differs (two-tailed)
- **Result**: Reject H₀ | T = 12.41 | p < 0.001 | Cohen's d = 0.79 (Large Effect)
- **Business insight**: New layout significantly increases engagement by ~24 seconds.

### Hypothesis 3 – User Segment (Chi-Squared Test)
- **H₀**: Conversion is independent of user segment  
- **H₁**: Conversion depends on user segment
- **Result**: Fail to Reject H₀ | χ² = 1.16 | p = 0.5612 > 0.05
- **Business insight**: No significant association, but Premium users trend higher (17%). Personalisation recommended.