## Unit Test Suite Scope
The Unit Test Suite (UTS) represents the modeling and information exchange requirements for "workhorse" US bridge designs, that is, typical/common road network bridges of concrete, steel, composite concrete/steel construction types. While not exhaustive of all the possible bridge configurations, the UTS should provide enough variety to cover most, if not all, possible permutations of bridge elements and overall bridge designs.

The UTS provides a common basis to validate the capabilities of software to correctly model, map data, export, import, and display data, based on the information requirements of the AASHTO publication [_"Information Delivery Manual (IDM) for the Design to Construction Data Exchange for Highway Bridges, 1st Edition"_](https://store.transportation.org/Item/CollectionDetail?ID=241).

### Exclusions
The following elements, elements types, system types, and bridge designs are explicitly excluded from this version of the test suite, but may part of future exchange development and testing.
 - Timber-based elements and bridges
 - Cable-stayed, or suspension, bridges
 - Movable bridges
 - Steel Truss bridges
 - "Other" materials, unless explicitly noted
 - Agency-Defined NBEs and BMEs
 - Independent Agency-Defined Elements

## Usage
### Model Authoring and Export
The UTS is to be used by BIM-authoring software vendors to provide:
- Modeling instructions of bridge elements, assemblies, and complete bridges, including indicating expected level of geometric detail
- Mapping of modeled elements to the IFC4.3.x schema, including object and relational classes, as well as property sets and properties
- Mapping of additional custom properties
- Specific values for attributes and properties based on respective elements and/or assemblies

The IFC4.3.x schema mappings are based on the official buildingSMART International/ISO published version of the schema, with export specified by the official bSI **Alignment-based Reference View (AbRV)** base MVD. By executing the Test Instructions (TIs), the vendors will export the results of each TI from their respective software and have the results validated. The bSI Information Delivery Specification (IDS) will be used to establish the criteria for each TI export. If needed, validation will continue until the results are deemed "correct".

### Model Import and Viewing/Analysis
Once correctly exported TIs are complete, software vendors who will be receiving/importing the resulting models to validate their ability to correctly read and display the information. This validation will require more manual examination and comparison to benchmark results. If needed, such validation will continue until the imported results are deemed "correct".


