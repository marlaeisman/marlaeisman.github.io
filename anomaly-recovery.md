---
layout: default
title: "Online Anomaly Recovery from Memory for Robotic Systems"
permalink: /anomaly-recovery/
# Your reflection on this project; leave empty to hide the section
reflection: |
---

# Online Anomaly Recovery from Memory (2026– )

**Paper:** "Efficient Online Anomaly Recovery from Memory for Robotic Systems." **M. Eisman**\*, S. Cao\*, F. Borrelli. *Under review, RSS 2027.* (\*equal contribution)

**Keywords:** model predictive control · anomaly detection · fault-tolerant control · certified recovery · learning from experience · Unitree Go2W

<img src="/images/anomaly_overview.png" alt="Recovery loop: the monitor watches the robot and MPC, inference picks a behavior from the library, and a certificate checks it before it is deployed" width="100%" style="height:auto;" />

### Problem

An MPC on a deployed robot rests on design-time assumptions: its state estimate is current, its reference is feasible, and its model predicts how the robot responds. Anomalies like localization lag, sensor dropout or a weak motor break those assumptions, often in ways nobody planned for.

### Approach

- **Monitor:** one check per assumption, calibrated on normal operation only.
- **Recover from memory:** the anomaly is matched against past ones to pick a recovery behavior, and the system remembers what worked when it meets something new.
- **Certify before acting:** every behavior is verified in closed-loop rollouts before it reaches the robot. If none holds, the robot slows down or stops safely.

### Results (simulation calibrated to the Go2W)

- Detected 95% of failures with zero false alarms.
- Rescued 45% of failed runs, against 13% for refitting the full model, and cut unsafe runs by 57%.
- The right behavior is usually found on the first try.

<img src="/images/anomaly_trace.png" alt="Lateral error and speed after 0.6 s of latency appears: the baseline MPC leaves the corridor while the proposed method detects, slows, tests a fix and continues" width="100%" style="height:auto;" />

*0.6 s of latency appears at t = 0. The baseline MPC leaves the corridor. Our method detects the anomaly, slows down, tests a fix and continues at a certified speed.*

Hardware experiments on the Go2W are next.

**Stack:** Python, MuJoCo, qpOASES.

Related: [Go2W research platform]({{ '/go2w-platform/' | relative_url }}) · [RACER]({{ '/racer/' | relative_url }})

{% include reflection.html %}
