This is a collection of meeting minutes. Latest entries are in the top.

## Friday, August 28, 2020 - OMOP CDM Environment discussion
Attendees - Tom Pollard, Dima, Anna, Konstantin, Mik

GCP instance for development cannot be provided by PhysioNet, Odysseus needs to allocate funding for this in the Odysseus GCP
Dev instance can be run with manual user maintenance (access to MIMIC full dataset)
Authorization / restriction for production instance provided by PhysioNet has to take into account an automatic credential check for PhysioNet/MIMIC users (e.g. in ATLAS). Means to facilitate that have to be explored (ATLAS using PhysioNet API?).

## Monday, August 24, 2020 - Weekly requirements meeting
Attendees - Manlik, Vojtech, Andrew, Tom Pollard, Mik, Anna, Juan Banda

Dev Environment will likely be GCP => Odysseus to clarify – 1:1 Tom/Odysseus
Development of ETL logic will probably need to be done from scratch, using the learnings we can take from previous work 
How can the Google ETL Framework be employed for this 

Platform considerations must take into account openness of access and restriction by PhysionNet rules at the same time

Waveform:
Use cases: predictive analysis / multimodal research
 WFDB vs. other waveform formats:
Manlik to provide input about alternative waveform formats, collect information on github

previous information in [google drive](https://drive.google.com/drive/folders/1j-x-rwuYJr2nIs5zxCW6ST_Q-vPc1tfN)
- Former minutes
- prioritization tasks (results will go to project schedule)


## Monday, August 17, 2020 - Weekly requirements meeting
Attendees - Manlik, Vojtech, Andrew, Dave, Tom Pollard, Mik, Melanie, Anna, Benjamin

Scope - MIMIC-IV, waveform data - Discuss how to prioritize modules
- Dataset is de-identified per HIPAA, but there is sensitive information possible in the notes data
- Demo MIMIC-IV is 100 patients => Tom to provide 1st version of the generated data set

Collaboration approach for items out of original scope to be taken over by other volunteers

Create new git repo in OHDSI

Waveform – meeting on Wednesday 08/19 to discuss use cases

Volunteer tasks – RiaH => create in depth expert knowledge

Liaise with Tom for tricky questions

Particular interests / focus of group members: 
- MIMIC in a common data model so it can be used by the OMOP community and can be compared with other sources => validation of MIMIC data (Tom)
- Expand the kinds of data that are available for OMOP (e.g. waveform) (Andrew)
- Use in National CoViD collaborative 
- Device based Trial platforms
- Uniting Physionet and OHDSI
- Mapping Tufts ICU data
- Historic interest for high quality rich dataset (Vojtech)
- Advancing the OMOP CDM
- Show worth of ICU data use cases (especially waveform) in OMOP (Benjamin)
- Rescue / salvage waveform data (Manlik)

Results:
Working ETL’ed MIMIC IV dataset in OMOP CDM 
Documentation on how to apply learnings to your own environment with ICU data / work with the Physionet OMOP environment

