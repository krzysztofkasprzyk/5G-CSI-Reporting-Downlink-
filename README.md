# 5G NR · MIMO Channel Feedback

How does a receiver describe a MIMO channel to the base station? This MATLAB study explores downlink feedback over a tapped delay line channel using the CSI reporting example for 3GPP TS 38.214 §5.2.2.

**Technology stack** · MATLAB, 5G Toolbox, Live Editor, MIMO, TDL channel models

## How it works

A receiver needs to tell the base station how many data streams the link can carry and which precoder to use. The example evaluates channel conditions and summarizes those choices as RI, PMI and CQI. Compare two channel settings to see which feedback values change.

| Feedback | What it describes | MATLAB helper |
| --- | --- | --- |
| RI | Number of spatial layers | [Rank selection](hRISelect.m) |
| PMI | Preferred precoding matrix | [Precoder selection](hDLPMISelect.m) |
| CQI | Channel quality for link adaptation | [Quality selection](hCQISelect.m) |

## Explore the simulation

Open [the live script](NRDownlinkCSIReportingExample.mlx) in MATLAB with 5G Toolbox. Set this folder as the working directory so the helper functions are on the path. Run the sections in order and compare the reported indices when changing the channel configuration.

The [presentation script](Code%20for%20presentation%2027.05.2024.m) includes Polish commentary on the feedback process.
