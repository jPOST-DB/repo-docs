---
title: "jPOST Repository User Manual"
subtitle: "Submission Testing to jPOST Repository Using the Demo Site and Sample Data"
author: "jPOST Project"
version: "1.0"
commit: "%%__LAST_COMMIT_ID__%%"
date: "%%__LAST_COMMIT_DATE__%%"
---

# Introduction

## What is jPOST Repository?

[jPOST repository](https://repository.jpostdb.org) is a web site for depositing and disclosing proteome measurement data.
Currently, publication of proteomics research papers requires disclosure of measurement results (commonly known as "raw data"), and public repositories for depositing data have been established mainly in the United Kingdom and the United States.
jPOST repository is one such deposition site conforming to international standards, and is characterized by faster data transfer and a more user-friendly interface compared to conventional sites.

![Welcome screen of jPOST repository](images/p02_img1.png){width=100%}

## About the Demo Site

jPOST repository provides a demo site for testing and practicing submission.
It has essentially the same screen layout and features as jPOST repository, and requires the same information to be entered.
It can be accessed at the following URL.

<https://rep-demo.jpostdb.org/>

## About the Sample Data

This manual explains the submission procedure using the dataset registered in jPOST repository with accession number JPST000200 as an example.
Details of this dataset can be confirmed at the following URL.

<https://repository.jpostdb.org/entry/JPST000200>

# Submitting Data to jPOST Repository

## Preparing for Submission

### Checking the Environment

Please use the following browsers or later versions to access the site.

- Google Chrome (latest version)
- Firefox (latest version)
- Microsoft Edge (latest version)
- ~~Internet Explorer (Version 11)~~
- Safari (latest version)

We recommend using the latest version of each browser.
The latest versions are superior in terms of security and performance.

### User Registration

User registration is required to submit data to jPOST repository.

![Links to the login screen and sign-up screen](images/p03_img1.png){width=100%}

Note: Information is not shared between the demo site and the main site (jPOST repository), so user registration is required for each separately.

Note: If you are already registered on the demo site, log in via "Sign in" (second from the right in the top menu), then proceed to the next section "Submission Workflow."

If you are not registered, proceed with user registration.

1. Click "Sign up" (rightmost item in the top menu). (The entry form will be displayed.)

2. Enter the following information.
    - A reachable email address
    - Password
    - Name
    - Affiliation
    - [ORCiD ID](https://orcid.org) (optional)

3. Click the "Sign Up" button to complete registration.

![Sign-up screen](images/p04_img1.png){width=100%}

Note: A confirmation email is not sent on the demo site. When signing up on the main site, a confirmation email will be sent to the email address you entered.

## Submission Workflow

### Types of Data to Submit

There are two types of data to be registered in jPOST repository.

- **Raw data**: Files output by mass spectrometers and database search results. The files themselves are sent to the jPOST repository server.

- **Metadata**: Information primarily related to experimental methods, such as "organism," "fractionation method," and "type of digestion enzyme." This is registered by entering and selecting text from the input form.

### Presets and Projects

The submission procedure is also divided into two steps: "Preset" and "Project."

- **Preset**: This is the section for registering metadata. Information related to experimental methods — such as the organism of the sample, fractionation method, and type of digestion enzyme — is registered here. This information is recorded in the jPOST repository database and can be reused multiple times.

- **Project**: This is the section for uploading raw data files. You enter information about the dataset you wish to submit and upload files from your computer. You also associate the files with the presets (metadata) described above.

A single research result may consist of multiple raw data files, or it may be a single file. What jPOST repository treats as a "project" is a unit of publication — "the minimum (or larger) unit that would lose its meaning if divided."
(For example, experiments using isobaric tags such as TMT and iTRAQ cannot be understood unless the measurement result files are combined to correspond to the experimental set.)
Since accession numbers are issued on a per-project basis, in most cases one project is created per publication.

## Registering Presets

Navigate to the preset registration screen.

1. Click "Submit" in the top menu. (You will be taken to the Submission page.)
2. Click "Preset experimental procedure" (the green item on the right).

![Navigating to the preset list screen](images/p06_img1.png){width=100%}

Presets are divided into the following four categories.

- **Sample**
- **Fractionation**
- **Enzyme/Mod.**
- **MS mode**

You may enter them in any order, but this manual proceeds from top to bottom.

### Sample

Create a Sample preset.

1. Click the Sample tab. (The Sample tab is active by default.)
2. Click the "Add new Sample" button. (The entry form will open.)

![Preset list screen](images/p07_img1.png){width=100%}

3. Enter information referring to the examples shown to the right of each field. Fields marked with "[*]{.red}" are required.
4. When you have finished entering information, click the "Confirm" button. (You will be taken to the confirmation screen.)

![Preset entry screen](images/p08_img1.png){width=100%}

5. After reviewing the displayed information, click the "Submit Sample" button. (The entry form will close and the data you entered will be added to the list.)

![Preset confirmation screen](images/p09_img1.png){width=100%}

![Preset list screen after preset registration](images/p09_img2.png){width=100%}

### Fractionation

Create a Fractionation preset in the same manner.
In the Fractionation category, multiple entries can be made for "Protein" and "Peptide."

### Enzyme/Mod.

Create an Enzyme/Mod. preset in the same manner.

### MS mode

Create an MS mode preset in the same manner.

## Creating a Project

Navigate to the project creation screen.

1. Click "Submit" in the top menu. (You will be taken to the Submission page.)
2. Click "Project and files" (the blue item on the left).

### Selecting the Project Type

The following three types of projects can be registered in jPOST repository.

- Mass spectrometry
- Gel electrophoresis
- Antibody

Since the sample data used in this manual is Mass spectrometry data, click "Mass spectrometry." (The entry form will open.)

![Project list screen](images/p10_img1.png){width=100%}

### Input Fields

| Field                  | Required/Optional | Description                                                                                                                         |
|------------------------|-------------------|-------------------------------------------------------------------------------------------------------------------------------------|
| Title                  | Required          | A label for the dataset. Displayed in the project list.                                                                             |
| Keywords               | Required          | List keywords about the dataset separated by commas.                                                                                |
| Description            | Required          | Provide a more detailed description of the dataset.                                                                                 |
| Parent project         |                   | If the dataset is related to a project in the options, select that project.                                                         |
| Announcement           | Required          | Whether to publish the project immediately or at a later date. On the demo site, leave this as "Unfixed."                           |
| Principal investigator | Required          | Name of the PI.                                                                                                                     |
| Affiliation            | Required          | Affiliation of the PI.                                                                                                              |
| Note                   |                   | Enter any other information you wish to specify here.                                                                               |

1. Referring to the above, fill in each field. Fields marked with "[*]{.red}" are required.
2. When you have finished, click the "Confirm" button. (You will be taken to the confirmation screen.)

![Project creation screen](images/p12_img1.png){width=100%}

3. After reviewing the displayed information, click the "Submit Project" button. (The entry form will close and the data you entered will be added to the list.)

![Project confirmation screen](images/p13_img1.png){width=100%}

4. Select the created project from the list. (It will be automatically selected immediately after creation.)

![Project list screen after project registration](images/p14_img1.png){width=100%}

## Selecting Files to Upload

In the project section navigation, proceed to the next step, "Select files."
On this screen, you select and add files from your computer to send to jPOST repository.

![File selection screen for upload](images/p15_img1.png){width=100%}

Files are added for each of the following four categories.

- Raw data
- Peak list
- Search results
- Others

### Raw data

1. Select "Raw data" in the file category tab. (It is selected by default.)
2. Since you will be associating a metadata preset with the raw data files, select the preset appropriate for the files you want to add.
(The selected preset will be shown in the panel below.)
3. Select presets for each of the four categories.

![Selecting presets](images/p16_img1.png){width=100%}

4. Once you have finished selecting presets, select and add files from your computer. Drag and drop them into the dotted area, or click the area to select from a dialog.
(Files will be added to the list below, and the title of the associated preset will also be displayed.)

![Dragging and dropping files](images/p17_img1.png){width=100%}

![Correspondence between files and presets](images/p17_img2.png){width=100%}

### Peak list

1. Navigate to "Peak list" in the file category tab.
2. Select the format corresponding to your file from "Format."
3. Similarly, drag and drop or select the file.

![Registering Peak list files](images/p18_img1.png){width=100%}

### Search results

1. Navigate to "Search results" in the file category tab.
2. Select the software you used from "Software."
3. Select the corresponding format from "Format."
4. Similarly, drag and drop or select the file.

![Registering Search results files](images/p18_img2.png){width=100%}

### Others

If you have files other than Raw data, Peak list, and Search results that you wish to upload, they can be added to the Others category.

![Final file registration result for the project](images/p19_img1.png){width=100%}

When file addition is complete, the screen will look as shown above.

## Uploading Files

In the project section navigation, proceed to the next step, "Upload files."
You can confirm the files you added in the list.
Click the "Upload files" button to start uploading.

![File upload confirmation screen](images/p20_img1.png){width=100%}

The file upload speed from within Japan averages approximately 9 MB/sec. This means a 1 GB file can be uploaded in approximately 2–3 minutes.

![File upload screen](images/p21_img1.png){width=100%}

![File upload completion screen](images/p21_img2.png){width=100%}

## Completing the Submission

Once the upload is complete, proceed to the next step, "Confirm," in the project section navigation.

![Project submission requirements confirmation screen](images/p22_img1.png){width=100%}

### Submission Requirements

If you have followed this manual up to this point, you should have met the conditions for project submission, and "All checks have passed." will be displayed in green.
If any registered information is insufficient, "Can't submit this project." will be displayed in red.
The conditions for project submission are as follows.

- Raw data files
- Peak list files (※ Required for Complete submission, described below)
- Search results files
- Organism information (included in the Sample preset)
- Modification information (included in the Enzyme/Mod. preset)
- Instrument information (included in the MS mode preset)

### Selecting the Submission Type

Select the submission type for the project.
There are two types: "Partial submission" and "Complete submission."

Note: The submission types are defined by HUPO (Human Proteome Organisation).
For details, refer to the ProteomeXchange Consortium guidelines (<http://www.proteomexchange.org/docs/guidelines_px.pdf>).

### Registering File Associations

If Complete submission is selected as the submission type, you must register file associations.
(If you select Partial submission, proceed to the next section "Locking the Project to Complete the Submission.")

1. Select "Complete submission" and click "Input additional information for complete submission" below it.
(A window for registering associations will open.)

![Navigating to the file association entry screen](images/p23_img1.png){width=100%}

2. The uploaded files are displayed by category. Select the related files and click the "Group selected files" button.
(A file group will be added to the table below.)

![File association entry screen](images/p24_img1.png){width=100%}

3. Repeat until all files are in at least one group.

4. When everything is complete, click "Done." (The window will close.)

![Screen showing completed file association entry](images/p24_img2.png){width=100%}

### Locking the Project to Complete the Submission

1. Click the "Submit project" button at the bottom of the screen to complete the project submission.
After completing the submission, the project cannot be re-edited. (Revision is possible.)

![Project submission screen](images/p25_img1.png){width=100%}

2. You will be returned to the first step of the project section ("Define project"). In the project list table, confirm that the status of the relevant project has changed to "Submitted."

![Project list screen after completing submission](images/p25_img2.png){width=100%}

If "Complete submission" was selected as the submission type, file association checks will be performed immediately after clicking the "Submit project" button.
Depending on the number of files, the check may take several days to about a week.
Until the check is complete, the relevant project will have a status of "Validating."

# Further Information

## Data Structure of jPOST Repository

The relationship between presets, projects, and files is as follows.
Since presets are recorded in the database on a per-user basis, they can be reused.

![Relationship between presets, projects, and files in jPOST repository](images/p26_img1.png){width=100%}

## Choosing the Submission Type and Category

The types of submissions accepted by jPOST repository are as follows.

| Submission Type    | Mass spectrometry<br>(Complete submission) | Mass spectrometry<br>(Partial submission) | Gel electrophoresis | Antibody |
|------|--------|--------|--------|--------|
| Target data | MS data. However, data related to HPP (Human Proteome Project) must be submitted as Complete submission. | MS data that does not meet the requirements for Complete submission. | Electrophoresis data (not including MS data). | Antibody data (not including MS data). |
| Files to upload | Required: Raw data, Peak list (MGF or mzML), Search results (mzTab or mzIdentML)<br>Optional: Others | Required: Raw data, Search results<br>Optional: Peak list, Others | Required: Image, Search results<br>Optional: Others | Required: Image, Search results<br>Optional: Others |
| Preset | Required: Sample, Enzyme/Mod., MS mode<br>Optional: Fractionation | Required: Sample, Enzyme/Mod., MS mode<br>Optional: Fractionation | Required: Sample<br>Optional: Fractionation | Required: Sample<br>Optional: Fractionation |

## Modifying Submitted Data

Only the following operations are available for a project that has been submitted. Re-editing is not possible.

- Revision
- Changing the publication date
- Registering a PubMed ID
- Issuing a preview URL

All of these can be performed from Mypage (<https://rep-demo.jpostdb.org/mypage>).

![Mypage screen](images/p27_img1.png){width=100%}

## Links

*  jPOST repository (main site)
    -  <https://repository.jpostdb.org/>

*  Demo site
    -  <https://rep-demo.jpostdb.org/>

*  Video tutorial — Registering data in the proteome data repository jPOSTrepo (TogoTV)
    -  <http://togotv.dbcls.jp/20181011.html>

*  Data submission Guidelines for the ProteomeXchange Consortium
    -  <http://www.proteomexchange.org/docs/guidelines_px.pdf>
