# Cloud-Resource-Allocation
DAA project using Greedy Algorithm and Dynamic Programming

Project ID: P5-A
Course: Design and Analysis of Algorithms (DAA)
Programming Language: C++
Team Size: 4 Members

---

📌 Project Overview

The Cloud Resource Allocation System is a web-based application designed to optimize the allocation of Virtual Machine (VM) requests to a cloud server with limited capacity.

Each VM request has a resource demand (weight) and a value (profit). The system uses Greedy Algorithms and Dynamic Programming to select requests that maximize the total value without exceeding the available server capacity.

The application provides an interactive dashboard where users can enter VM requests, run algorithms, compare results, visualize allocations, and analyze algorithm performance.

---

🎯 Objectives

- Optimize cloud resource allocation.
- Implement Greedy Algorithms using C++.
- Implement 0/1 Knapsack using Dynamic Programming.
- Compare heuristic and optimal solutions.
- Verify optimal results using Brute Force.
- Analyze algorithm time and space complexity.
- Generate reproducible datasets.
- Visualize allocation and performance results through an interactive dashboard.

---

🧠 Algorithms Implemented

1. Fractional Knapsack – Greedy Algorithm

In Fractional Knapsack, a VM request can be selected partially if the remaining server capacity is insufficient to accommodate the entire request.

The algorithm calculates the value-to-weight ratio of each request and selects requests in descending order of the ratio.

Formula:

"Ratio = Value / Resource Demand"

Time Complexity: O(n log n)
Space Complexity: O(n)

---

2. 0/1 Knapsack – Dynamic Programming

In 0/1 Knapsack, each VM request must either be selected completely or rejected. Partial allocation is not allowed.

The algorithm uses Dynamic Programming to find the optimal combination of requests.

Recurrence Relation:

DP[i][w] = max(DP[i-1][w], value[i] + DP[i-1][w-weight[i]])

The second option is considered only when the request's weight is less than or equal to the current capacity.

Time Complexity: O(nW)
Space Complexity: O(nW)

---

3. 0/1 Greedy Heuristic

This algorithm sorts VM requests according to their value-to-weight ratio and selects only complete requests that fit into the remaining capacity.

It is used as a heuristic for the 0/1 Knapsack problem and is not guaranteed to produce the optimal solution.

Time Complexity: O(n log n)

---

4. Brute Force Verification

The Brute Force algorithm enumerates all possible subsets of VM requests and checks which valid subset produces the maximum value.

It is used to verify the correctness of the Dynamic Programming solution for small instances.

Time Complexity: O(2ⁿ)
Space Complexity: O(n) for recursive enumeration

---

🖥️ Features

- Interactive Cloud Resource Allocation Dashboard
- Server capacity configuration
- VM request creation, editing and deletion
- Fractional Knapsack allocation
- 0/1 Knapsack Dynamic Programming
- 0/1 Greedy heuristic
- Algorithm comparison dashboard
- Brute Force verification
- Dataset generation with fixed random seeds
- Performance benchmarking
- Interactive charts and graphs
- Greedy optimality gap analysis
- DP table visualization
- Allocation results and resource utilization
- Responsive design for desktop and mobile
- Algorithm complexity analysis

---

🛠️ Technology Stack

Component| Technology
Frontend| React.js
UI| HTML5, CSS3, JavaScript
Styling| Tailwind CSS
Backend| C++
API| REST API
Build System| CMake
Charts| Recharts / Chart.js
Icons| Lucide React
Algorithms| Greedy, Dynamic Programming, Brute Force

---

📊 Sample Dataset

Server Capacity: 50 GB

VM Request| Resource Demand (GB)| Value
A| 10| 60
B| 20| 100
C| 30| 120

Expected Sample Results

Algorithm| Selected Requests| Resources Used| Total Value
Fractional Knapsack| A, B, ⅔ C| 50 GB| 240
0/1 Knapsack (DP)| B, C| 50 GB| 220
0/1 Greedy| A, B| 30 GB| 160

These values represent the expected results for the sample demonstration dataset.

---

📈 Algorithm Comparison

The application compares the algorithms based on:

- Total allocated value
- Resource utilization
- Remaining server capacity
- Selected VM requests
- Execution time
- Optimality gap

Greedy Optimality Gap

The optimality gap measures how far the 0/1 Greedy heuristic is from the optimal Dynamic Programming solution.

Formula:

