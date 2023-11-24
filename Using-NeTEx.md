# NeTEx format
NeTEx is a protocol for data exchange between two IT systems for planned information. Data can be exchanged via XML files.
As NeTEx data files tend to be quite large to include detailed information about a public transport network, it is not recommended to use any other format than XML. It allows to leverage XML's ability to parse data line by line within a time window, which offers performance advantage.

# How to use example files
These examples are for you to understand how to represent public transport information using NeTEx. The files are classified into 3 categories:
* [Functions](https://github.com/ITxPT/NeTEx/wiki/Using-NeTEx#functions), for a specific functional representation
* [Standards](https://github.com/ITxPT/NeTEx/wiki/Using-NeTEx#standards), as for how to represent the information from a given standard into NeTEx
* [Profiles](https://github.com/ITxPT/NeTEx/wiki/Using-NeTEx#profiles), for information found in a given profile of NeTEx

Examples can be found in the root directory `\schema\1.00\examples\...`

## Functions
|Name| Description| link to example file|
|----|------------|-----|
|calendar|Details the calendar of service|[Direct link](https://github.com/ITxPT/NeTEx/tree/master/examples/functions/calendar)|
|fares|Details fares information based on different rules|[Direct link](https://github.com/ITxPT/NeTEx/tree/master/examples/functions/fares)|
|grouping|Shows how to use `Grouping of entities`  in the same file|[Direct link](https://github.com/ITxPT/NeTEx/tree/master/examples/functions/grouping)|
|newModes|Details service information for a new mode (e.g., bike sharing)|[Direct link](https://github.com/ITxPT/NeTEx/tree/master/examples/functions/newModes)|
|patterns|Shows how to use `Journey Patterns`|[Direct link](https://github.com/ITxPT/NeTEx/tree/master/examples/functions/patterns)|
|pointOfInterest|Lists and describes Points of interests |[Direct link](https://github.com/ITxPT/NeTEx/tree/master/examples/functions/pointOfInterest)|
|simpleNetwork|Describes a simple public transport network|[Direct link](https://github.com/ITxPT/NeTEx/tree/master/examples/functions/simpleNetwork)|
|site|Detailed description of a `Point of Interest` that has complex internal structure|[Direct link](https://github.com/ITxPT/NeTEx/tree/master/examples/functions/site)|
|stopPlace|Lists and details characteristics of all the stops within a public transport network|[Direct link](https://github.com/ITxPT/NeTEx/tree/master/examples/functions/stopPlace)|
|timetable|Details the operating schedule of a public transport service|[Direct link](https://github.com/ITxPT/NeTEx/tree/master/examples/functions/timetable)|
|validityCondition|How to use `Validity Condition`|[Direct link](https://github.com/ITxPT/NeTEx/tree/master/examples/functions/validityCondition)|
|variant|Creates a variant on the multi-steps of a `Simple Network`|[Direct link](https://github.com/ITxPT/NeTEx/tree/master/examples/functions/variant)|
|vehicleSchedule|Details the schedule of a specific vehicle|[Direct link](https://github.com/ITxPT/NeTEx/tree/master/examples/functions/vehicleSchedule)|
|versioning|Multi-steps example on how to use `versioning`|[Direct link](https://github.com/ITxPT/NeTEx/tree/master/examples/functions/versioning)|


## Standards
The examples below showcase how information from any given standard can be represented in NeTEx. They are not comprehensive NeTEx files but can be used to kick-start your work in creating a NeTEx file if you are already working with another standard.

|Name| Description| link to example|
|----|------------|-----|
|era_uic|Based on information found in feeds expressed in standards promoted by ERA & UIC (Rail)|[Direct link](https://github.com/ITxPT/NeTEx/tree/master/examples/standards/era_uic)|
|fxc|Based on information from the UK Fare Exchange profile|[Direct link](https://github.com/ITxPT/NeTEx/tree/master/examples/standards/fxc)|
|gbfs|Based on information found in feeds expressed in GBFS|[Direct link](https://github.com/ITxPT/NeTEx/tree/master/examples/standards/gbfs)|
|gtfs|Based on information found in feeds expressed in GTFS|[Direct link](https://github.com/ITxPT/NeTEx/tree/master/examples/standards/gtfs)|
|neptune|Based on information found in feeds expressed in Neptune|[Direct link](https://github.com/ITxPT/NeTEx/tree/master/examples/standards/neptune)|
|noptis|Based on information found in feeds expressed in Noptis|[Direct link](https://github.com/ITxPT/NeTEx/tree/master/examples/standards/noptis)|
|tap_tsi|Based on information found in feeds expressed in TAP-TSI|[Direct link](https://github.com/ITxPT/NeTEx/tree/master/examples/standards/tap_tsi)|
|txc|Based on information found in feeds expressed in TransXChange|[Direct link](https://github.com/ITxPT/NeTEx/tree/master/examples/standards/txc)|
|vdv452|Based on information found in feeds expressed in VDV452|[Direct link](https://github.com/ITxPT/NeTEx/tree/master/examples/standards/vdv452)|

## Profiles

|Name| Description| link to example|
|----|------------|-----|
|epiap|European Passenger Information Accessibility Profile|[Direct link](https://github.com/ITxPT/NeTEx/tree/master/examples/standards/epiap)|
|epip|European Passenger Information Profile|[Direct link](https://github.com/ITxPT/NeTEx/tree/master/examples/standards/epip)|
|norway|Profile defined by Norway|[Direct link](https://github.com/ITxPT/NeTEx/tree/master/examples/standards/norway)|
|nta|Profile defined by the National Transport Authority (Ireland)|[Direct link](https://github.com/ITxPT/NeTEx/tree/master/examples/standards/nta)|
|tfl|Profile defined by Transport for London (UK)|[Direct link](https://github.com/ITxPT/NeTEx/tree/master/examples/standards/tfl)|

# NeTEx national and EU minimum profiles inventory

EPIP = European Passenger Information Profile

## Published profiles

| Profile Name    | NeTEx EPIP Based | NeTEx EPIP Compatible | Documentation                                           |
|-----------------|-------------------|-----------------------|--------------------------------------------------------|
| Austria (AT)        | ✅                |                       | [Austrian profile](https://mobilitaetsverbuende.atlassian.net/wiki/spaces/NET/overview) |
| Denmark (DK)      | ✅                |                       | [Denmark profile](https://www.trafikstyrelsen.dk/Media/638013312835439194/Vejledning%20om%20brug%20af%20NeTEx.pdf) - [NAP in Denmark](https://www.trafikstyrelsen.dk/arbejdsomraader/kollektiv-trafik/statistik-og-data/krav-til-udstilling-af-data-til-rejseplanlaegning)|
| France (FR)       |                   | ✅                    | [French profile](http://www.normes-donnees-tc.org/format-dechange/donnees-theoriques/netex/) - [Common profil](http://www.normes-donnees-tc.org/wp-content/uploads/2021/01/Profil-NeTEx-elements-communsF-v2.2.pdf) - [Stop Profile](http://www.normes-donnees-tc.org/wp-content/uploads/2014/05/NF_Profil_NeTEx_pour_les_arrets-_F-_-_v2.pdf) - [Network Profil](http://www.normes-donnees-tc.org/wp-content/uploads/2019/11/NF_Profil-NeTEx-pour-les-R%C3%A9seauxF-v2.1.pdf) - [Timetable profile](http://www.normes-donnees-tc.org/wp-content/uploads/2019/11/NF+Profil-NeTEx-pour-les-HorairesF-v2.1.pdf) - [Fare Profile](http://www.normes-donnees-tc.org/wp-content/uploads/2021/11/NF_Profil-NeTEx-pour-les-TarifsF-v1.2.pdf) - [Parking profile](http://www.normes-donnees-tc.org/wp-content/uploads/2021/10/NF_Profil-NeTEx-pour-les-ParkingsF-v1.2a.pdf) - [Accessibility Profile](http://www.normes-donnees-tc.org/wp-content/uploads/2021/01/Profil-NeTEx-pour-laccessibiliteF-v2.2.pdf)|
| Italy (IT)         | ✅                |                       | [Italian profile](https://netex-cen.eu/implementation/italian-implementation/) |
| Netherlands (NL)   | ✅                |                       | [Netherlands profile](https://bison.dova.nu/standaarden/nederlands-netex-profiel) - [Bison Fares](https://bison.dova.nu/sites/default/files/bison_prijzen_producten_en_tarieven_v8.1.3.0_release.pdf) |
| Nordic (Norway, Sweden, Finland, Denmark)         |                   | ✅                    | [Nordic profile](https://enturas.atlassian.net/wiki/spaces/PUBLIC/pages/728891481/Nordic+NeTEx+Profile) |
| Portugal (PT)       |                   |                       | [Portuguese profile](https://ptprofiles.azurewebsites.net/netex-profile) |
| Slovenija (SI)     |                   | ✅                    | [Slovenian profile](https://www.nap.si/_resources/profiles/NeTEx_SI_Profile_v2.pdf) |
| UK (GB)          |                   | ✅                    | [UK profile](http://netex.uk/farexchange/) - [Introduction](http://netex.uk/farexchange/doc/uk_profile/DfT-NeTEx-1-Fares-Intro-2019.06.17-v0.09.pdf) - [Stop and Timetables](http://netex.uk/farexchange/doc/uk_profile/DfT-NeTEx-2-Base_Spec-2019.06.30-v0.14.pdf) - [Fares](http://netex.uk/farexchange/doc/uk_profile/DfT-NeTEx-3-Fares_Spec-2019.06.17-v0.17.pdf) |
| Ireland (IE)        |                   |                       | [Irish profile](https://netex.ie/) - [Profile Elements](http://netex.uk/netexie/doc/EIRE_NP/NTA-NeTEx-1-Spec-2020.08.12-v0.22.pdf) - [Profile Data Mappings](http://netex.uk/netexie/doc/EIRE_NP/NTA-NeTEx-2-Mappings-2020.08.06-v0.22.pdf)|

## Data categories 

| Level of service (LOS)   | Static data                |
|--------------------------|----------------------------|
| **`LOS 1`**              | **`Static data - Level of service 1`** |
| <a id="los-1-1">LOS 1-1</a> | Address identifiers (building number, street name, postcode) |
| <a id="los-1-2">LOS 1-2</a> | Topographic places (city, town, village, suburb, administrative unit) |
| <a id="los-1-3">LOS 1-3</a> | Points of interest (related to transport information) to which people may wish to travel |
| <a id="los-1-4">LOS 1-4</a> | Operational Calendar, mapping day types to calendar dates |
| <a id="los-1-5">LOS 1-5</a> | Identified access nodes (all scheduled modes) |
| <a id="los-1-6">LOS 1-6</a> | Geometry/map layout structure of access nodes (all scheduled modes) |
| <a id="los-1-7">LOS 1-7</a> | Connection links where interchanges may be made, default transfer times between modes at interchanges |
| <a id="los-1-8">LOS 1-8</a> | Network topology and routes/lines (topology) |
| <a id="los-1-9">LOS 1-9</a> | Transport operators |
| <a id="los-1-10">LOS 1-10</a> | Timetables |
| <a id="los-1-11">LOS 1-11</a> | Planned interchanges between guaranteed scheduled services |
| <a id="los-1-12">LOS 1-12</a> | Hours of operation |
| <a id="los-1-13">LOS 1-13</a> | Vehicles (low floor; wheelchair accessible.) |
| <a id="los-1-14">LOS 1-14</a> | Accessibility of access nodes, and paths within an interchange (such as existence of lifts, escalators) |
| <a id="los-1-15">LOS 1-15</a> | Existence of assistance services (such as existence of on-site assistance) |
| <a id="los-1-16">LOS 1-16</a> | Road network |
| <a id="los-1-17">LOS 1-17</a> | Cycle network (segregated cycle lanes, on-road shared with vehicles, on-path shared with pedestrians) |
| <a id="los-1-18">LOS 1-18</a> | Pedestrian network and accessibility facilities |
|                          | Framework data |
| **`LOS 2`**              | **`Static data - Level of service 2`** |
| <a id="los-2-1">LOS 2-1</a> | Park & Ride stops |
| <a id="los-2-2">LOS 2-2</a> | Bike sharing stations |
| <a id="los-2-3">LOS 2-3</a> | Car-sharing stations |
| <a id="los-2-4">LOS 2-4</a> | Publicly accessible refueling stations for petrol, diesel, CNG/LNG, hydrogen powered vehicles, charging stations for electric vehicles |
| <a id="los-2-5">LOS 2-5</a> | Secure bike parking (such as locked bike garages) |
| <a id="los-2-6">LOS 2-6</a> | Information service |
| <a id="los-2-7">LOS 2-7</a> | Where and how to buy tickets for scheduled modes, demand responsive modes and car parking (all scheduled modes and demand-responsive incl. retail channels, fulfillment methods, payment methods) |
| <a id="los-2-8">LOS 2-8</a> | Trip plans, auxiliary information, availability check |
| <a id="los-2-9">LOS 2-9</a> | Basic common standard fares (all scheduled modes) |
| <a id="los-2-10">LOS 2-10</a> | Fare network data (fare zones/stops and fare stages) |
| <a id="los-2-11">LOS 2-11</a> | Standard fare structures (point to point including daily and weekly fares, zonal fares, flat fares) |
| <a id="los-2-12">LOS 2-12</a> | Vehicle facilities such as classes of carriage, on-board Wi-Fi. |
| **`LOS 3`**              | **`Static data - Level of service 3`** |
| <a id="los-3-1">LOS 3-1</a> | Passenger classes (classes of user such as adult, child, student, veteran, impaired access and qualifying conditions and classes of travel such as 1st, 2nd.) |
| <a id="los-3-2">LOS 3-2</a> | Common fare products (access rights such as zone/point-to-point including daily and weekly tickets/single/return, eligibility of access, basic usage conditions such as validity period/operator/time of travel/interchanging, standard point to point fares prices for different point to point pairs including daily and weekly fares/zonal fare prices/flat fare prices) |
| <a id="los-3-3">LOS 3-3</a> | Special Fare Products: offers with additional special conditions such as promotional fares, group fares, season passes, aggregated products combining different products and add on products such as parking and travel, minimum stay |
| <a id="los-3-4">LOS 3-4</a> | Basic commercial conditions such as refunding/replacing/exchanging/transferring and basic booking conditions such as purchase windows, validity periods, routing restrictions zonal sequence fares, minimum stay. |
| <a id="los-3-5">LOS 3-5</a> | How to pay tolls (incl. retail channels, fulfillment methods, payment methods) |
| <a id="los-3-6">LOS 3-6</a> | How to book car sharing, taxis, cycle hire etc. (incl. retail channels, fulfillment methods, payment methods) |
| <a id="los-3-7">LOS 3-7</a> | Where how to pay for car parking, public charging stations for electric vehicles and refueling points for CNG/LNG, hydrogen, petrol and diesel powered vehicles (incl. retail channels, fulfillment methods, payment methods) |
| <a id="los-3-8">LOS 3-8</a> | Detailed cycle network attributes (surface quality, side-by-side cycling, shared surface, on/off road, scenic route, ‘walk only’, turn or access restrictions (e.g. against flow of traffic) |
| <a id="los-3-9">LOS 3-9</a> | Parameters needed to calculate an environmental factor such as carbon per vehicle type or passenger mile or per distance walked |
| <a id="los-3-10">LOS 3-10</a> | Parameters such as fuel consumption needed to calculate cost |
| <a id="los-3-11">LOS 3-11</a> | Estimated travel times by day type and time-band by transport mode/combination of transport modes |

## Static data - Level of service 1 (LOS 1)

| Data Categories   | EPIP| AT | DK | FR | IT | NL | Nordic (SE, NOR, DK, FIN)| PT | SI | GB |
|-------------------|-----|----|----|----|----|----|--------------------------|----|----|----|
|[LOS 1-1](#los-1-1)         |     |    |    | ✅|     |    |  ✅                     |   |  ✅     |
|[LOS 1-2](#los-1-2)         |     |    |    | ✅|     |    | ✅                      |    |   ✅|  ✅  |
|[LOS 1-3](#los-1-3)   |         |        |         | ✅      |     |           |  ✅      |  |  ✅        |    |
|[LOS 1-4](#los-1-4)   |       | ✅       | ✅      | ✅       |    |           | ✅    |    | ✅       | ✅  |
|[LOS 1-5](#los-1-5)   |        | ✅       | ✅      | ✅       |     |           | ✅    |  |  ✅       |    |
|[LOS 1-6](#los-1-6)  |        | ✅        |          | ✅       |     |            | ✅ |    | ✅         |    |
|[LOS 1-7](#los-1-7)   |        |  ✅       |  |✅      |        |           |        |          | ✅       | ✅  |
|[LOS 1-8](#los-1-8) | ✅       | ✅       | ✅         | ✅      | ✅   | ✅          | ✅    | ✅        | ✅       | ✅  |
|[LOS 1-9](#los-1-9)  | ✅       | ✅       | ✅         | ✅      | ✅    | ✅          | ✅    |          | ✅                 | ✅  |
|[LOS 1-10](#los-1-10)  | ✅       | ✅       | ✅         | ✅      |  ✅   | ✅       | ✅    | ✅        | ✅          | ✅  |
|[LOS 1-11](#los-1-11)  |         | ✅       |  not existent         | ✅       |     |  ✅          |  For connection links we use journeyplanner based on OSM map data, road, cycle and pedestrian network is based on OpenStreetMap        |          | ✅        |    ✅     |
|[LOS 1-12](#los-1-12)  |         | ✅       | ✅         |   ✅     |     |            |  ✅        |         |      ✅       |  |
|[LOS 1-13](#los-1-13)  |         | ✅       | ✅         |  ✅      |     | ✅          |  ✅        |         |    ✅       |   |
|[LOS 1-14](#los-1-14)  |         | ✅       | ✅         | ✅       |     |            |  ✅        |         |      ✅          |     |
|[LOS 1-15](#los-1-15)  |        |         | ✅         |  ✅      |     |           |   ✅       |          | ✅             |   |
|[LOS 1-16](#los-1-16)  |         |        |           |  ✅      |      |           |          |         |      ✅      |          |
|[LOS 1-17](#los-1-17)  |         |        |           | ✅       |      |           |          |       |      ✅      |            |
|[LOS 1-18](#los-1-18)  |         |        |           |   ✅     |      |           |          |         |    ✅        |        |
|Framework data  |         |         |           |       |      |            |          | ✅        |            |     |


## Static data - Level of service 2 (LOS 2)

| Data Categories   | EPIP| AT | DK | FR | IT | NL | Nordic (SE, NOR, DK, FIN)| PT | SI | GB |
|-------------------|-----|----|----|----|----|----|--------------------------|----|----|----|
|[LOS 2-1](#los-2-1)	 |   |    |✅    | ✅   |    |      |  ✅      |  |  ✅   |    |
|[LOS 2-2](#los-2-2)	 |   |    |✅    | ✅   |    |      |  ✅      |  |  ✅   |    |
|[LOS 2-3](#los-2-3)	  |   |    |✅    | ✅   |    |      |  ✅      |  |  ✅   |    |
|[LOS 2-4](#los-2-4)    |   |  |    |   |    |   | Only charging stations for electric vehicles |    | ✅   |   |
|[LOS 2-5](#los-2-5)	  |   |    | ✅    | ✅  |     |     | ✅    |  |  ✅   |    |
|[LOS 2-6](#los-2-6)	    |        |        |  ✅  | ✅  |     |      | ✅ |    | ✅         |    |
|[LOS 2-7](#los-2-7)	  |        |      |  |✅  |  |      |   ✅     |          |   ✅    |   |
|[LOS 2-8](#los-2-8)	   |       |        |    | ✅      |    |           | ✅    |    | ✅       |  |
|[LOS 2-9](#los-2-9)	  |    |       |   |   ✅ |     |   ✅  |  ✅   |     |      ✅       | ✅ |
|[LOS 2-10](#los-2-10)	 |    |       |   |   ✅ |     |            |  ✅        |         |      ✅       | ✅ |
|[LOS 2-11](#los-2-11)	 |    |       |   |   ✅ |     |            |  ✅        |         |      ✅       | ✅ |
|[LOS 2-12](#los-2-12)	|    |       | ✅  |   ✅ |     |            |  ✅        |         |      ✅       | ✅ |


## Static data - Level of service 3 (LOS 3)

| Data Categories   | EPIP| AT | DK | FR | IT | NL | Nordic (SE, NOR, DK, FIN)| PT | SI | GB |
|-------------------|-----|----|----|----|----|----|--------------------------|----|----|----|
|[LOS 3-1](#los-3-1)	   |   |    |   | ✅   |    |      |  ✅      |  |    |  ✅   |
|[LOS 3-2](#los-3-2)	 |   |    |    | ✅   |    |      |  ✅      |  |     |  ✅  |
|[LOS 3-3](#los-3-3)	 |   |    |    | ✅   |    |      |  ✅      |  |     |  ✅ |
|[LOS 3-4](#los-3-4)	 |   |    |    | ✅   |    |      |  ✅      |  |     |   |
|[LOS 3-5](#los-3-5)	  |   |    |    | ✅   |    |    |    |  |     |   |
|[LOS 3-6](#los-3-6)	 |   |    |    |    |    |      |     |  |     |   |
|[LOS 3-7](#los-3-7)	  |   |    |    | ✅   |    |    |    |  |     |   |
|[LOS 3-8](#los-3-8)	 |   |    |    |    |    |  ✅  |    |  |     |   |
|[LOS 3-9](#los-3-9)	 |   |    |    |    |    |  ✅  |    |  |     |   |
|[LOS 3-10](#los-3-10)	 |   |    |    |    |    |  ✅  |    |  |     |   |
|[LOS 3-11](#los-3-11) | ✅    |   |    |    |    |    |  ✅  |    |  |     |   |

# How to build a national profile 🚀

Building a National Profile for NeTEx involves a structured process to ensure compliance and interoperability with the European Passenger Information Profile (EPIP). Below are the essential steps to guide you through the process:

1. **Explore the European Passenger Information Profile (EPIP)**

   - Begin by exploring the [European Passenger Information Profile (EPIP)](https://github.com/NeTEx-CEN/NeTEx-Profile-EPIP). Familiarize yourself with the EPIP standards and requirements.

2. **Identify Missing Information**

   - Examine your national data and identify any information that is not covered by the EPIP but is essential for your national profile. This may include specific data elements or formatting requirements.

3. **Add to the EPIP Profile**

   - Extend the EPIP profile to include the missing information identified in the previous step. Ensure that the additions align with the principles and structure of the EPIP.

4. **Share with NeTEx Experts for Review/Input**

   - Collaborate with NeTEx experts and the community. Share your modified profile for review and input. Consider using the [NeTEx GitHub repository](https://github.com/NeTEx-CEN/NeTEx) or relevant discussion forums for feedback.

5. **Publish & Disseminate**

   - Once your national profile is reviewed and refined, publish it in a suitable format. Ensure that it is accessible to relevant stakeholders and can be integrated into NeTEx systems.

## 📚 Additional resources

- If you are curious about already published profiles, head over to the [Presentation of Published Profiles](#Published-profiles) section.
- Developers, do not miss the [Tools for Developers](https://github.com/ITxPT/NeTEx/wiki/Software-&-tools) section, where will find the tools you need for your NeTEx development.

# Upcoming profiles 📅

Below is a list of upcoming profiles that are currently in development or planning stages:

| Abbreviation | Full Name                                     | Description                                                                                             | Estimated Date of Publication |
| ------------ | -------------------------------------------- | ------------------------------------------------------------------------------------------------------- | ------------------------------ |
| EPIAP        | European Passenger Information Accessibility Profile | Accessibility Information about the network | End of 2023                     |
| Fare         | Fare Information                             | Comprehensive representation of all information related to Fare in a public transport system          | 2024                           |
