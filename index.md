---
title: Overview
layout: default
nav_order: 1
---
# Energy-Efficient and Reconfigurable Wireless Networks through Hardware-Algorithm Co-Design

*NSF NeTS Medium award CNS-2504400 &nbsp;·&nbsp; New York University*

## Overview

Power consumption is one of the most fundamental constraints in the design of any
wireless system, and recent trends in wireless technology have made it particularly
urgent. New cellular systems in the millimeter wave (mmWave) bands offer massive data
rates but at the cost of staggering power consumption, driven by the need to support
large numbers of antennas at high bandwidths. At the same time, new low-power
technologies can operate in the milli-watts of power but remain limited in data rate.
As embedded and wearable systems increasingly demand high data rates for sensor and
camera data and for cloud connectivity, fundamentally new approaches are needed to
build wireless networks that are simultaneously high rate and energy efficient.

> The project seeks to develop the theory, algorithms, and design for reliable, high
> performance wireless systems built from low-power, approximate, non-linear, and noisy
> components.

The methodology rests on two principles:

- **Co-design.** Allow very low-power but approximate, noisy, or distorted processing in
  both the digital and RF hardware, and compensate for these imperfections with
  innovative communication algorithms.
- **Reconfigurability.** Adapt the power-performance trade-offs across components
  dynamically as channel, interference, and network conditions change.

If successful, the project could yield transformational gains: preliminary calculations
suggest power and range similar to current low-power Bluetooth systems, but with data
rates orders of magnitude greater.

![Target operating regime: high data rate at low power and short range](assets/images/new-regime.png)

*Approximate operating regimes of commercial wireless systems in data rate, range, and
power. Current systems operate either at high data rate and high power (WiFi, cellular)
or at low power and low data rate (Bluetooth). The project targets the new regime at the
upper left: preliminary calculations suggest a link at 20 m range and 230 Mbps at under
7 mW for the transmitter and receiver combined.*

## Research thrusts

**Thrust 1 — Design and capacity analysis of low-power RF.**
New low-power RF components, including a polar amplifier with configurable RF filtering,
a low-power injection-locked ring oscillator, and a reconfigurable LNA with adjustable
linear range and matching bandwidth. We derive fundamental capacity bounds and signaling
methods for systems with the resulting noise, non-linearity, and low-resolution
quantization, extended to include channel estimation and RF modeling errors.

**Thrust 2 — Energy-efficient communication algorithms and digital hardware.**
Low-power digital hardware via low-voltage scaling, which saves power but introduces
occasional bit flips. We extend the capacity analysis of Thrust 1 to these digital
approximations and design equalization, filtering, and decoding algorithms that
compensate for the approximations, noise, and non-linearities in both the RF and digital
hardware, with end-to-end power optimization across the two.

**Thrust 3 — Multi-user and multi-antenna systems.**
Compact low-power antenna-in-package (AiP) arrays with low-power digital processing for
beamforming and mutual coupling compensation, models and algorithms for adjacent carrier
interference, and reconfigurable components that adapt dynamic range to varying
interference conditions.

**Thrust 4 — Test circuits and experimental validation.**
Custom low-power RFIC fabrications, plus a novel low-power emulation platform that
captures RF non-linearity and noise together with digital approximation and bit-flipping,
evaluated in both link-layer and multi-user experiments.

## Products

Publications, code, and datasets from the project will be listed here as they become
available.

## Acknowledgment

This material is based upon work supported by the National Science Foundation under
award CNS-2504400. Any opinions, findings, and conclusions or recommendations expressed
in this material are those of the authors and do not necessarily reflect the views of
the National Science Foundation.
