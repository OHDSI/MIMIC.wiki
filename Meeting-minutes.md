This is a collection of meeting minutes. Latest entries are in the top.

## Monday, October 12, 2020 - Weekly requirements meeting
Attendees - Manlik, Dima, Mik, Anna,  Gigi, Jeff

Manlik reached out to Benjamin Moody for MIMIC IV waveform samples / files

Define process to access individual waveforms out of a collection built in OHDSI tool-set => brainstorm meeting in our next regular call (26th)

=> Gigi collects possible pitfalls they encountered in their project

## Monday, October 5, 2020 - Weekly requirements meeting
Attendees - Manlik, Andrew, Dima, Mik, Anna, Juan Banda, Vojtech, Gigi, Derek, Tom, Jeff, Chris

Clarification around qualifier values: keep with basic standard concepts for phase 1, preserve information that could be covered in CDM v6.0, so we can return to it later.

Collaboration opportunities around other MIMIC to OMOP projects, waveform processing
=> Gigi Lipori, Derek Merck, Christopher Harle - join the meetings

Here’s a [link](https://repository.library.brown.edu/studio/collections/id_821/) to the Rhode Island Hospital Emergency Med telemetry data set.

Request by Tom: COVID19 related concepts that have no mapping to LOINC - please report these to Tom for follow up (e.g. test vs. results)
Hua Xus UT [site](https://clamp.uth.edu/covid/loinc.php) - (Andrew can provide direct contact address if needed)

Request by Vojtech: contact him to discuss unit-testing (once we get there)


## Monday, September 28, 2020 - Weekly requirements meeting
Attendees - Manlik, Andrew, Dima, Mik, Anna, Juan Banda, Vojtech, Tom, Jeff, Ben Moody

Manlik showed waveform extraction progress
recording to be found [here](https://odysseusinc.zoom.us/rec/share/u7Fer-BNW4KFtjoxgvUzV7Hvkq0OokATgJOitmghfGWPe2SVo4FIDO-6GOgLKuo.8rFZhozdC5Y-qanu) ( Passcode: %7J2h9Xx )


## Monday, September 21, 2020 - Weekly requirements meeting
Attendees - Manlik, Andrew, Dima, Mik, Anna, Juan Banda, Vojtech

We initiated a discussion around Waveform embedding into the OMOP CDM. Visit_detail table has been brought up as a possibility to create waveform instances and link them to derived data via the visit_detail_id. The table gives us visit_detail_source_value to keep the link to the actual waveform data and ways to classify the waveform type (to be discussed).

Anna has made her first commit to a preliminary new [branch](https://github.com/OHDSI/MIMIC/tree/dev_ant_tuf_10_basic) of the project to show some of the ETL work currently in progress.

Deliverables: Production OMOP CDMs in BQ @ PhysioNet GCP, one for the demo dataset, a second one for the full MIMIC IV dataset
Additionally a downloadable zip file with OMOP CDM csv files formatted for a postgreSQL DB / SQLLite (Vojtech) - how to deal with waveforms?

Task for Vojtech: Investigate data elements for features derived from waveforms

Next meeting (September 28) Andrew and Manlik will give insights into their discussions around waveform and waveform formats with the CHOruS group (including the AtriumDB solution). We will continue the design and decision discussion around waveform representation / infrastructure. 

## Monday, September 14, 2020 - Weekly requirements meeting
Attendees - Manlik, Andrew, Dima, Mik, Anna, Juan Banda, Greg, Dave

Odysseus GCP Development Environment live, started on ETL for dimension tables, Anna shows first results from demo dataset
Training for PhysioNet credentialing done - credentials pending
Manlik provides summary about meeting with the CHoRus waveform group, 
more interaction for the waveform area with PhysioNet experts would be helpful  => Tom provides contact into the group

## Monday, August 31, 2020 - Weekly requirements meeting
Attendees - Manlik, Andrew, Tom Pollard, Dima, Benjamin, Mik, Anna, Juan Banda, Greg, Vojtech, Dave

MIMIV IV demo dataset - approval pending, maybe delivery of preliminary version to Dev team

Odysseus Team is performing trainings - 

**Waveform:** 
- explore alternative formats (10 different flavors present in MIMIC DB)
- keep existing storage location for waveforms? => avoid duplicating waveform data

Manlik is currently exploring wfdb conversion to xml 
the existing wfdb tools are partially outdated, existing python library still maintained

Considerations for waveform processing:
 - import of waveform (raw) data
 - accessibility for research / analysis
 - size (storage)
 - normalization (device independent) [normalizing against 1mV for ECGs, unit conversion for individual values]
 - extraction of metadata / clinical findings (source: automatic findings vs. actual confirmed clinical finding) / structured values => annotate WF (during ETL or before?)
 - waveform capturing event as base information

Andrew to lead waveform sub-group:

Manlik co-leads 

Approach Benjamin Moody to explore possibilities regarding waveform formats and storage location

**Next steps:**
Odysseus takes on core tables to be represented in GCP OMOP CDM (v5.3.1, v6 tables optionally to be filled?)
 Vojtech would like to contribute in consulting the ETL logic for core tables (visit detail!)
Volunteers can approach the ED and CXR sections to come up with ETL logic: 
 ask Nicolas Paris, Adrien Parrot (maybe reservations against GCP), Jose Posada, 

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

