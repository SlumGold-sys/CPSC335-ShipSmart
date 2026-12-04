# ShipSmart

Same-day delivery planner for a local fulfillment center

CPSC 335 Algorithm Engineering - Final Project (pairs). All data is simulated for learning.


# ShipSmart — Same-Day Delivery Planner

**Live App:** [Launch ShipSmart on Streamlit]https://cpsc335-shipsmart-yevi4jhvw6rbbmxihnkaow.streamlit.app/)  
**Course:** CPSC 335 – Algorithm Engineering, California State University, Fullerton

ShipSmart is an interactive Python and Streamlit web application that models end-to-end same-day package logistics for a local fulfillment center. Every algorithm in the engine (`core.py`) is implemented from scratch—without Python's built-in `sorted()`, `.sort()`, `heapq`, `bisect`, `str.find()`, or `re` shortcuts—and visualized live across interactive tables, network maps, route optimizers, and empirical runtime benchmarks.


<img width="1762" height="814" alt="image" src="https://github.com/user-attachments/assets/72e7deba-a895-45ae-93a7-7ec45f8326d4" />


---

## Algorithms & Complexity (`core.py`)

| Part | Function(s) | ShipSmart Feature | Time Complexity |
| :--- | :--- | :--- | :--- |
| **1. Hash Tables** | `build_index` | Tracking-number lookup and duplicate order detection | $O(n)$ expected |
| **2. Divide & Conquer** | `merge_sort`, `lower_bound` | Stable order sorting by time and binary search lookup | $O(n \log n)$, $O(\log n)$ |
| **3. Priority Queue** | `MinHeap` (`push`, `peek`, `pop`) | Packing queue prioritizing express orders, earliest deadline, and value | $O(\log n)$ push/pop, $O(1)$ peek |
| **4. Greedy** | `greedy_select` | Fast van loading by highest value-to-weight ratio | $O(n \log n)$ |
| **5. Dynamic Programming** | `dp_select` | 0/1 Knapsack optimal van loading (beats greedy on tight capacities) | $O(n \cdot C)$ |
| **6. Graph Algorithms** | `bfs_reachable`, `dijkstra`, `mst_kruskal` | Road-closure impact check, fastest delivery routes, cheapest road network | $O(V + E)$, $O((V + E)\log V)$, $O(E \log E)$ |
| **7. String Matching** | `kmp_search` | Scanning delivery notes for gate codes and keywords (e.g., `"fragile"`) | $O(n + m)$ |
| **8. NP-Hard (TSP)** | `tour_brute_force`, `tour_heuristic` | Exact permutation search vs. Nearest Neighbor + 2-opt delivery loop | $O(n \cdot n!)$ vs. $\approx O(n^2)$ |
| **Benchmarking** | `time_it` (Speed Report tab) | Empirical doubling tests verifying asymptotic growth rates | — |

---

## Project Structure

```text
CPSC335-ShipSmart/
├── app.py                # Interactive Streamlit web interface (all 8 tabs + Speed report)
├── core.py               # Custom algorithm engine (Parts 1–8)
├── glue.py               # Connects ShipSmart order data to core.py
├── main.py               # Terminal demo runner (`python main.py --demo`)
├── theme.py              # UI styling and layout helpers
├── check_project.py      # Automated correctness & banned-shortcut checker
├── requirements.txt      # Python dependencies
├── data/
│   └── orders.json       # Simulated fulfillment center orders and city road map
└── tests/
    └── test_core.py      # Unit tests for core.py
