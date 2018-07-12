# Background


# Purpose


# Definitions
* **PRESTO** (Pulsar Exploration and Search Toolkit) - a software suite developed by Scott Ransom for pulsar search and analysis
* **Modulation Index** - normalized standard deviation of intensity across frequency
* **Dynamic Spectrum** - intensity as a function of time and frequency

# System Overview

## Aristotle Federated Cloud


## Container


## Pipeline Software
1. Set-up
* Pipeline reads a configuration file (config) provided by user
* Set up directories based on config for candidate search

2. Find and remove RFI (optional)
* Pipeline detects interference and contaminated frequency channels 
* Creates a mask that can be used to discard candidates that are RFI


3. Find Candidates
* Pipeline uses user-provided rules and specs to search for single pulses potentially caused by astrophysical sources


4. Score Candidates
* Pipeline inspects and classifies each of the found single pulse candidates
* Calculates the modulation index as a way to rank the found candidates


5. Display Candidates
* Pipeline produces dynamic spectra for user inspection

# Specific Requirements

## External Interface
How users will access it on the cloud.

## Availability
On the cloud, github, and container will be on Docker Hub.

## Portability
Containerized so people can get the code easily to use elsewhere.  Cloud instance doesn't need to move.

## Security


## Database


## Performance


## Reliability


## Maintainability


## Functional Requirements

* Will be written in Python 3.6
* Will be compatible with a recent version of PRESTO
* Will generate dynamic spectra for user inspection
* Will operate on standard astrophysical data so as to be compatible with data from multiple telescopes
* Will run on combined files
* Will include candidate metrics and implement them for candidate scoring
* Will write selected candidates using a threshold based on user provided specs 
* Will eliminate candidates caused by RFI 







