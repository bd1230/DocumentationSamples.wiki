

# Unit Of Work Pattern
## As applied to an enterprise software platform

### Description
The Unit Of Work pattern as I've used it is what is applied as a way of maintaining consistency of state when performing transactions at scale in an enterprise web application. The pattern is applied to an API that consists primarily of Objects and Object Collections (simplified as Collections). The Unit Of Work is made up of a baseline set of events that can be applied to every Object and Collection. The events themselves are context driven through extremely simple and straightforward logical steps for which a common set of logic is applied.

The following are the basic events that the software needs to be able to support:
* Data Creation
* Data Deletion
* Data Updates
* Data Schema Administration
* Data Validation
* Data Saving


Units of work for Singular Objects:
* OnAdd
* OnDelete
* AnteValidate
* WithValidate
* AnteSave
* PostSave
* OnHandleUpdates
* OnAdministerSchema

Units of work for Collections of Objects:
* AnteFill
* AnteValidate
* WithValidate
* AnteSave
* PostSave

![EventsAndActions](https://github.com/bd1230/DocumentationSamples/assets/5808984/268c2c85-4c50-441f-97d9-05976b7fd3ff)