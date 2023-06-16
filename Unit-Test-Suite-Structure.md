The UTS is structured into "levels", starting with the most basic elements at Level 1 and progressing in complexity up to whole bridges in Level 4.

| Level | Name         | Description                                                               | Tested Concepts                                                                                                              |
|:-----:|:-------------|:--------------------------------------------------------------------------|:------------------------------------------------|
|   1   | Elements     | Basic elements of bridge construction in steel and concrete material permutations, <br>as well as all relevant geometric permutations | - Geometry: using standard and custom profiles<br>- Material: Steel & concrete (PRC, RC)<br>- Properties:                    |
|   2   | Arrays       | Simple arrays of similar basic elements, mimicking typical repetitive <br>constructions                                              | - Object Types<br>- Object Type Properties<br>- Instance overrides of Types and Type Properties<br>- Spatial Hierarchy       |
|   3   | Aggregations | Aggregation of elements and needed connections/interfaces into typical <br>substructures and superstructures (e.g., Pier, Abutment, Span)       | - IfcFacilityElement<br>- IfcElementAssembly<br>- Connections/Bearings/Interfaces<br>- IfcRelConnects<br>- Spatial Hierarchy |
|   4   | Bridges      | Examples of complete supported bridge designs                                                                                        | - IfcAlignment<br>- Geolocation<br>- Project hierarchy including Project, Site, Facility, ….                                 |

**Level 1 - Elements** is based on the **National Bridge Elements (NBEs)** and **Bridge Management Elements (BMEs)**, as defined in the [_"Manual for Bridge Element Inspection, 2nd Edition with 2022 Interim Revisions"_](https://store.transportation.org/Item/CollectionDetail?ID=181)" by AASHTO, as well as "Chapter 3 - Scope" of "Part One: Industry Use Narrative" of the [_"Information Delivery Manual (IDM) for the Design to Construction Data Exchange for Highway Bridges, 1st Edition"_](https://store.transportation.org/Item/CollectionDetail?ID=241). 

All other levels are logical aggregations of the elements growing in complexity. IFC concepts tested for each entry in each level are defined by the exchange requirements of the IDM and resulting Model View Definition (MVD) and Information Delivery Specification (IDS). The tested concepts for each Test Instruction (TI) will be provided as a table (xlsx/csv).

### General Notes:			
1. PSC = Prestressed Concrete (aka Precast), RC = Reinforced Concrete (aka Cast-in-Place)			
2. All concrete-based elements should include reinforcing, conduits, electrical boxes, and embedded plates.	
3. Any integral supports for appertanances not included in the scope (e.g., signs, lights) should be included.			
4. The Level of Geometric Detail is based on previous construction documentation delivery standards.		
5. Elements are modeled in their in situ, fully dead loaded state, no cambering is shown.
