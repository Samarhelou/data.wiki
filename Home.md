##To import the CSV data into Neo4j


1. get the .csv files from the '**10k CSV files**' folder at https://github.com/Samarhelou/data/tree/master/10k%20CSV%20files1.
2. copy the .csv files to your **graph.db/import** directory (create a new folder and name it 'import').
3. run the following Cypher queries

***
`create index on :EHR (id)`
***
`create index on :COMPOSITION (id)`
***
`create index on :EVALUATION (id)`
***
`create index on :OBSERVATION (id)`
***
`create index on :HISTORY (id)`
***
`create index on :STRUCTURE_TREE(id)`
***
`create index on :EVENT_CONTEXT (id)`
***
`create index on :POINT_EVENT(id)`
***
`create index on :CLUSTER (id)`
***
`create index on :ELEMENT (id)`


***

`LOAD CSV WITH HEADERS FROM "file:///First.csv" AS row
MERGE (comp:COMPOSITION{id:row.c_id,archetype_node_id:row.c_archetype_node_id, archetype_id:row.c_archetype_id, language:row.c_language, territory:row.c_territory, category:row.c_category, composer:row.c_composer, name:row.c_name})
MERGE (ehr:EHR{id:row.e_id})
MERGE (ehr)-[:composition]->(comp)
MERGE(eval:EVALUATION{id:row.ev_id,archetype_node_id:row.ev_archetype_node_id, archetype_id:row.ev_archetype_id, name:row.ev_name, language:row.ev_language, encoding:row.ev_encoding, subject:row.ev_subject})
MERGE (comp)-[:content]->(eval)
MERGE(struc:STRUCTURE_TREE{id:row.i_id,archetype_node_id:row.i_archetype_node_id, name:row.i_name})
MERGE (eval)-[:data]->(struc)
MERGE (el:ELEMENT{id:row.el_id, archetype_node_id:row.el_archetype_node_id, name:row.el_name, value:row.el_value})
MERGE (struc)-[:items]->(el)
;`

***
`LOAD CSV WITH HEADERS FROM "file:///Second_1.csv" AS row
MERGE (comp:COMPOSITION{id:row.c_id,archetype_node_id:row.c_archetype_node_id, archetype_id:row.c_archetype_id, language:row.c_language, territory:row.c_territory, category:row.c_category, composer:row.c_composer, name:row.c_name})
MERGE (ehr:EHR{id:row.e_id})
MERGE (ehr)-[:composition]->(comp)
MERGE(eval:EVALUATION{id:row.ev_id,archetype_node_id:row.ev_archetype_node_id, archetype_id:row.ev_archetype_id, name:row.ev_name, language:row.ev_language, encoding:row.ev_encoding, subject:row.ev_subject})
MERGE (comp)-[:content]->(eval)
MERGE(struc:STRUCTURE_TREE{id:row.i_id,archetype_node_id:row.i_archetype_node_id, name:row.i_name})
MERGE (eval)-[:data]->(struc)
MERGE (el:ELEMENT{id:row.el_id, archetype_node_id:row.el_archetype_node_id, name:row.el_name, value:row.el_value})
MERGE (struc)-[:items]->(el)
;`

***

`LOAD CSV WITH HEADERS FROM "file:///Second_2.csv" AS row
MERGE (comp:COMPOSITION{id:row.c_id,archetype_node_id:row.c_archetype_node_id, archetype_id:row.c_archetype_id, language:row.c_language, territory:row.c_territory, category:row.c_category, composer:row.c_composer, name:row.c_name})
MERGE (ehr:EHR{id:row.e_id})
MERGE (ehr)-[:composition]->(comp)
MERGE(eval:EVALUATION{id:row.ev_id,archetype_node_id:row.ev_archetype_node_id, archetype_id:row.ev_archetype_id, name:row.ev_name, language:row.ev_language, encoding:row.ev_encoding, subject:row.ev_subject})
MERGE (comp)-[:content]->(eval)
MERGE(struc:STRUCTURE_TREE{id:row.i_id,archetype_node_id:row.i_archetype_node_id, name:row.i_name})
MERGE (eval)-[:data]->(struc)
MERGE (clu:CLUSTER{id:row.cl_id, archetype_id:row.cl_archetype_id, name:row.cl_name})
MERGE (el:ELEMENT{id:row.el_id, archetype_node_id:row.el_archetype_node_id, name:row.el_name, value:row.el_value, cluster_id:row.el_id_CLUSTER})
MERGE (clu)-[:items]->(el)
;`


***

`LOAD CSV WITH HEADERS FROM "file:///Second_2.csv" AS row
MATCH(struc:STRUCTURE_TREE{id:row.i_id})
MATCH (clu:CLUSTER{id:row.cl_id})
MERGE (struc)-[:items]->(clu)
;`

***
`LOAD CSV WITH HEADERS FROM "file:///Third_1.csv" AS row
MERGE (ehr:EHR{id:row.e_id})
MERGE (comp:COMPOSITION{id:row.c_id,archetype_node_id:row.c_archetype_node_id, archetype_id:row.c_archetype_id, language:row.c_language, territory:row.c_territory, category:row.c_category, composer:row.c_composer, name:row.c_name})
MERGE(obs:OBSERVATION{id:row.ob_id,archetype_node_id:row.ob_archetype_node_id, archetype_id:row.ob_archetype_id, name:row.ob_name, language:row.ob_language, encoding:row.ob_encoding, subject:row.ob_subject})
MERGE (comp)-[:content]->(obs)
MERGE(his:HISTORY{id:row.his_id, archetype_node_id:row.his_archetype_node_id, name:row.his_name, origin:row.his_origin})
MERGE (pt:POINT_EVENT{id:row.pt_id, archetype_node_id:row.pt_archetype_node_id, name:row.pt_name, time:row.pt_time})
MERGE(struc:STRUCTURE_TREE{id:row.i_id,archetype_node_id:row.i_archetype_node_id, name:row.i_name})
MERGE (clu:CLUSTER{id:row.cl_id, archetype_id:row.cl_archetype_id, name:row.cl_name})
MERGE (el:ELEMENT{id:row.el_id, archetype_node_id:row.el_archetype_node_id, name:row.el_name, value:row.el_value, cluster_id:row.el_id_CLUSTER})
MERGE (clu)-[:items]->(el)
;`

