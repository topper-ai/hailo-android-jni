# Hailo JNI implementation example

JNI-based implementation for running neural network inference on Hailo AI accelerators.

## Overview

This repository is intented for Android users that want to add support for Hailo AI accelerators on their platform.
The repository focuses on a possible JNI-based implementation to set up the Hailo-8/10 devices and run neural networks inference. The implementation is not unique, but it mainly serves as a reference for users that have limited knowledge of JNI or Hailo AI accelerators.
A Raspberry Pi 5 platform is used to run an Android application that uses the provided JNI example to run a simple detection model.

## Prerequisites

* A Hailo-8 device
* A Raspberry Pi 5, or your own Android platform with PCIe interface and an M.2 slot available

## Platform setup

If you are interested in running the example application on an Raspberry Pi 5, please follow the [Setup Guide](docs/Raspberry_Pi5_Hailo_Android_Setup.md).
If you are using your own platform, the document above may still be useful as a reference to set up the driver and the runtime library.
