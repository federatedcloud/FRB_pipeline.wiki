# Background
The detection of Fast Radio Bursts (FRBs) first began in 2007 when Duncan Lorimer and his student David Narkevic discovered a transient high energy burst in the archive data from a pulsar survey.  As a result, FRBs are often called Lorimer Bursts or radio transients.  It has since been discovered that these phenomena sometimes repeat, though their origin has not been explicitly discovered.  FRBs are a current area of interest to radio astronomers for continued discovery and study.

Laura Spitler discovered another FRB in Arecibo pulsar survey data during her time as a PhD student at Cornell University working with Jim Cordes and Shami Chatterjee.  She developed a modification to the PALFA2 pipeline to search for candidate single pulses within the data and calculate the modulation index to filter out candidates from RFI sources.  Her pipeline is now an established method to search for FRBs, and more methods continue to be explored.

# Purpose
A new software pipeline will be written to assist researchers in searching for single pulse candidates amongst pulsar survey data and filtering those candidates based on their desired criteria.  Previous methods used in the PALFA2 pipeline and the methods that Laura Spitler developed will be made available as part of the pipeline.  The entire process of the pipeline with be configurable by the user for each search.  Existing algorithms and user-designed algorithms will be interchangeable, and the order of process steps will be defined by the user.  Furthermore, algorithms will be able to be tuned and adjusted to ideal search criteria by the user.  These features will enable continued searches for FRBs, as well as expand the possible types of searches that can be done.




The proposed research is the provision of a data set and pipeline that can be searched, by members of PALFA and the astronomical community, for transient phenomena according to whatever templates they chose.

We will provide a pipeline to search the data, which takes as input templates for the events to be searched in the time-frequency plane, as an extension of the existing "single-pulse" search pipeline of Spitler and Cordes


# Definitions
* **Fast Radio Bursts (FRBs)** - rare astrophysical phenomena that occur as transient high energy pulses or bursts in radio astronomy data
* **Radio Frequency Interference (RFI)** - 
* **[PRESTO](https://github.com/scottransom/presto) (PulsaR Exploration and Search TOolkit)** - a software suite developed by Scott Ransom for pulsar search and analysis
* **Modulation Index** - normalized standard deviation of intensity across frequency
* **Dynamic Spectrum** - intensity as a function of time and frequency
* **psrfits** - 
* **[PALFA2 pipeline](https://github.com/federatedcloud/transients_pipeline2#transients_pipeline2)** - The PALFA project searches for radio pulsars using the Arecibo Observatory and a pipeline maintained by astronomers including Robert Wharton and Laura Spitler
* **`rsw_pipeline`** - Robert Wharton's pipeline as adapted from the [PALFA2 pipeline](https://github.com/federatedcloud/transients_pipeline2#transients_pipeline2) streamlined to search for single pulses.
* **`spitler_pipeline`** - A complete re-production of the [PALFA2 pipeline as adapted by Laura Spitler](https://github.com/federatedcloud/transients_pipeline2#transients_pipeline2), but based on the condensed [rsw_pipeline](https://github.com/federatedcloud/FRB_pipeline/tree/master/rsw_pipeline#rsw_pipeline).

# System Overview

## Aristotle Federated Cloud
This project is [one scientific use case](https://federatedcloud.org/science/usecasetransients.php) out of [eight](https://federatedcloud.org/science/index.php) that are being utilized to demonstrate the power of cloud computing for scientific research as part of the [Aristotle Federated Cloud](https://federatedcloud.org/) project.  This is a joint effort between [Cornell University CAC](https://www.cac.cornell.edu/), the [University at Buffalo CCR](https://www.buffalo.edu/ccr.html), and the [University of California Santa Barbara Department of Computer Science](https://www.cs.ucsb.edu/).  An instance of the pipeline will be hosted on Aristotle for scientists to use on existing data to search for FRBs.

## Container
The software for this pipeline, including any necessary dependencies, will be available as a single Docker container via [Docker Hub](https://hub.docker.com/).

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
* An instance of the pipeline will be hosted on Aristotle for scientists to use on existing data to search for FRBs
* All software written for the pipeline will be free and open source available on github
* The container will be available on Docker Hub

## Portability
Containerized so people can get the code easily to use elsewhere.  Cloud instance doesn't need to move.

this project is extensible to operation on data from other current telescopes, such as the Green Bank Telescope, the Jansky Very Large Array, the Parkes Observatory and others, in addition to the next generation of radio telescopes such as Meerkat and the Square Kilometer Array

## Security


## Database
The raw dataset is currently 240TB, accumulated from 210,000 on-sky "beams"; a reduction by a factor of 2 in frequency resolution and 4 in time resolution is sufficient for discovering or confirming novel transient events with existing pipelines and will allow the dataset to be reduced to 30TB, with a corresponding eightfold reduction in processing time.  Additional data will accumulate at 3-5TB per year. 

## Performance
processing a typical single 268s beam of the PALFA dataset will take 1-2 core-hours

## Reliability


## Maintainability


## Functional Requirements

* Must be written in Python 3.6
* Must be compatible with a recent version of PRESTO
* Must generate dynamic spectra for user inspection
* Must operate on standard astrophysical data so as to be compatible with data from multiple telescopes
* Must run on combined files
** explain combined files?
* Must include candidate metrics and implement them for candidate scoring
* Will write selected candidates using a threshold based on user provided specs 
* Will eliminate candidates caused by RFI 

* Must be modular
**
** 

* Must be configurable
** 
** 






