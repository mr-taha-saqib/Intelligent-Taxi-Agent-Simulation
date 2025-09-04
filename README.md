# 🚕 Intelligent Taxi Agent Simulation

## 📌 Introduction
This project implements an **intelligent taxi agent** that operates in a simulated world.  
The taxi interacts with a dispatcher, receives fare requests, bids on them, picks up passengers,  
and navigates through a road network using **traffic-aware path planning**.

The code builds on the original Colab notebook, extending the **Taxi agent’s decision-making** with  
improved pathfinding, traffic-aware bidding, and performance tracking.

---

## 🎯 Key Features
1. **Fare Management**
   - Stores available fares with attributes: destination, price, bid status, allocation.
   - Handles dispatcher messages: fare advice, allocation, cancellation, and payments.

2. **Taxi Agent**
   - Maintains duty cycle (on/off duty based on idle loss).
   - Navigates a grid-based service area using a world map.
   - Collects and drops off fares.
   - Accounts for time penalties and operating costs (£1/minute).

3. **Path Planning**
   - Implements an **A\* search algorithm** with **Manhattan distance heuristic**.
   - Considers **traffic conditions** via adjustable multipliers for road segments.
   - Generates optimal routes from origin to destination.

4. **Fare Bidding Strategy**
   - Estimates wait time (to reach passenger) + travel time (to destination).
   - Calculates expected fare price (base fare + rate per minute).
   - Compares against operating cost → bids only if profitable.

5. **Performance Metrics**
   - Tracks total revenue, fares served, wait times, and travel times.
   - Provides average performance indicators.

---

## 🛠 Code Structure

### `FareInfo` (Data Container)
- Stores fare details (destination, price, bid status, allocation).

### `Taxi` (Agent Class)
- **Core responsibilities:**
  - Handle dispatcher messages (`FARE_ADVICE`, `FARE_ALLOC`, `FARE_PAY`, `FARE_CANCEL`).
  - Maintain duty status and operational costs.
  - Plan paths with `_planPath` (traffic-aware A\*).
  - Decide bids on fares with `_bidOnFare`.
  - Update metrics and print performance summaries.

---

## 📊 Path Planning (A\* with Traffic Awareness)
- **Heuristic:** Manhattan distance between nodes.  
- **Traffic Model:** Adjusts edge cost with traffic multipliers from `traffic_estimates`.  
- **Implementation:** Uses `heapq` priority queue to expand least-cost nodes first.  

➡️ Produces efficient, realistic routes under varying traffic conditions.  

---

## 📈 Metrics & Insights
The taxi tracks and reports:  
- **Total Revenue** from completed fares.  
- **Total Fares Served** (count).  
- **Average Wait Time per Fare** (to reach passengers).  
- **Average Travel Time per Fare** (journey duration).  

These metrics allow evaluation of different strategies and traffic conditions.  

---

## 🔮 Future Improvements
1. Multi-agent simulation with competing taxis.  
2. Dynamic traffic updates (time-dependent congestion).  
3. Smarter bidding with **profit forecasting**.  
4. Integration of **reinforcement learning** for adaptive decision-making.  

---