Greedy Gap (%) = ((DP Optimal Value − Greedy Value) / DP Optimal Value) × 100

A lower gap indicates that the Greedy heuristic is closer to the optimal solution.

---

🧪 Dataset Generation

The system supports reproducible VM request datasets using fixed random seeds.

Dataset Types

- Uncorrelated: Resource demand and value are generated independently.
- Weakly Correlated: Value is related to resource demand with some variation.
- Strongly Correlated: Value is strongly related to resource demand.

Users can configure:

- Dataset type
- Number of VM requests
- Server capacity
- Random seed

---

⚡ Performance Analysis

The system evaluates algorithm performance using actual execution time measured with C++ "chrono".

Experiment A – Runtime vs Number of Requests

Test different input sizes:

"n = 10, 20, 50, 100, 200, 500, 1000"

Experiment B – Runtime vs Server Capacity

Measure how the execution time of Dynamic Programming changes with server capacity while keeping the number of requests controlled.

Performance Metrics

- Fractional Knapsack execution time
- 0/1 Knapsack execution time
- Brute Force execution time for small instances
- Runtime vs number of requests
- Runtime vs server capacity
- Greedy optimality gap

The performance graphs are generated from measured algorithm execution results.

---

🔬 Research Extension

Research Question

How large is the Greedy optimality gap on 0/1 instances of different correlation types?

The research experiment compares the 0/1 Greedy heuristic with the optimal 0/1 Dynamic Programming solution across different datasets and server capacities.

Experimental Parameters

- Uncorrelated datasets
- Weakly correlated datasets
- Strongly correlated datasets
- Different VM request counts
- Different server capacities

Evaluation

The experiment records the Greedy value, DP optimal value, and optimality gap for each configuration.

The results are used to study how dataset characteristics affect the performance of the Greedy heuristic.

---

⏱️ Complexity Analysis

Algorithm| Time Complexity| Space Complexity
Fractional Knapsack| O(n log n)| O(n)
0/1 Knapsack – DP| O(nW)| O(nW)
0/1 Greedy Heuristic| O(n log n)| O(n)
Brute Force| O(2ⁿ)| O(n)

Note: The 0/1 Knapsack Dynamic Programming algorithm has pseudo-polynomial time complexity because its complexity depends on the numerical value of capacity W, not only the number of requests n.

---

🏗️ Project Structure

Cloud-Resource-Allocation/
│
├── frontend/
│   ├── src/
│   ├── public/
│   ├── package.json
│   └── ...
│
├── backend/
│   ├── src/
│   │   ├── fractional_knapsack.cpp
│   │   ├── knapsack_dp.cpp
│   │   ├── greedy_01.cpp
│   │   ├── brute_force.cpp
│   │   ├── dataset_generator.cpp
│   │   └── benchmark.cpp
│   │
│   ├── include/
│   ├── CMakeLists.txt
│   └── ...
│
├── datasets/
│   └── sample_data.csv
│
├── screenshots/
│
├── README.md
└── .gitignore

The folder structure may change according to the final implementation.

---

🚀 Installation and Execution

Prerequisites

Install the following software:

- Node.js and npm
- C++ compiler (GCC or Clang)
- CMake
- Git

1. Clone the Repository

git clone https://github.com/YOUR-USERNAME/Cloud-Resource-Allocation.git

cd Cloud-Resource-Allocation

2. Build the C++ Backend

cd backend
mkdir build
cd build
cmake ..
cmake --build .

3. Start the Backend

Run the compiled backend executable according to the build configuration.

4. Install Frontend Dependencies

Open a new terminal:

cd frontend
npm install

5. Start the Frontend

npm run dev

Open the local URL displayed in the terminal to access the application.

Note: Exact backend execution commands and API configuration depend on the final implementation.

---


📚 References

1. Thomas H. Cormen, Charles E. Leiserson, Ronald L. Rivest, and Clifford Stein, Introduction to Algorithms (CLRS).
2. Greedy Algorithms – Knapsack Problem.
3. Dynamic Programming – 0/1 Knapsack Problem.
4. C++ Standard Library Documentation.
5. CMake Documentation.
6. React Documentation.

---

⭐ Conclusion

The Cloud Resource Allocation System demonstrates how algorithmic techniques can be applied to cloud computing resource management.

By implementing and comparing Greedy Algorithms, Dynamic Programming, and Brute Force, the project illustrates the importance of algorithm selection, optimization, computational efficiency, and solution correctness in allocating limited resources.

