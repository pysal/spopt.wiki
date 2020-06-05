> # Model Inventory for Region

The goal of this document is to identify *potential* models for inclusion in the region subpackage.




## Geosnap

- [ward_spatial](https://github.com/spatialucr/geosnap/blob/master/geosnap/analyze/cluster.py#L339)
- [spenc](https://github.com/spatialucr/geosnap/blob/master/geosnap/analyze/cluster.py#L363)
- [skater](https://github.com/spatialucr/geosnap/blob/master/geosnap/analyze/cluster.py#L390)
- [azp](https://github.com/spatialucr/geosnap/blob/master/geosnap/analyze/cluster.py#L421)
- [maxp](https://github.com/spatialucr/geosnap/blob/master/geosnap/analyze/cluster.py#L443)

## From Region
- R (models)
  * Rgeoda: SKATER, REDCAP, Max-p
  * sdpt3r: gpp (Graph Partitioning Problem)
  * [R Boost Graph Library](https://www.rdocumentation.org/packages/RBGL/versions/1.48.1)

- R (applications)
  * [Phyloregion](https://www.biorxiv.org/content/10.1101/2020.02.12.945691v1.full)R package for biogeographic regionalization and spatial conservation
  * [HiClimR](https://r-pkg.org/pkg/HiClimR)Hierarchical Climate Regionalization.
  * synoptReg Synoptic climate classification and spatial regionalization of environmental data. 
  * OpenLCA: deal with regionalized life cycle inventory and life cycle impact of agricultural products.
  * regioneR 

- Matlab
  * [grPartition.m](https://www.ece.ucsb.edu/~hespanha/software/grPartition.html)

## Other
- ArcGIS
  * [Locate Regions](https://desktop.arcgis.com/en/arcmap/latest/tools/spatial-analyst-toolbox/locate-regions.htm)
(Raster data) Identifies the best regions, or groups of contiguous cells, from an input utility (suitability) raster that satisfies a specified evaluation criterion and that meets identified shape, size, number, and interregional distance constraints.
  * [Grouping analysis](https://pro.arcgis.com/en/pro-app/tool-reference/spatial-statistics/grouping-analysis.htm)(Feater layer)
