Upon the introduction of the enforcement of the GDPR statute by the European Union many software companies within the USA and internationally that were covered or expected to be covered by the enforcement mechanisms of the statute had to issue updates to their software to handle the GDPR regulations as defined in the statute.

This page is going to cover a sample solution to one of the GDPR articles within an enterprise web application platform.

The GDPR regulation itself can be found here:
https://gdpr-info.eu/

The specific solution presented within this page covers Article 17 of the GDPR statute - Right To Erasure (more popularly known as _"The Right To Be Forgotten"_) which can be found here:
https://gdpr-info.eu/art-17-gdpr/

## Introduction

As an initial matter it is important to note that the GDPR statute is both very well defined, but also structured in a flexible way that allows software companies to address the responsibilities it specifies as long as care is taken when interpreting the statute and planning a solution. My personal opinion and experiences are that a well structured and well resourced team can very easily plan for and address effectively the challenge of crafting solutions that meet the requirements as defined in the statute.

## Overall Process
1. Initial requirement gathering and validation
2. Data location and verification
3. Technical approach to solution
4. Perform development, testing and roll out as per standard release planning
5. Evaluate future development potential and capabilities

### Requirements gathering and validation
The following initial steps that have to be done prior to evaluating possible solutions that will properly handle the obligations of this statute. In some organizations this can be handled by the Product team, in others this can be handled by Software Architects:
1. The personal data covered by the statute needs to be well defined, have a catalogued location physically and/or virtually and should be categorized as per the statute's definition(s) to allow solutions to properly process the data, especially if some cases require different data manipulation. 
2. The capability to add additional personal data that is covered by the statute, but not initially defined within the software product, then the capability and destination of where any metadata regarding that data should be well defined, and also have a catalogued location physically and/or virtually
3. The legal team (consisting of at least 1 GDPR expert as defined in the statute) must be consulted with to ensure the correct items have been defined elsewhere above and no additional items or capabilities have been missed.

### Data Location and Verification
After identifying and verifying the locations of the data affected by the statute the next step in the process is planning for the best way to address the actions required by the statue - request for deletion - against that data. In my case the determination is relatively simple to do given the locations of the data.
1. Physical data is stored in at least 3 separate databases, there may be others that store this data but any others are cache/session state databases that may only provide synonymous data and that data is purged or otherwise aged out of the system in intervals of less than 30 days. 
2. Physical file existence is negligible or has associated database records that can be deleted to allow for automated physical file clean up to occur, as long as it occurs within 30 day intervals.
3. All data locations are accessible programmatically via existing solutions and applications.

Given the above the physical ordering of the data was done by creating a spreadsheet with the following information taken from the physical database where the data was stored:
* Data Column Names
* Data Categories
* Baseline or Custom designation
* Correct handling action (generally deletion or anonymization)

After having a second person verify the data in the spreadsheet the document can then be considered the primary artifact defining all of the data that needs to be handled by any solution.

### Technical approach to solution

Given the resulting spreadsheet identifying primarily database data that needed to be handled to conform to the GDPR Right To Be Forgotten regulation the following decisions could then be made:
1. The software platform being either a SPA web application or Windows Forms Application should mean that the interface should be constructed accordingly and should offer the end user the capability of selecting a single person's data for deletion/anonymization
2. The processing should occur primarily in the database via stored procedures or other technically required processes to call across multiple databases in the same domain as needed
3. Any processing that cannot occur should be documented and it should be clear to the end user that such steps are manual and must be taken to conform to the regulatory requirements
4. The processing tables/procedures should be documented to allow them to be adjusted and customized for software users who have made database modifications and are storing data covered by the regulation that are not immediately known to the software company's internal teams.
5. With the assumption that third parties may need to be notified but cannot always be immediately due to requirements of additional research and due diligence some key data should not be deleted permanently and should instead be preserved in a single database location where data is aged out at the 30-day mark to maintain compliance with the GDPR regulation and allow flexibility in contacting and forwarding requests along to the relevant third parties as required by the regulation
