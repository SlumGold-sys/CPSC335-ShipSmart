CPSC 335 Final Project Report 
1. Team and Project 
● Project option: ShipSmart  
● Student A (Parts 1, 2, 3, 7): Eddie Perez 
● Student B (Parts 4, 5, 6): Chase Okoorian 
● Why we chose this project (2-3 sentences):  
2. Links 
● Live app (Streamlit Community Cloud):  
●  https://cpsc335-shipsmart-yevi4jhvw6rbbmxihnkaow.streamlit.app/ 
● GitHub repository:  
● https://github.com/SlumGold-sys/CPSC335-ShipSmart 
3. Self-Check Result 
 
4. Big-O Complexity Table 
 
Part Function Time 
Complexity 
Explanation (One sentence) 
1 build_index O(n) expected It scans n records once and uses 
Python dict and set hash lookups/
insertions that run in O(1) expected 
time. 
2 merge_sort O(n log n) It recursively splits the list in half 
across  levels and merges all n log2
𝑛
items in O(n) linear time per level  
2 lower_bound O(log n) Binary search compares the 
midpoint against target and cuts the 
remaining [lo, hi) search range in 
half on every iteration 
3 MinHeap.push / pop O(log n) A binary heap of n items has height | 
 |, so bubbling up on push or log2
𝑛
bubbling down on pop makes at 
most  swaps log2
𝑛
4 greedy_select O(n log n) Sorting the n orders by value-to
weight ratio with merge_sort takes 
O(n log n), which dominates the 
single O(n) linear packing loop 
5 dp_select O(n x C) It fills an (n + 1) x (C + 1) table in 
O(1) per cell (where C is van 
capacity), then backtracks through n 
rows in O(n) time. 
Part Function Time 
Complexity 
Explanation (One sentence) 
6 bfs_reachable O(V + E) nqueues each reachable zoneat 
most once and inspects each 
undirected road edge at most twice  
6 dijkstra O((V+E)log V) Each edge relaxation pushes at 
most one entry into MinHeaBreadth
first searchep in O(log V) time, and 
skipping stale heap entries ensures 
each vertex is expanded once 
6 mst_kruskal O(E log E) Sorting all E edges by cost with 
merge_sort takes O(E log E) which 
dominates the near-constant O(a(V) 
union-find operations per edge. 
7 kmp_search O(n+m) It builds the failure table for the 
length-m pattern in O(m) time and 
scans the length-n text once without 
moving the text pointer backward. 
8 tour_brute_force O(n x n!) It checks all n! Permutations of the n 
stops and spends O(n) time 
summing the route cost for each 
permutation. 
8 tour_heuristic  O(n^2) ≈ Nearest neighbor builds an initial 
tour in O(n^2) time by scanning 
unvisited stops, and each 2-opt pass 
tests O(n^2) segment reversals until 
no shorter tour is found. 
Variable 
key 
n = number of records/
items/stops(or text 
length in Part 7) 
m = pattern 
length in 
kmp_search 
C = integer van weight capacity in 
dp_select 
 V, E = number of map 
locations (vertices) 
and road links(edges) 
in part 6 
  
5. Doubling Test (Speed Report Tab) 
● What ratio do you see when n doubles? 
The runtime ratio ranges between 1.98 and 2.26, centering tightly at 2.14, 2.15 
● Does it match your Big-O? If not, why might that be? 
The speed report shows an almost exact match with the 2.14, 2.15 for our merge_sort 
O(n log n) growth where the 1.98 and 2.26 can account for normal CPU/Python timing noise. 
● What ratio do you see when n doubles? 
The runtime ratio ranges from 1.93 to 2.2, falling mainly around 2.0 at our larger input sizes. 
● Does it match your Big-O? If not, why might that be? 
Yes, because kmp_search runs in O(n+m) time and the pattern length m stays small and 
fixed while the text length n doubles and the rune grows linearly as O(n). 
6. Greedy vs. Dynamic Programming 
Settings tested: Express van weight limit of 48 kg, considering the top 15 
candidate orders from the priority list. 
Greedy(greedy_select):  
6 orders packed; Total Delivery value = 238, and 42kg of 48 kg (6kg wasted) 
Dynamic Programming(dp_select):  
5 orders packed; Total Delivery value = 273, and 48kg of 48kg (0kg wasted) 
Why Greedy’s Choice was worse: 
Both Algorithms selected the same four highest-ratio orders first (SS-618012, 
SS-921057, SS-648395, SS-570299), which totaled 22kg and 184 Delivery value, leaving 
26kg of space in the van.   
At that point, greedy went straight for the next highest value per kg item (SS-474604, 
14kg, value 49, ratio 3.5/kg), which edged out (SS-458902, 26kg, value 89, ratio 3.42/kg). 
committing to SS-474604 then left only 12kg in the van,  causing remaining mid-to-large orders 
to be skipped for only packages small enough to fit in the leftover 12kg such as (SS-379187) 
which then leaves 6kg of dead space. 
Because packages cannot be split (0/1 knapsack), dynamic programming evaluated 
every capacity up to 48kg, skipped SS-474604 and placed SS-458902 directly into the 
remaining 26kg slot even though it had a lower ratio, it filled the van 48kg/48kg beating greedy’s 
choice by +35 delivery value. 
7. The NP-Hard Part 
● Up to how many stops does brute force finish in under 5 seconds on your laptop? 
On my laptop, tour_brute_force finished in under 5 seconds for up to 9 stops (1.018s); adding a 
10th stop multiplies the work by 10, to 10! = 3,628,800 orders, which exceeds 5 seconds and is 
automatically disabled as “too slow” in the app. 
● In one example, how far was the heuristic from the exact answer? 
With 9 stops selected (Imperial Hwy Shops, College Park, Hillcrest, Sunset Row, Northpoint, 
Harbor Plaza, Westgate, Downtown Lofts, and Pioneer Apartments) starting and ending at 
SoCal Fulfillment Center, exact brute force found a shortest tour of 109 minutes. Our nearest
neighbor + 2-opt heuristic also found a tour of 109 minutes—a difference of 0 minutes (0.0% 
from optimal).  
● In 2-3 sentences: why can't we use brute force for 50 stops? 
Brute force checks every possible ordering of the stops, and its runtime grows factorially as O(n 
x n!) for 50 stops, there are 50! Possible tours; even a supercomputer testing trillions of routes 
per second would need trillions of times longer than the age of the universe to finish. 
8. Limitations 
1. Static road weights and no delivery deadlines in route optimization: ShipSmart's 
simulated city map uses fixed, undirected travel times across 18 locations and 34 road 
links—it ignores one-way streets, real-time traffic congestion, and package drop-off 
times at each stop. In addition, the Part 8 route optimizer minimizes total loop drive time 
without enforcing individual order deadlines or time windows, meaning the shortest loop 
could still deliver an urgent express order late. 
2. Single-van, weight-only batch planning: Parts 4, 5, and 8 optimize packing and routing 
for only one van from a fixed batch of simulated orders, and they constrain capacity 
strictly by weight (kg). A real same-day fulfillment center has to account for physical 
package volume/dimensions (and fragile-stacking limits), coordinate an entire multi-van 
fleet simultaneously (the Vehicle Routing Problem), and dynamically re-route as new 
orders arrive mid-shift.
