Solving GIS problems.

## TOC
- [PSQL & Postgis](#psql)
  - [Queries](#queries)
- [Viewing data in Arcmap](#arcmap)
  - [Projections](#projections)


## PSQL

### Queries

- Count features per facet
'''
SELECT p.facet_num, count(l.geom) AS total FROM truth_model_10000 p LEFT JOIN hazard_counts_selection_gte40cm l ON st_intersects(p.geom, l.geom) GROUP BY p.facet_num;
'''

## Arcmap
At work, we utilize GIS tools to visualize and map small, irregular space bodies. Since GIS tools are currently based on the Earth with some application to major planets all of which are spherical, we have had to be creative with our solutions.

### Projections
- Simple-cylindrical
- Equirectangular
- Sinusoidal 