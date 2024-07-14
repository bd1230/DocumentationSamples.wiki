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
4. Perform development, testing and release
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

### Perform development, testing and release

Development, aside from prototyping, was done by RnD teams running an Agile software development process over the course of several sprints at which point the following items were completed:
1. Several Database Tables
2. Several Database Stored Procedures
3. Several API file change(s)
4. Several interface pages and menu changes were added to account for making GDPR requests
5. Several Unit and UI test cases were written and tested with successfully
6. Any manual steps were defined as out of scope for being addressed through the software and were documented for manual handling as well as future development

Release was done selectively given that this was completed before the regulation took effect and was done on a "by request" basis. Packaging was done by the internal RnD team and the Services team delivered and requested package deployments depending on environment infrastructure location, as well as assisting in any minimal code retrofits as required. Customizations to processes or data were done also on a "by request" basis and consulting was limited to "how to modify the technical components of this package/release" and did not include any guidance on compliance requirements which was to be deferred to dedicated GDPR consultants and legal teams.

### Evaluate future development potential and capabilities

Feedback was solicited internally and externally and the following feature requests were analyzed and deemed useful for future development:
1. Additional flexibility with text/descriptions on outward facing text with regards to regulatory requirements, including additional fields of text available
2. Interface improvements and interface adjustments to account for modifying data tables associated with the "Right To Be Forgotten" process to allow for data to be modified without having to do so in a script or against the database but instead against an interface (with some limits on removing data so as to not allow existing data to no longer be captured and processed)

## Notes and takeaways

* The process benefitted from having input from key stakeholders and client-facing technical staff 
* Technical staff being required to read the GDPR regulation was helpful as it resulted in less questions and more useful questions to be asked of legal staff and consultants, which was noted by those staff
* Handling processing primarily in the database allowed performance to be tuned better than might be possible when dealing with multiple layers of the stack. In this way the architecture contributed to the processing being simpler to address and adjust in the future