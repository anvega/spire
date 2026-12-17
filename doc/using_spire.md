# Start Using SPIRE

This page describes some options to get started with SPIRE.

## Docker Compose

* [SPIRE 101](SPIRE101.md) is an introduction to SPIRE that runs on Docker Compose

* Additional Docker Compose demos are available in the [spire-tutorials](https://github.com/spiffe/spire-tutorials) repo

## Kubernetes

* For a test cluster, start with the [Helm quickstart](https://spiffe.io/docs/latest/spire-helm-charts-hardened-about/installation/#quick-start). For production, [configure the chart for your cluster](https://spiffe.io/docs/latest/spire-helm-charts-hardened-about/installation/#production-deployment).

* To see how the SPIRE Server and Agent work together, [deploy them from individual manifests](https://spiffe.io/docs/latest/try/getting-started-k8s/).

* Additional Kubernetes demos are available in the [spire-tutorials](https://github.com/spiffe/spire-tutorials) repo

## Linux

* The SPIRE GitHub [releases](https://github.com/spiffe/spire/releases) page has download links and changelogs for each SPIRE release

* The spiffe.io [Get SPIRE](https://spiffe.io/downloads/) page has additional download options and instructions for building SPIRE yourself

* [Quickstart for Linux and macOS](https://spiffe.io/docs/latest/try/getting-started-linux-macos-x/) describes how to download and test a simple one-node installation of the SPIRE Server and Agent

## macOS

* Follow the [macOS quickstart](https://spiffe.io/docs/latest/try/getting-started-linux-macos-x/#building-spire-on-macosdarwin) to build SPIRE from source and run the server and agent locally.

## TPM

* [TPM Deployment Walkthrough](tpm_deployment_walkthrough.md) provides a comprehensive guide for deploying a redundant SPIRE cluster using TPM for node attestation.
