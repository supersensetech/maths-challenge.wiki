This page will help you understand the structure and meaning of the dataset.

## Overview
The radar in the Grand Arcade measures motion events, capturing when people move through a space. It does not record individuals, identities, or any personal information. Each reading represents a small amount of detected movement at a point in time, creating a simple measure of how busy the arcade feels.

## Structure
The dataset is recorded at regular intervals (for example, every minute) and contains the following columns:
* Timestamp – the date and time of the reading
* Activity count – a measure of motion detected during that interval

## Coverage
The data spans several months, collected continuously, with one row per time interval (e.g. every minute or five minutes). You may see some gaps, zeros, or spikes — these reflect natural variation, quiet periods, or occasional downtime.

## Notes
This is real data so there may be short periods of downtime or unusual spikes. Treat these as part of the real-world data cleaning process.

## Data Ethics
No personal data is collected. The radar only measures movement, not people, ensuring the dataset remains entirely anonymous and privacy-preserving.