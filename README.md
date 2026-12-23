![image_alt](https://github.com/Himavarshini-07/KLH_CSE_Y25_2026-27_CNNP_S1_team-no-2_WIFI-Latency/blob/main/Wired%20and%20Wireless%20Latency%20Comparison.png?raw=true)


# 🌐 Wired Ethernet and Wi-Fi Latency Comparison
### An Experimental Study of Network Delay, Stability, Jitter and Packet Loss

<p align="center">
  <strong>Measuring • Comparing • Visualizing • Understanding Network Performance</strong>
</p>

---

## 1. Project Overview

**Project Name:** Wired Ethernet and Wi-Fi Latency Comparison  
**Project Type:** Computer Networks – Experimental Measurement and Analysis  
**Academic Year:** 2026–2027

This project compares the latency and stability of two common ways of connecting a computer to a network: wired Ethernet and wireless Wi-Fi. Measurements are collected from the same computer to the same destination, using repeated ping tests under as similar conditions as possible.

The project focuses on measured network behaviour rather than assuming that one connection type is always faster. The collected results are saved in CSV format and analysed with Python. Tables and graphs are used to compare round-trip time, average latency, minimum and maximum latency, jitter and packet loss.

> **Important measurement note:** The primary comparison is based on the team's own Ethernet and Wi-Fi ping measurements. A public Kaggle internet-speed dataset may be explored as supporting context, but unless its records explicitly identify the access medium and measurement method, it cannot be treated as direct Ethernet-versus-Wi-Fi evidence.

## 2. Team Members

| Team Member | Roll Number | Proposed Main Responsibility |
|---|---|---|
| Hima Varshini | 2520030141 | Network experiment design, ping-test implementation and primary data collection |
| Siri Chandana | 2520030142 | CSV data processing, latency calculations, statistical analysis and visualizations |
| Sai Pranathi | 2520030442 | Project integration, testing, documentation, GitHub repository and presentation |

*The role division above is a proposed work plan. The team can update it to reflect the work each member actually completes.*

## 3. Abstract

The performance of computer networks is essential for online communication, cloud services, video conferencing, gaming and other real-time applications. Wired Ethernet and wireless Wi-Fi are two common technologies used to connect devices to local area networks. Ethernet uses a physical cable, while Wi-Fi transmits data through radio waves and provides mobility.

This project, **“Wired Ethernet and Wi-Fi Latency Comparison,”** aims to experimentally compare the latency and stability of both connection types under controlled network conditions. Round-Trip Time (RTT), average latency, minimum and maximum latency, jitter and packet loss will be measured. The primary dataset will be collected by conducting repeated ping tests from the same computer to the same destination using Ethernet and Wi-Fi separately. The measurements will be stored in a CSV file and analysed using Python libraries such as Pandas and Matplotlib.

A publicly available Kaggle internet-speed dataset may be used as supporting data for general internet-performance exploration. However, its records do not necessarily label the access medium as Ethernet or Wi-Fi, so it will not replace the project's own controlled measurements. The results will be presented using tables and graphs to identify which connection provides lower and more consistent latency in the tested environment.

## 4. Problem Statement

Users may experience different network response times when connected through Ethernet and Wi-Fi. However, choosing between the two based only on general assumptions does not show how they perform in a particular environment.

The project addresses this by collecting repeated measurements from the same computer to the same destination over each connection type, calculating important latency and stability metrics, and comparing the results using a consistent methodology.

## 5. Objectives

- Measure network Round-Trip Time (RTT) using repeated ping tests.
- Compare Ethernet and Wi-Fi under similar test conditions.
- Calculate average, minimum and maximum latency.
- Estimate jitter to understand variation in delay.
- Measure packet loss during each test.
- Store raw measurements in an organized CSV dataset.
- Use Python to clean, process and analyse the collected data.
- Create graphs and tables that make the comparison easy to understand.
- Identify the limitations of the experiment and explain the results using network concepts.

## 6. Technologies and Tools Used

| Technology / Tool | Purpose |
|---|---|
| Python | Data collection support, processing and analysis |
| Ping utility | Sends test packets and records RTT and packet loss |
| Pandas | Reads, organizes and analyses CSV data |
| Matplotlib | Creates comparison graphs |
| CSV | Stores the primary experimental measurements |
| Jupyter Notebook / VS Code | Development and analysis environment |
| Git and GitHub | Version control and project collaboration |
| Kaggle dataset | Supporting exploration of general internet-performance data |

*The final tool list should be updated to match the software and libraries actually used in the implementation.*

## 7. Network Parameters Measured

| Parameter | Meaning | Why It Matters |
|---|---|---|
| Round-Trip Time (RTT) | Time taken for a test packet to reach the destination and for its reply to return | Shows the measured response delay |
| Average Latency | Mean of the successful RTT measurements | Gives the typical response time |
| Minimum Latency | Lowest successful RTT | Shows the lowest observed delay |
| Maximum Latency | Highest successful RTT | Shows the highest observed delay |
| Jitter | Variation in delay between measurements | Helps describe connection consistency |
| Packet Loss | Percentage of sent test packets that do not receive a reply | Indicates packet delivery problems during the test |

**Measurement definitions used in the analysis**

- Average RTT = Sum of successful RTT values / Number of successful replies
- Packet Loss (%) = (Lost packets / Sent packets) × 100
- Jitter can be estimated as the mean absolute difference between consecutive successful RTT measurements. The exact method used must be stated in the report.

Minimum, maximum and average RTT are calculated from successful replies. Lost packets are counted separately; they must not be silently treated as zero-millisecond replies.

## 8. Project Methodology

The project follows a repeatable experimental process:

1. Select a destination that responds consistently to ping.
2. Use the same computer and destination for both connection types.
3. Connect the computer through Ethernet and run a fixed number of ping tests.
4. Save the timestamp, connection type, destination, sequence number and RTT or timeout result.
5. Disconnect Ethernet and connect through Wi-Fi.
6. Repeat the test using the same destination, packet count and test settings.
7. Store both sets of results in the primary CSV dataset.
8. Use Python and Pandas to process the measurements.
9. Calculate latency statistics, jitter and packet loss separately for each connection.
10. Generate graphs and compare the observed results.

### Experiment Flow

```text
        Select Test Destination
                  |
                  v
       Fix Ping Count and Settings
                  |
          +-------+-------+
          |               |
          v               v
     Ethernet Test     Wi-Fi Test
          |               |
          v               v
     Save Results      Save Results
          |               |
          +-------+-------+
                  |
                  v
          Combine CSV Data
                  |
                  v
        Python Data Analysis
                  |
                  v
      Calculate RTT, Jitter,
       and Packet Loss
                  |
                  v
        Generate Graphs
                  |
                  v
       Compare and Conclude
```

## 9. Experimental Conditions and Fair Comparison

For a meaningful comparison, the team should keep the following conditions as consistent as possible:

- Use the same computer for both tests.
- Ping the same destination from both connection types.
- Keep the packet count, packet size and interval the same.
- Conduct the tests close together in time.
- Avoid large downloads, uploads or background network activity during testing.
- Record the date, time, connection type and test settings.
- Repeat the experiment if results appear unusual.
- Record relevant conditions such as Wi-Fi signal strength and whether the computer is connected to the same router.

**Limitations to consider:** Internet congestion, destination-server load, router behaviour, Wi-Fi interference, signal strength and background traffic can affect results. A ping test measures the round-trip response to the selected destination; it does not by itself measure total application performance or prove that the access technology alone caused every observed difference.

## 10. Project Folder Structure

The following is the proposed repository structure. Files can be added as implementation progresses.

```text
Wired-Ethernet-WiFi-Latency-Comparison/
│
├── README.md
│
├── data/
│   ├── raw/
│   │   ├── ethernet_ping.csv
│   │   └── wifi_ping.csv
│   │
│   ├── processed/
│   │   └── latency_comparison.csv
│   │
│   └── supporting/
│       └── kaggle_dataset/
│
├── src/
│   ├── ping_test.py
│   ├── data_collection.py
│   ├── data_processing.py
│   ├── metrics.py
│   └── visualization.py
│
├── notebooks/
│   └── latency_analysis.ipynb
│
├── results/
│   ├── graphs/
│   │   ├── average_latency.png
│   │   ├── latency_distribution.png
│   │   ├── jitter_comparison.png
│   │   └── packet_loss_comparison.png
│   │
│   └── summary/
│       └── comparison_summary.csv
│
├── docs/
│   ├── abstract.docx
│   ├── project_report.docx
│   └── methodology.md
│
├── tests/
│   └── test_metrics.py
│
├── requirements.txt
└── .gitignore
```

### Folder and File Description

| Folder / File | Purpose |
|---|---|
| `data/raw/` | Original ping-test results for Ethernet and Wi-Fi |
| `data/processed/` | Cleaned and combined measurements |
| `data/supporting/` | Supporting public dataset, if used |
| `src/` | Python scripts for testing, processing, calculations and plotting |
| `notebooks/` | Exploratory analysis and experiment observations |
| `results/graphs/` | Generated comparison charts |
| `results/summary/` | Summary tables and calculated results |
| `docs/` | Abstract, report and methodology documentation |
| `tests/` | Tests for metric calculations |
| `requirements.txt` | Python package dependencies |
| `.gitignore` | Files and folders excluded from Git tracking |

## 11. Primary Dataset Format

The primary dataset should contain one record for each ping attempt. A suggested CSV format is:

| Column | Description |
|---|---|
| `timestamp` | Date and time of the ping attempt |
| `connection_type` | `Ethernet` or `Wi-Fi` |
| `destination` | Hostname or IP address tested |
| `sequence_number` | Ping packet sequence number |
| `rtt_ms` | RTT in milliseconds; blank for a timeout |
| `packet_status` | `Success` or `Timeout` |

Example structure (illustrative values only):

```csv
timestamp,connection_type,destination,sequence_number,rtt_ms,packet_status
2026-12-20 10:00:01,Ethernet,example.com,1,8.4,Success
2026-12-20 10:00:02,Ethernet,example.com,2,9.1,Success
2026-12-20 10:05:01,Wi-Fi,example.com,1,15.7,Success
2026-12-20 10:05:02,Wi-Fi,example.com,2,,Timeout
```

The example rows are only to explain the format; they are not actual experimental findings.

### Supporting Kaggle Dataset

A publicly available Kaggle internet-speed dataset may be used to explore general internet-performance patterns. Before analysis, the team should inspect its column names, units, source, collection method and whether it identifies Ethernet or Wi-Fi. If the connection type is not recorded, the dataset must be described as supporting context only—not as direct evidence in the Ethernet-versus-Wi-Fi comparison.

## 12. Data Analysis and Visualizations

Python analysis will be used to summarize the primary measurements.

Planned visualizations:

- **Average Latency Comparison:** Compares the average RTT for Ethernet and Wi-Fi.
- **Minimum and Maximum RTT:** Shows the observed latency range.
- **Latency Distribution:** Helps identify variation and unusually high delays.
- **Jitter Comparison:** Compares the variation in consecutive RTT measurements.
- **Packet Loss Comparison:** Displays the percentage of test packets that did not receive replies.

The final report should include the actual measured values, test conditions and graphs. No result should be added before it has been collected and checked.

## 13. Syllabus Mapping – CO1 to CO6

The project connects network theory with practical measurement. The mapping below distinguishes direct implementation from concepts that can be discussed as supporting theory.

| Course Outcome | Relevant Syllabus Concepts | Connection to This Project |
|---|---|---|
| **CO1 – The Network as a Measured System** | Delay components, RTT, jitter, loss, baselines, measurement methodology, utilization and queueing delay | **Strong connection:** Collects RTT measurements, calculates latency and jitter, observes packet loss, establishes a baseline and compares results. |
| **CO2 – Being the Stack** | Sockets and system calls, TCP and UDP, retransmission, timeouts, DNS and application round trips | **Supporting connection:** Uses ping as a network diagnostic tool and discusses request/reply behaviour, timeouts and the role of the protocol stack. A full TCP socket or HTTP implementation is outside the basic experiment unless added. |
| **CO3 – Addressing, Routing and Internetworking** | IP addressing, routing, ARP, NAT, route selection and IPv6 | **Supporting connection:** Uses a destination IP or hostname and discusses how addressing and routing affect the path taken by test packets. The project does not implement a routing protocol or network address plan. |
| **CO4 – Below the IP Address** | Ethernet frames, MAC learning, VLANs, RF link budget, CSMA/CA, SNR, Wi-Fi bands and airtime | **Strong conceptual connection:** Compares wired Ethernet with wireless Wi-Fi and explains how physical media, wireless interference, signal strength and shared airtime can influence observed performance. |
| **CO5 – Running What You Built** | Troubleshooting methodology, observability, evidence, Python, automation and verification | **Practical connection:** Uses repeatable tests, records evidence in CSV, analyses measurements with Python and documents test conditions and limitations. |
| **CO6 – Predictability: Real-time, Multicast and QoS** | Jitter, playout buffers, queue disciplines, DiffServ and end-to-end delay budget | **Supporting connection:** Explains why latency variation and packet loss matter to real-time applications such as video calls, voice communication and online gaming. QoS configuration is not part of the basic implementation. |

### CO Coverage Summary

- **Direct experimental coverage:** CO1
- **Direct technology comparison and conceptual coverage:** CO4
- **Practical workflow and analysis coverage:** CO5
- **Supporting networking concepts:** CO2 and CO3
- **Real-time performance interpretation:** CO6

This mapping describes the scope of the proposed project; it does not claim that every topic in the six course outcomes is implemented.

## 14. Setup Instructions

### Prerequisites

- Python 3 installed on the system.
- VS Code, Jupyter Notebook or another Python editor.
- A working Ethernet connection and a Wi-Fi connection.
- Permission to run network diagnostic commands, where required.

### Installation

1. Clone or download the repository.
2. Open the project folder in VS Code or another Python environment.
3. Create and activate a virtual environment (recommended).
4. Install the required Python packages.

```bash
python -m venv .venv
```

Windows:

```bash
.venv\Scripts\activate
```

Linux / macOS:

```bash
source .venv/bin/activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Suggested initial `requirements.txt`:

```text
pandas
matplotlib
jupyter
```

### Running the Project

The exact commands depend on the final script names and implementation. A typical workflow will be:

1. Connect using Ethernet.
2. Run the ping-test/data-collection script and save the results.
3. Connect using Wi-Fi.
4. Run the same test settings and save the results.
5. Run the data-processing and metrics scripts.
6. Run the visualization script or open the analysis notebook.
7. Review the generated tables and graphs.

Example command pattern (update to match the completed code):

```bash
python src/data_collection.py
python src/data_processing.py
python src/visualization.py
```

## 15. Testing and Validation

| Test | Purpose | Expected Check |
|---|---|---|
| Ethernet ping test | Collect wired measurements | RTT or timeout is recorded for each attempt |
| Wi-Fi ping test | Collect wireless measurements | RTT or timeout is recorded for each attempt |
| Same destination test | Keep the comparison consistent | Both connection types use the same target |
| Packet-loss calculation | Validate lost-packet percentage | Lost and sent packet counts are handled correctly |
| Average RTT calculation | Check the mean of successful replies | Matches a manually calculated sample |
| Jitter calculation | Check delay variation | Matches the documented jitter formula |
| CSV validation | Check saved records | Required columns and valid statuses are present |
| Graph validation | Check generated charts | Labels, units and connection types are correct |

## 16. Expected Results

The project is expected to produce:

- Separate raw measurement files for Ethernet and Wi-Fi.
- A processed dataset containing the recorded test results.
- A summary of average, minimum and maximum RTT.
- Jitter and packet-loss calculations.
- Graphs comparing the measured performance of both connection types.
- An evidence-based conclusion for the tested network environment.

**The project does not assume in advance that Ethernet will always have lower latency.** The final conclusion will be based on the collected measurements. Results may differ across routers, devices, signal conditions, destinations and network loads.

## 17. Current Phase Status

Update this table as the team completes each activity.

| Phase | Activity | Status |
|---|---|---|
| 1 | Topic selection | Planned / Update |
| 2 | Problem statement and objectives | Planned / Update |
| 3 | Study of latency, RTT, jitter and packet loss | Planned / Update |
| 4 | Experimental methodology design | Planned / Update |
| 5 | Folder structure and repository setup | Planned / Update |
| 6 | Ethernet ping-test implementation | Planned / Update |
| 7 | Wi-Fi ping-test implementation | Planned / Update |
| 8 | Primary dataset collection | Planned / Update |
| 9 | Data processing and metric calculations | Planned / Update |
| 10 | Graphs and comparison analysis | Planned / Update |
| 11 | Testing and validation | Planned / Update |
| 12 | Report and README documentation | Planned / Update |
| 13 | Final demonstration and presentation | Planned / Update |

*Replace each status with Not Started, In Progress or Completed according to the team's actual progress. Do not mark an activity completed until it has been done and verified.*

## 18. Team Work Division

### Member 1 – Hima Varshini
**Network Experiment Design and Data Collection**

- Study the project problem and define the experiment.
- Identify a suitable ping destination.
- Decide the ping count, packet size and interval.
- Conduct Ethernet ping tests.
- Conduct Wi-Fi ping tests using the same settings.
- Save raw measurements in CSV format.
- Record experiment conditions and observations.
- Explain the network measurement process.

### Member 2 – Siri Chandana
**Data Processing, Metrics and Visualization**

- Inspect and organize the collected CSV files.
- Clean and validate the measurement records.
- Calculate average, minimum and maximum RTT.
- Calculate jitter using the documented method.
- Calculate packet-loss percentage.
- Use Pandas for data analysis.
- Create graphs using Matplotlib.
- Compare and interpret the measured results.

### Member 3 – Sai Pranathi
**Integration, Testing, Documentation and Presentation**

- Organize the project folders and files.
- Integrate the data collection and analysis workflow.
- Check that scripts run correctly.
- Validate sample calculations and output graphs.
- Maintain the GitHub repository and project updates.
- Prepare the project report and README documentation.
- Prepare the presentation and final demonstration.
- Explain the project workflow, findings and limitations.

### Shared Team Responsibilities

All three members will participate in:

- Understanding Ethernet, Wi-Fi and network latency concepts.
- Reviewing the experimental methodology.
- Discussing the results and checking conclusions.
- Preparing for the final project demonstration and questions.

## 19. Applications

The concepts explored in this project are relevant to:

- Online gaming and interactive applications.
- Video conferencing and voice calls.
- Cloud applications and remote access.
- Online classes and virtual meetings.
- Network troubleshooting.
- Real-time monitoring and communication systems.

## 20. Advantages

- Uses actual measurements from the team's test environment.
- Compares two widely used network access technologies.
- Studies more than average latency by including jitter and packet loss.
- Stores results in a reusable CSV format.
- Uses Python for repeatable data analysis.
- Presents findings through easy-to-understand graphs.
- Connects computer-network theory with practical experimentation.

## 21. Limitations

- Results apply to the tested device, network, destination and time period.
- Wi-Fi performance can change with distance, obstacles and interference.
- Ping replies may be filtered or deprioritized by some destinations.
- Background traffic and network congestion can affect measurements.
- A ping test does not represent every type of application traffic.
- A supporting public dataset may not identify whether a record came from Ethernet or Wi-Fi.
- The basic project does not configure VLANs, routing protocols or QoS policies.

## 22. Future Scope

- Repeat measurements at different times and under different network loads.
- Compare multiple Wi-Fi bands and signal-strength levels.
- Study latency at different distances from the wireless router.
- Add TCP-based tests to compare application-level response behaviour.
- Build a simple dashboard for live or repeated measurement summaries.
- Extend the experiment to multiple devices and destinations.
- Explore QoS settings and their effect on real-time traffic.
- Automate data collection and report generation.

## 23. Conclusion

The **Wired Ethernet and Wi-Fi Latency Comparison** project provides a practical way to study network delay and stability through real measurements. By conducting repeated ping tests from the same computer to the same destination, the project aims to make the comparison more consistent. RTT, average latency, minimum and maximum latency, jitter and packet loss are analysed using Python, Pandas and Matplotlib.

The project connects theoretical concepts from computer networks with an experimental workflow involving measurement, data collection, analysis, visualization and troubleshooting. Its final conclusion will be based on the team's recorded results and the conditions under which the tests were performed.

## 24. References

- Course syllabus: Computer Networks – CO1 to CO6.
- Python Documentation – https://docs.python.org/3/
- Pandas Documentation – https://pandas.pydata.org/docs/
- Matplotlib Documentation – https://matplotlib.org/stable/
- Internet Control Message Protocol (ICMP), RFC 792 – https://www.rfc-editor.org/rfc/rfc792
- Internet Protocol (IP), RFC 791 – https://www.rfc-editor.org/rfc/rfc791
- IEEE 802.3 Ethernet standards – IEEE 802.3 Working Group.
- IEEE 802.11 Wireless LAN standards – IEEE 802.11 Working Group.
- Kaggle – Public internet-speed dataset selected by the project team (add the exact dataset title and URL after selection).

---

## 25. Poster
![image_alt](https://github.com/Himavarshini-07/KLH_CSE_Y25_2026-27_CNNP_S1_team-no-2_WIFI-Latency/blob/main/Wired%20Ethernet%20vs%20Wi%E2%80%91Fi%20Latency%20Study.png?raw=true)

<p align="center">
  <strong>Wired Ethernet and Wi-Fi Latency Comparison</strong><br>
  <sub>Measure the delay. Analyse the difference. Understand the network.</sub>
</p>