***

`LOAD CSV WITH HEADERS FROM "file:///Third_1.csv" AS row
MATCH(comp:COMPOSITION{id:row.c_id})
MATCH (ehr:EHR{id:row.e_id})
MERGE (ehr)-[:composition]->(comp)
MATCH(obs:OBSERVATION{id:row.ob_id})
MATCH(his:HISTORY{id:row.his_id})
MERGE (obs)-[:data]->(his)
MATCH(his:HISTORY{id:row.his_id})
MATCH (pt:POINT_EVENT{id:row.pt_id})
MERGE (his)-[:events]->(pt)
MATCH (pt:POINT_EVENT{id:row.pt_id})
MATCH(struc:STRUCTURE_TREE{id:row.i_id})
MERGE (pt)-[:data]->(struc)
MATCH(struc:STRUCTURE_TREE{id:row.i_id})
MATCH (clu:CLUSTER{id:row.cl_id})
MERGE (struc)-[:items]->(clu);`


***
`LOAD CSV WITH HEADERS FROM "file:///Third_2.csv" AS row
MERGE (ehr:EHR{id:row.e_id})
MERGE (comp:COMPOSITION{id:row.c_id,archetype_node_id:row.c_archetype_node_id, archetype_id:row.c_archetype_id, language:row.c_language, territory:row.c_territory, category:row.c_category, composer:row.c_composer, name:row.c_name})
MERGE(obs:OBSERVATION{id:row.ob_id,archetype_node_id:row.ob_archetype_node_id, archetype_id:row.ob_archetype_id, name:row.ob_name, language:row.ob_language, encoding:row.ob_encoding, subject:row.ob_subject})
MERGE (comp)-[:content]->(obs)
MERGE(his:HISTORY{id:row.his_id, archetype_node_id:row.his_archetype_node_id, name:row.his_name, origin:row.his_origin})
MERGE (pt:POINT_EVENT{id:row.pt_id, archetype_node_id:row.pt_archetype_node_id, name:row.pt_name, time:row.pt_time})
MERGE(struc:STRUCTURE_TREE{id:row.i_id,archetype_node_id:row.i_archetype_node_id, name:row.i_name})
MERGE (clu:CLUSTER{id:row.cl_id, archetype_id:row.cl_archetype_id, name:row.cl_name})
MERGE (el:ELEMENT{id:row.el_id, archetype_node_id:row.el_archetype_node_id, name:row.el_name, value:row.el_value, cluster_id:row.el_id_CLUSTER})
MERGE (clu)-[:items]->(el)
;`

***
`LOAD CSV WITH HEADERS FROM "file:///Third_2.csv" AS row
MATCH(comp:COMPOSITION{id:row.c_id})
MATCH (ehr:EHR{id:row.e_id})
MERGE (ehr)-[:composition]->(comp)
MATCH(obs:OBSERVATION{id:row.ob_id})
MATCH(his:HISTORY{id:row.his_id})
MERGE (obs)-[:data]->(his)
MATCH(his:HISTORY{id:row.his_id})
MATCH (pt:POINT_EVENT{id:row.pt_id})
MERGE (his)-[:events]->(pt)
MATCH (pt:POINT_EVENT{id:row.pt_id})
MATCH(struc:STRUCTURE_TREE{id:row.i_id})
MERGE (pt)-[:data]->(struc)
MATCH(struc:STRUCTURE_TREE{id:row.i_id})
MATCH (clu:CLUSTER{id:row.cl_id})
MERGE (struc)-[:items]->(clu);`


***
`LOAD CSV WITH HEADERS FROM "file:///Fourth.csv" AS row
MERGE (comp:COMPOSITION{id:row.c_id,archetype_node_id:row.c_archetype_node_id, archetype_id:row.c_archetype_id, language:row.c_language, territory:row.c_territory, category:row.c_category, composer:row.c_composer, name:row.c_name})
MERGE (ehr:EHR{id:row.e_id})
MERGE (ehr)-[:composition]->(comp)
MERGE(evt:EVENT_CONTEXT{id:row.evt_id,start_time:row.evt_start_time, setting:row.evt_setting})
MERGE (comp)-[:context]->(evt)
MERGE(struc:STRUCTURE_TREE{id:row.i_id,archetype_node_id:row.i_archetype_node_id, name:row.i_name})
MERGE (evt)-[:other_context]->(struc)
MERGE (clu:CLUSTER{id:row.cl_id, archetype_id:row.cl_archetype_id, name:row.cl_name})
MERGE (el:ELEMENT{id:row.el_id, archetype_node_id:row.el_archetype_node_id, name:row.el_name, value:row.el_value, cluster_id:row.el_id_CLUSTER})
MERGE (clu)-[:items]->(el)
;`

***
`LOAD CSV WITH HEADERS FROM "file:///Fourth.csv" AS row
MATCH(struc:STRUCTURE_TREE{id:row.i_id})
MATCH (clu:CLUSTER{id:row.cl_id})
MERGE (struc)-[:items]->(clu)
;`

***

## To visualize one EHR record, run the following Cypher query

`match (n:EHR) with n limit 1 return (n)-[*]->();`