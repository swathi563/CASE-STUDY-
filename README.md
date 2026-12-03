## Cloud Computing Calculations
This README presents five worked problems on encryption time, CPU utilization, network throughput, energy efficiency, and virtual machine (VM) capacity.

## Problem 1 — Encryption Time Calculation
A company uses AES-256 to encrypt data before uploading it to the cloud. It takes 0.05 seconds to encrypt 1 MB. How long will it take to encrypt 2 TB?

# Solution:

Using decimal units, 1 TB = 1,000,000 MB.

Data size = 2 × 1,000,000 = 2,000,000 MB
Encryption time = Data size × Time per MB
                = 2,000,000 × 0.05
                = 100,000 seconds
# Answer — It takes 27 hours, 46 minutes, and 40 seconds to encrypt 2 TB.

If your course uses 1,024 at each conversion step, the encryption time is 2 × 1,024 × 1,024 × 0.05 = 104,857.6 seconds, or approximately 29 hours, 7 minutes, and 38 seconds.

## Problem 2 — CPU Utilization Efficiency
A VM is allocated 8 vCPUs and uses 5.5 vCPUs on average. What is its CPU utilization efficiency?

# Solution:
CPU utilization = (Average vCPUs used ÷ Allocated vCPUs) × 100
                = (5.5 ÷ 8) × 100
                = 68.75%
# Answer — The VM uses 68.75% of its allocated CPU capacity on average.

## Problem 3 — Network Throughput Efficiency
A cloud server has a maximum bandwidth of 1 Gbps and uses 600 Mbps during peak hours. What is its network throughput efficiency?

 # Solution:
Convert the maximum bandwidth to the same unit as the actual throughput. 1 Gbps = 1,000 Mbps.

Network throughput efficiency = (Actual throughput ÷ Maximum bandwidth) × 100
                              = (600 ÷ 1,000) × 100
                              = 60%
# Answer — The server uses 60% of its maximum bandwidth during peak hours.

## Problem 4 — Energy Efficiency
Two cloud setups process the same workload. Setup A uses 500 W for 2 hours, and Setup B uses 300 W for 3.5 hours. Which setup is more energy-efficient?

# Solution:
Energy consumed (Wh) = Power (W) × Time (h)

Setup	Power	Time	Energy consumed
A	500 W	2 h	500 × 2 = 1,000 Wh
B	300 W	3.5 h	300 × 3.5 = 1,050 Wh
# Answer — Setup A is more energy-efficient because it uses 50 Wh less to complete the same workload.

## Problem 5 — Maximum VM Capacity at 75% CPU Utilization
A physical server has 16 CPU cores. Each VM uses 2 cores, and the target CPU utilization is 75%. How many VMs can the server host at this target?

 # Solution:
CPU cores available at the target = 16 × 0.75 = 12 cores
Maximum number of VMs = Available cores ÷ Cores per VM
                      = 12 ÷ 2
                      = 6 VMs
# Answer — The server can host 6 VMs at the 75% CPU utilization target.
