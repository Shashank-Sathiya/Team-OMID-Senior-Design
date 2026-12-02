# Kyle Russell Design Notebook

## Week 3 - 09/28 -> 10/05

Technically my first week of work.

### Plans for the week:

- Team Organization
- Introduction meeting with Dr. Rezayat

### Blocking things:

- I lack access to the repositories. There are two: One for the CycleChemist implementation from Om Jadhav, and the other for design documents from Shashank
- No weekend time due to band-related commitments

### Worked Hours

2 Hours this week:

- 1 hour meeting with Dr. Rezayat and the rest of the team
- 1 hour with group making plans and deciding team roles

## Week 4 - 10/05 -> 10/12

Project meetings with Mohsen started this week (properly, last week was an introduction)

Additionally, I received access to the repositories.
### Plans for the week

- Explore documentation on the old CycleChemist repo
- Read CycleChemist and ChemProp papers

### Blocking things

- No particular blockers this week

### Worked Hours

6 Hours this week.

- 2 hours reading old project docs
- 3 hours on ChemProp papers
- 1 hour on CycleChemist paper

## Week 5 - 10/12 -> 10/19

Not much to do this week other than explore the new dataset.

### Plans for the week

- New(ish) OPV dataset from Sunyrain on GitHub. Download, sift through, do great things.
	- Also, read associated papers and documentation on the original dataset published by Zenodo

### Blocking things

- Weekend is taken up by Marching Band commitments

### Worked Hours

2 hours this week:

- 2 hours on the dataset

## Week 6 - 10/19 -> 10/26

### Plans for the week

- Create a canonical version of the data
	- Data in the OPV-DB set is not canonical, it is merely observed and submitted records.
	- Goal is to have SMILES fit one format
- Versions 1-3 of the classify and canonize script
	- v1: Make all SMILES canonical
	- v2: Drop duplicate records
	- v3: Add classification column

### Blocking things

- Weekend is taken up by Marching Band commitments

### Worked Hours

4 Hours this week:

- 2 hours on v1
- 1 hour on v2
- 1 hour on v3

## Week 7 - 10/26 -> 11/02

### Plans for the week

- Read more into ChemProp's documentation
- Build out project Gantt chart
	- This is so we can track progress and see if anyone is falling behind or needs support

### Blocking things

- Weekend is taken up by Marching Band commitments. And Halloween.
- Dataset is handed off to Arleen, Jaxon and Shashank. Until they have issues, there's not much to do but read up on ChemProp

### Worked Hours

4 hours this week

- 1 hour on ChemProp documentation
- 3 hours on project Gantt

## Week 8 - 11/02 -> 11/09

### Plans for the week

- In class presentation got bumped up!
- Longer discussion with Om Jadhav
	- Got much more MatGPT information
	- Jaxon was able to get the weights and loss info, so we don't have to retrain MatGPT!
- More work with project Gantt

### Blocking things

- Exam in my Computer vision course that I am hopelessly unprepared for...

### ### Worked Hours

5.5 Hours this week:

- 2.5 hours prepping in-class presentation
- 0.5 hours giving presentation
- 1.5 hours discussing project details with Om and getting a better direction
- 1 hour on refining project Gantt

## Week 9 - 11/09 -> 11/16

### Plans for the week

- Keep reading ChemProp docs to prepare for the meeting with Shalom
	- Shalom is someone familiar with ChemProp

### Blocking things

- ChemProp training ongoing, not much dataset-related things i can do until that's done

### Worked Hours

1 hour this week

- 1 hour on ChemProp documentation

## Week 10 - 11/16 -> 11/23

### Plans for the week

- Meeting with Shalom, a doctorate student from the University of Florida who is also using ChemProp in her work
	- She is working on pathways to producing biofuels, and there are many non-characterized properties that need to be predicted
	- She handed off a few papers to us, one about OPVs and another about calculating AVT. These have been added to the attribution list.
- More work with project Gantt
	- Got names added to each task, and broke down some larger tasks into many subtasks to accurately reflect work
### Blocking things

- A very large number of band commitments this week
- Celebrating my birthday on Sunday of this week :)

### Worked Hours

2.5 hours this week

- 1.5 hours in the meeting with Shalom
- 1 hour refining project Gantt

## Week 11 - 11/23 -> 11/30

### Plans for the week

- Versions 4 and 5 of the OPV Classifier script. 
- Version 4:
	- Takes each SMILES string and canonicalizes it
	- Counts its uses as donor and acceptor
	- Determines a primary role based on the count
- Version 5:
	- Extends version 4 by including all IDs where it was used as a donor or acceptor
	
These versions solve an edge case that I missed where OPV molecules were used as both a donor and acceptor, and helps me nail down if that dual-usage was a bug or not.

- Record presentation
	- Finally our group was able to get together on Tuesday, 11/24 to record the powerpoint
### Blocking things

- Happy Thanksgiving!

### Worked Hours

6 hours this week:

- 2 hours on script v4
- 1 hour on script v5
- 3 hours on recorded presentation

## Week 12 - 11/30 -> 12/07

cruch time.

### Plans for the week

- Documentation
	- Complete design report

- OPV Classifier script v6
	- The issue this time was that the database has inconsistently used stereochemistry marks (`/`, `\` and `@`)
	- Added a second SMILES column to the list of unique OPVs that has a non-isomeric SMILES

### Blocking things 

None specifically

### Worked Hours

15 Hours this week.

- 13 hours on design report and associated documents
- 1 hour on documentation organiztion
- 1 hour on script v6

## Week 13 - 12/07 -> 12/14

### Plans for the week

### Blocking things

### Worked Hours