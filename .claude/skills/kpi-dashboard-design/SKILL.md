# KPI Dashboard Design Skill

## Overview

This skill provides comprehensive patterns for designing effective Key Performance Indicator dashboards that drive business decisions.

## Core Framework

KPI dashboards operate at three levels:
- **Strategic** - Long-term goals, monthly/quarterly updates, for executives
- **Tactical** - Department goals, weekly/monthly updates, for managers
- **Operational** - Day-to-day monitoring, real-time/daily updates, for teams

## Common KPIs by Department

**Sales:** MRR, ARR, ARPU, pipeline value, win rate, average deal size

**Marketing:** CPA, CAC, lead volume, MQLs, conversion rate, marketing ROI

**Product:** DAU/MAU, session duration, feature adoption, NPS, churn rate

**Finance:** Gross margin, net profit, EBITDA, current ratio, cash flow

## Layout Patterns

1. **Executive Summary** - 4-6 headline KPIs with trends and alerts
2. **SaaS Metrics** - MRR, ARR, unit economics, cohort retention
3. **Real-time Operations** - System health, service status, throughput

## Best Practices

- Limit dashboards to 5-7 focused KPIs
- Always show context with comparisons and trends
- Enable drill-down capability from summary to detail
- Match update frequency to metric importance

## Troubleshooting Tips

- **MRR discrepancies:** Often caused by inconsistent proration of annual vs monthly plans—standardize the formula
- **Green infrastructure but complaints:** System uptime doesn't capture user experience—add customer-perceived metrics
- **Flat retention cohorts:** Likely grouping by day instead of month—use `DATE_TRUNC('month', created_at)`
- **Slow queries:** Pre-aggregate metrics in summary tables rather than running complex SQL on every refresh
- **Alert fatigue:** Use dynamic thresholds based on rolling averages instead of static limits
