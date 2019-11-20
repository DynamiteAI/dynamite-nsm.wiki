The Dynamite Toolset, provides, at the highest level the following functions:

1. Agent Installation and Management
2. Monitor Installation and Management

## Agent vs Monitor

In the context of this documentation, the `agent` is responsible for monitoring traffic on one or more network interfaces, performing some initial analysis, and forwarding these events on to a LogStash collector. `Monitors` on the other hand combine LogStash, ElasticSearch, and Kibana into a single instance, and receive traffic from the agents.

Dynamite NSM is also capable of deploying the various `monitor` components on multiple hardware instances. This provides a methodology for scaling horizontally and may be required as the burden of traffic becomes too much for a single instance.

## Prerequisites

- Check to see your [operating system](Supported-Operating-Systems) is supported.
- Ensure you have at least `Python 2.7.1` installed.
- Ensure you have the corresponding version of [pip](https://www.w3schools.com/python/python_pip.asp) installed.

## Installation

1. Install using Python pip tool. Note that `root` access is required, as this command requires the ability to make system changes. `sudo pip install dynamite-nsm`
2. Confirm the installation was successful `sudo dynamite -h`

## Usage

The Dynamite Toolset is documented [here](Dynamite-Toolset-Usage).