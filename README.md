# Network Topology Design, Connectivity Testing, and Delay Budget Analysis

## Project overview
This repository contains the Cisco Packet Tracer topology, technical report, presentation, and a Python notebook documenting the recorded connectivity results and an illustrative delay-budget calculation.

## Project results
- Ping from PC0 to `192.168.1.100`: 20 packets sent, 20 received, 0% packet loss.
- Traceroute to `192.168.1.100`: destination reached in one hop.
- HTTP test: `http://192.168.1.100` opened successfully.

## Delay-budget note
The notebook calculates an illustrative total of **0.2205 ms** using assumed values: 1,500-byte packet, 100 Mbps link, 100 m cable, propagation speed of 2 × 10^8 m/s, and 100 μs assumed interface delay. This is **not a measured end-to-end delay**. The assumptions should be clearly stated in any presentation or report.

## Repository structure
- `technical-report/`: editable DOCX and PDF report.
- `presentation/`: PPTX slides and, if available, PDF export.
- `packet-tracer/`: original `.pkt` topology file.
- `screenshots/`: place original topology, Ping, Traceroute, and browser screenshots here.
- `logs/`: text summary of test results.
- `network_analysis.ipynb`: reproducible calculation notebook.

## Open in Google Colab
After pushing this repository to GitHub, open:
`https://colab.research.google.com/github/zuliarifin100819-creator/network-topology-delay-budget/blob/main/network_analysis.ipynb`

## Author
Zuli Arifin

## Important
Verify IP addresses and interface/link settings against the final Packet Tracer file before submission. Do not present assumed delay values as measured network performance.
