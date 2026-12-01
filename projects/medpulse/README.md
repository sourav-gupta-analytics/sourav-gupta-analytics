# MedPulse Command

**Hospital resource forecasting dashboard** · Hackathon prototype · Sourav Gupta, Team Vitalytics contributor

[Live demo](https://medpulse-gules-zeta.vercel.app/) · [Portfolio](https://souravgupta.vercel.app/#projects) · [TECH4SOCIETY event listing](https://www.macbease.com/events/tech4society)

Team Vitalytics pitched **MedForecast AI** for **HD-03, Intelligent Hospital Resource Forecasting System**, at the 24-hour TECH4SOCIETY hackathon at Lovely Professional University on 28–29 November 2026. The running prototype is branded **MedPulse Command**.

## Decision problem

A daily occupancy count tells a hospital administrator how many beds are in use today. The challenge asked for a dashboard that also helps managers see where beds, staff, equipment, or medicines could run short as demand changes. The team used a forecast view and an adjustable demand scenario to show how those constraints can shift together.

## What the demo supports

| Area | Implemented behavior |
| --- | --- |
| Analytics Dashboard | Compare recent synthetic daily history with the next 14 days of modeled demand. Switch between a seven-day moving average and a seasonal linear trend to see how the choice affects projections. |
| Surge Simulator | Increase simulated demand and inspect how bed occupancy, overflow, and alert levels respond. |
| Live Beds & Staff | Explore capacity, occupancy, staffing, and equipment in the demo's hospital state. |
| Resource Inventory and Procurement & Restock | Inspect medicine and equipment stock, review estimated days of supply and restock signals, and explore the simulated replenishment workflow. |

The app uses React, TypeScript, Vite, and Recharts. Models run in the browser using a generated 180-day history. Data and outcomes in this case study are synthetic.

## Scenario check

A local rerun of the supplied forecasting engine used the demo defaults, the **Seasonal Linear Trend** model, and a clock frozen on **1 December 2026**. The check compared baseline demand with the demo's **+60% demand** preset.

| Modeled measure | Baseline | +60% demand |
| --- | ---: | ---: |
| Current occupied beds | 108 / 176 | 174 / 176 |
| Average projected bed demand across 14 days | 111.2 beds | 178.0 beds |
| Current critical alerts | 1 | 6 |
| Available ventilators | 7 | 0 |

At +60% demand, current modeled occupancy reaches 174 of 176 beds, with zero current overflow. The 14-day average demand projection rises above that 176-bed capacity. The current allocation and the forecast therefore answer different planning questions. These results illustrate the prototype's response to a synthetic scenario. Forecast accuracy and operational impact would require separate validation.

To explore the workflow, open the [demo](https://medpulse-gules-zeta.vercel.app/), choose **Seasonal Linear Trend** in **Analytics Dashboard**, and select the **+60% demand** scenario in **Surge Simulator**. The live demo dates its synthetic history to the current day, so its outputs can differ from the frozen check.

## What I would validate next

- Compare forecasts with a naïve baseline on held-out days using data authorized for this purpose.
- Check alert thresholds and lead times with hospital operations staff.
- Test missing data, inventory interruptions, and changes in staffed capacity before evaluating operational use.
