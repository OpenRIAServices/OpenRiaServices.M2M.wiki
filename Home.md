**Overview**
M2M4RIA is an extension for [OpenRIAServices](https://openriaservices.codeplex.com/) that adds support for many-2-many relations.

**Breaking changes**

M2M4RIA  has been ported to  [OpenRIAServices](https://openriaservices.codeplex.com/). For this transition we've changed the name space of M2M4RIA to be consistent with the name space of OpenRiaServices. This has the following impact on existing code:
* The name space {{RIAServices.M2M}} has been renamed to {{OpenRiaServices.M2M}}.
_ Documentation for the previous version of M2M4Ria for WCF Ria Services can be found  [here](M2M4Ria-V2)_.

**Features**
* Can be installed with NuGet.
* Supports Entity Framework code-first, model first, and DbContext.
* A strongly-typed configuration mechanism using the [Fluent Metadata API](https://riaservicescontrib.codeplex.com/wikipage?title=FluentMetadata%20for%20WCF%20RIA%20Services) for OpenRIAServices
* A code generator that seamlessly integrates with the code generator of OpenRIAServices.
* Requires only a minimal adaption of your data model (see [StepByStepInstructions](StepByStepInstructions)).
* Supports many-2-many relations with composite keys.
**Download**
M2M4RIA is distributed as a collection of NuGet packages:
* [OpenRIAServices.M2M](https://nuget.org/packages/OpenRiaServices.M2M) This is the server-side part of M2M4RIA. It contains an entity code generator and an extension to the fluent metadata configuration for OpenRIAServices.
* [OpenRIAServices.M2M.LinkTable](https://nuget.org/packages/OpenRIAServices.M2M.LinkTable) This is a generic link table implementation that is used for creating "link table" views for your M2M relations (see [GeneralOverview](GeneralOverview)).
* [OpenRIAServices.M2M.Silverlight](https://nuget.org/packages/OpenRIAServices.M2M.Silverlight) This is the client-side part of M2M4RIA. It contains classes for creating M2M views (see [GeneralOverview](GeneralOverview)).
**Usage**
# Add the [M2M4RIA NuGet](https://nuget.org/packages?q=OpenRiaServicesM2M) packages to your solution.
# Create LinkTable entities (By subclassing a generic LinkTable class provided by M2M4RIA).
# Extend your data model with "link table" views.
# Configure your M2M relations using the fluent metadata API.
# Add Insert/Delete operations to your domain service for your link table entities 
A complete step-by-step guide is provided [here](Step-by-step-instructions-for-using-M2M-with-OpenRiaServices).

**Demo**
The [source code repository](https://m2m4ria.codeplex.com/SourceControl/latest) contains a sample application that shows how M2M4RIA can be used..

**Acknowledgements**
I would like to thank Colin Blair because without his support, m2m4ria would probably not exist.

**See Also**
[GeneralOverview](GeneralOverview) [StepByStepInstructions](Step-by-step-instructions-for-using-M2M-with-OpenRIAServices)