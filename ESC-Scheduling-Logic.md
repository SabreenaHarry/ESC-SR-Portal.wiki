# Scheduling Logic – Current State

## Types of ESC Inspections

To fulfill ESC permitting requirements, ESC Supervisors must conduct the following types of inspections on construction sites.

![Types of ESC Inspections](https://surreybc.sharepoint.com/:i:/r/sites/PRJ0010780-ESCOnline/Business%20Analysis/ESC%20Diagrams/Types%20of%20ESC%20Inspections.JPG?csf=1&web=1&e=8liywa)


NOTE:  Deficiency and Missed Inspection Follow-ups are both considered ‘Regular’ inspections.  
 
Inspection Intervals
The table below defines the Inspection Intervals (# of days between inspections) for all ESC permits / all types of inspections. NOTE:  The season is set to Summer from late June – early September, and Winter otherwise.
Regular Inspection Intervals (Number of Days)	Season
	Winter	Summer
Type of Construction (permit subtype): Land Development
Status	Active	7	14
	Inactive	14	30
	On-Maintenance Active	14	30
	On-Maintenance Inactive	30	30
	On Hold	No Inspections
Types of Construction (permit subtype): Building (all permit work types except ‘Single-Family’), City Projects, Clearing/Landscaping, Prov/Federal Govt, Soil Deposition/Removal
Status	Active	7	14
	Inactive	14	30
	On Hold	No Inspections
Type of Construction (permit subtype): Building (‘Single-Family’ work type only)
Status	Active	7	30
	Inactive	14	30
	On Hold	No Inspections
BMP Deficiencies Identified (all permit types)
	All statuses except ‘On Hold’	7	7
	On Hold	No Inspections
SRE Inspections (all permit types)
	All statuses except ‘On Hold’	1	1
	On Hold	No Inspections
Missed Inspection (all permit types)
	All statuses except ‘On Hold’	7	7
	On Hold	No Inspections

ESC Staff can set an ‘Override’ value for the interval. If the override is set in a permit, the system should use this value as the interval length when scheduling inspections.
Precedence of ESC Inspections
If a Significant Rainfall Event (SRE) occurs, AMANDA will schedule an SRE Inspection for the permit and this SRE Inspection takes priority over any upcoming regular inspections that might have been scheduled for the permit.  Regular inspections are then re-scheduled after the SRE inspection is closed. 
If there is no SRE, but a BMP or Missed Submission follow-up is scheduled, then these follow-up inspections must be completed before regular inspections can resume. 
NOTE: If there is a Regular inspection that has been started (results have been entered but not submitted) and an SRE occurs, AMANDA will insert the SRE inspection alongside the regular inspection.  If two inspections exist in the folder, AMANDA should only insert 1 new inspection process after both the SRE and Regular inspection are submitted and closed.
Reporting Window
AMANDA will calculate the Scheduled Inspection Date for regular, SRE, deficiency and missed follow- up inspections.  However, ESC Supervisors do not need to submit inspection results on the Scheduled Inspection Date and are given a reporting window within which to submit results.  
 
NOTES: 
•	The ESC Supervisor can do a regular inspection at any time prior to the Scheduled Inspection Date.  However, if the inspection was done PRIOR to the Inspection Open Date, the ESC Supervisor will be allowed to submit results but another inspection with the same Scheduled Inspection Date will be inserted into the permit – this is done to encourage the ESC Supervisors to conduct their inspections as close to the Scheduled Inspection Date as possible. 
•	Once the Scheduled Inspection Date has passed, ESC SR Portal will change the ‘Create Report’ link to red.
AMANDA Implementation 
Each permit has the following fields which are used to schedule inspections:
1.	The Sub Type of the 45 ESC Permit indicates the Type of Construction 

2.	The Work Type of the permit further defines the Type of Construction. The Work Type field is used for scheduling inspections with the ‘Building’ type of construction and will be used to flag Single Family permits.

 

3.	The Site Status is stored as a folder info field within the ESC Permit

 

4.	If ESC Staff decided to set an Override Interval, it will be stored in the ‘Override Cycle’ folder info field within the 45 ESC Permit. The number entered in the Override Cycle field is the number of days in the new Interval Length. Only staff with the Update Issued Folder button permissions in AMANDA can update this field.
 
5.	The 7500 Site Report Cycles lookup table is used to flag the active Season, while the Season is set by ESC Staff on a folder info field within the EADM folder.   The 7500 Site Report Cycles lookup is also used to store the Grace Period, which is currently set to 2 days for all inspection types.

 
	 

6.	A Deficiency (BMP) Follow-up Inspection is required if the last Site Inspection Process has a BMP (deficiency) with Per Plan/Status field set to No
 

7.	AMANDA pulls rainfall data from a third-party service provided by FlowWorks.  FlowWorks monitors rainfall at several rainfall stations in Surrey. If rainfall is measured at >25mm within 24 hours at any rainfall station, then AMANA schedules SRE inspections for all active permits that are associated to that rainfall station.  The rainfall station for a permit is stored in the following folder info field:

 
 
8.	An ‘Inspection’ refers to the ‘Site Inspection Report’ process in AMANDA.  Inspections are scheduled by setting the scheduled To Start and To End dates of the Site Inspection Report process.  The ‘To Start’ date is set to the Scheduled Inspection Date and the ‘To End’ date is set to the Inspection Due Date. 

 

9.	Every morning Oracle Cloud Scheduler runs batch procedures to check for ESC inspections where the inspection due date was missed (see 4.3 ESC Missed Submissions – AS-IS_v1.0.pdf for details).  If an inspection was missed, the Site Inspection Report process will be closed with an attempt result of ‘Missed Inspection’.

 


10.	All inspection scheduling procedures in AMANDA, calculate the Scheduled Inspection Date for the next Site Inspection Report process and then save that date in the following folder info field: 
NOTE:  ESC SR Portal uses this field to display inspection dates on the Home Page. 
 

11.	ESC Staff can decide to ‘turn-off’ SRE inspections for a permit by setting the SRE Applicable? Folder info field to ‘No’:

 
 
Inspection Scheduling

Inspection scheduling is done by ESC SR Portal/AMANDA, in the following instances:
Scheduling Scenario	AMANDA / ESC SR Portal Procedures
ESC Supervisor indicates that they are ready to start ESC inspections for a permit by clicking the ‘Start’ button within ESC SR Portal.	ESC SR Portal updates the ‘Construction Started’ folder info field within the ESC permit to ‘Yes’.  This triggers a procedure within AMANDA to schedule the first inspection.  NOTE:  For the first Regular inspection of a permit, the Scheduled Inspection Date is set for the same day the ‘Start’ button is clicked in ESC SR Portal.

4.1 Starting ESC inspections – AS-IS_v2.0.pdf

A Site Inspection Report process is closed in AMANDA.	Site Inspection Reports processes are closed in AMANDA in one of two scenarios: 
•	The ESC Supervisor successfully submits an inspection report ahead of the due date
•	The ESC Supervisor misses an inspection due date, and AMANDA closes the Site Inspection Report process with an attempt result of ‘Missed Submission’

When a Site Inspection Report process is closed, AMANDA inserts another Site Inspection Report process for the next regular inspection and runs a procedure to set the scheduled inspection date and due date for the next inspection.

4.4 Scheduling Regular Inspections – AS-IS_v2.0.pdf
4.4.2 Calculating Next Site Inspection Report Date – AS-IS_v2.0.pdf

NOTE:  If the ESC Supervisor indicates that NTU > 65 was measured in the water samples taken on site, they are required to send the samples for analysis at a lab, and then submit the results (TSS results) as a part of the inspection report.  In this case, AMANDA will clear the Inspection Due Date of the current inspection and keep the inspection open for the ESC Supervisor to enter the TSS Results once received.  The status of the Site Inspection Process will be set to ‘Pending TSS’ or ‘Violation BMP & Pending TSS’ (if there is also a BMP violation).  In addition, AMANDA will also insert a new Site Inspection Report process and schedule the next regular inspection. 

4.4.3 BMP&TSS Check – TO-BE_v3.0.pdf

An SRE Event occurs	If FlowWorks detects rainfall at >25mm within a 24-hour period at any rainfall station in Surrey, AMANDA schedules SRE Inspections for all permits associated to that rainfall station. 

When the SRE inspection is inserted into a permit and scheduled, any regular inspections for which no results have been submitted (status of the process is ‘Open’) will be deleted.  

If a second SRE occurs within 48 hours of the previous SRE, AMANDA will not schedule an SRE inspection.  

4.2 Significant Rainfall Events (SRE) Inspections – AS-IS_v1.0.pdf

The Site Status is changed for a permit	If the Site Status changes for a permit, then AMANDA reschedules the next regular inspection according to the new interval length.  NOTE: ESC Staff update the site status in Admin Portal. 

6. ESC Permit Info Validation – AS-IS_v1.0.pdf


Changes in Inspection Intervals (Inspection Frequency)
There are two ways to request a change in Inspection Interval: 
Reason for Schedule Change	Staff Actions
An ESC Supervisor may request (by email/phone) an inspection interval that differs from the standard inspection interval for that permit.	If the ESC Supervisor is requesting an increased frequency of inspections (i.e. requested interval is shorter than the standard interval), then staff will adjust the site status (see below). 

If the ESC Supervisor is requesting a reduced frequency of inspections (requested interval is longer than the standard interval), ESC staff will only set the Override Cycle if there is good cause to reduce the frequency of inspections.
An ESC Supervisor may indicate that there is change in the Site’s Status (example: Site is now inactive, and no construction is taking place).	If there is a BMP follow-up inspection scheduled for the permit OR there is a Pending Not Submitted inspection, then the site status cannot be changed.

Otherwise, ESC staff will change the site status if certain conditions are met.  

ESC staff will consider Site Status changes if the following conditions are met: 
Site Status Change	Conditions
Active to Inactive	A construction site that is scheduled to be inactive for longer then 4 weeks can apply to have the status set to inactive if the ESC supervisor can certify that: 
•	The ESC Plan has been implemented for the current phase of construction
•	All BMPs are in good condition
•	The developer has provided a signed statement outlining the project schedule
Active to On Hold	The status can be set to On Hold if there are no BMP deficiency follow-up inspections and there are no Pending Not Submitted inspections in the permit.
Active to On-Maintenance	The ESC Supervisor must request an on-site inspection by the City before the status can be changed to On-Maintenance. 

Any time the Site Status is changed, any override interval length that had been set for the permit should be cleared as it will not apply to the new schedule. 
Scheduling Logic – Future State

Changes to the Site Status Folder Info Field
1.	AMANDA needs to be updated so that the ‘Site Status’ folder info field in the 45 ESC Permit is changed to a Choose field with the following options: 
Site Status Options
Sub Type of Permit	Available Selections


Land Development	Active
	Inactive
	On Hold
	On-Maintenance Active
	On-Maintenance Inactive

All other Sub Types	Active
	Inactive
	On Hold

2.	Conversion should be run on all existing active ESC permits to make sure that the current values in this field are mapped to the correct option in the Choose field. 
Changes to Regular Inspections
1.	If AMANDA calculates the Scheduled Inspection Date for a regular inspection, and the inspection date falls on a weekend, then AMANDA should adjust the Schedule Inspection Date to the first business day following the calculated date.

Changes to SRE Inspections
1.	The Grace Period for SRE Inspections will be set to 1 day.  The Grace Period for all other inspections will remain at 2 days.
2.	In the SRE Scheduling procedure, there is an issue where inspections fail to insert but the notifications for the SRE Inspections are sent out.  This needs to be corrected so that notifications are only sent out for inspections that were successfully inserted.
Changes to Override Cycle
1.	Add an Override Cycle Expiry Date info field to the 45 ESC Folder and order it so that it shows up under the 'Override Cycle' field.  The Override Cycle will only apply to a permit until the expiry date.
New Inspection Intervals Chart
With the changes to grace periods, the inspection intervals table will be changed to the following: 
NOTE:  This should be input into AMANDA, so that staff can change the interval lengths/grace periods at any time without requiring rework to scheduling logic.
Regular Inspection Intervals (Number of Days)	Season	Grace Period
	Winter	Summer	
Type of Construction (permit subtype): Land Development
Status	Active	7	14	2
	Inactive	14	30	
	On-Maintenance Active	14	30	
	On-Maintenance Inactive	30	30	
	On Hold	No Inspections
Types of Construction (permit subtype): Building (all permit work types except ‘Single-Family’), City Projects, Clearing/Landscaping, Prov/Federal Govt, Soil Deposition/Removal
Status	Active	7	14	2
	Inactive	14	30	
	On Hold	No Inspections
Type of Construction (permit subtype): Building (‘Single-Family’ work type only)
Status	Active	7	30	2
	Inactive	14	30	
	On Hold	No Inspections
BMP Deficiencies Identified (all permit types)	
	All statuses except ‘On Hold’	7	7	2
	On Hold	No Inspections
SRE Inspections (all permit types)	
	All statuses except ‘On Hold’	1	1	1
	On Hold	No Inspections
Missed Inspection (all permit types)	
	All statuses except ‘On Hold’	7	7	2
	On Hold	No Inspections

Changes to Inspection Scheduling Procedures

1.	ESC SR Portal uses the following ‘Scheduled Inspection Date’ folder info field to display inspections on the Home Page.  If this field is going to be used by the new ESC SR Portal, then ALL scheduling procedures need to set this field after the Scheduled Inspection Date is calculated (NOTE: This is not indicated on the TO-BE diagrams, but it is a step that should be done).

If the new ESC SR Portal will use the To Start Date from the Site Inspection Processes to display inspections on the Home Page, then the folder info field below can be dropped.
 




2.	Change the Inspection Scheduling Logic according to the following diagrams: 

4.4 Scheduling Regular Inspections – TO-BE_v2.0.pdf
4.4.2 Calculating Next Site Inspection Report Date – TO-BE_v3.0.pdf
4.4.3 BMP&TSS Check – TO-BE_v3.0.pdf
4.2 Significant Rainfall Events (SRE) Inspections – TO-BE_v2.0.pdf
6. ESC Permit Info Validation – TO-BE_v3.0.pdf



Requesting Changes to the Inspection Frequency or Site Status
TBD


