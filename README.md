# Reinforcement Learning-Based Competitive Pricing Optimization

## Project Overview

This project focuses on optimizing delivery fee strategies for two competing food delivery platforms using Reinforcement Learning.

Two hypothetical platforms, **FoodFast** and **QuickBite**, compete in a simulated market where each platform selects delivery fees to attract customers and maximize profit.

The project uses the Q-Learning algorithm to help both platforms learn suitable pricing strategies through repeated interactions with the market environment.

## Objectives

1. Define two competing food delivery platforms and establish their business environment.
2. Identify possible delivery fee actions for both platforms.
3. Develop a customer demand model based on the delivery fees selected by both platforms.
4. Build a market simulator to calculate customer demand, revenue, and profit.
5. Implement Q-Learning to optimize delivery fee strategies.
6. Evaluate the learning process and compare the rewards and profits of both platforms.

## Technologies Used

- Python
- Jupyter Notebook
- NumPy
- Pandas
- Matplotlib
- Random

## Platforms

The simulation consists of two competing food delivery platforms:

- **FoodFast** – Platform A
- **QuickBite** – Platform B

Both platforms independently select delivery fees and compete to attract customers.

## Simulation Parameters

| Parameter | Value |
|---|---|
| Total Customers | 100 |
| Cost Per Order | 15 |
| Available Delivery Fees | 10, 20, 30, 40, 50 |
| Training Episodes | 1000 |
| Learning Rate | 0.1 |
| Discount Factor | 0.9 |
| Exploration Rate | 0.2 |

## Methodology

### 1. Business Environment Setup

Two competing food delivery platforms, FoodFast and QuickBite, are created to simulate a competitive pricing environment.

### 2. Delivery Fee Selection

Both platforms can select delivery fees from a predefined set of possible values:

- 10
- 20
- 30
- 40
- 50

### 3. Customer Demand Model

A customer demand function is developed based on the delivery fees selected by both platforms.

The platform offering a lower delivery fee receives a larger share of the simulated customer demand.

### 4. Revenue and Profit Calculation

Revenue and profit are calculated for both platforms based on their selected delivery fees and customer demand.

**Revenue:**

Revenue = Customer Demand × Delivery Fee

**Profit:**

Profit = Customer Demand × (Delivery Fee − Cost Per Order)

### 5. Q-Learning Implementation

Q-Learning is implemented to help both platforms learn pricing strategies through repeated interactions.

Each platform maintains its own Q-table and uses an epsilon-greedy action selection strategy.

The learning process involves:

- Exploring different delivery fee options.
- Selecting delivery fees based on learned Q-values.
- Receiving rewards based on calculated profits.
- Updating Q-values using the learning rate and discount factor.
- Gradually reducing the exploration rate.

The training process is performed over 1000 episodes.

### 6. Performance Evaluation

The performance of both platforms is evaluated by comparing:

- Delivery fee selection distribution.
- Average profit.
- Reward distribution.
- Customer demand share.
- Learned pricing strategies.

## Data Visualization

The project uses five different visualizations to analyze the simulation results.

1. **Delivery Fee Selection Distribution – Grouped Bar Chart:** Compares how frequently each platform selects different delivery fees.
2. **Average Profit Comparison – Bar Chart:** Compares the average profits earned by both platforms.
3. **Average Customer Demand Share – Pie Chart:** Displays the average percentage of customers attracted by each platform.
4. **Profit Distribution – Histogram:** Shows the distribution and frequency of profits earned by both platforms.
5. **Q-Learning Values – Heatmap:** Visualizes the learned Q-values for different pricing actions and market states.

## Project Workflow

1. Import the required Python libraries.
2. Define the competing food delivery platforms.
3. Set the available delivery fee actions.
4. Define the market simulation parameters.
5. Develop the customer demand function.
6. Calculate revenue and profit.
7. Initialize Q-tables for both platforms.
8. Configure Q-Learning parameters.
9. Implement the epsilon-greedy action selection strategy.
10. Train both platforms through repeated pricing interactions.
11. Analyze Q-values and training results.
12. Visualize and compare platform performance.
13. Identify the learned pricing recommendations.

## Expected Outcome

The project demonstrates how Reinforcement Learning can be applied to competitive pricing optimization.

Both platforms learn delivery fee strategies through repeated interactions with the simulated market. Their performance is evaluated using customer demand, revenue, profit, and reward comparisons.

The final results help identify the pricing strategies learned by both platforms.

## Conclusion

This project demonstrates the application of Q-Learning in a competitive food delivery pricing environment.

By simulating customer demand and profit calculations, FoodFast and QuickBite learn pricing strategies through repeated interactions.

The project provides an understanding of how Reinforcement Learning can support pricing decisions and profit optimization in competitive business environments.
