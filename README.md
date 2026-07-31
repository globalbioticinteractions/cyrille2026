[![GloBI Review by Elton](../../actions/workflows/review.yml/badge.svg)](../../actions/workflows/review.yml) [![GloBI](https://api.globalbioticinteractions.org/interaction.svg?accordingTo=globi:globalbioticinteractions/cyrille2026&refutes=true&refutes=false)](https://globalbioticinteractions.org/?accordingTo=globi:globalbioticinteractions/cyrille2026)

Configuration to help Global Biotic Interactions (GloBI, https://globalbioticinteractions.org) index: 

Cyrille, N., Lelièvre, Y., Dumbardon-Martial, E. et al. Wild insect flower visitor assemblages and resource use in tropical gardens: driven by floral offer, modulated by honeybees. Biodivers Conserv 35, 213 (2026). https://doi.org/10.1007/s10531-026-03395-9

# Provenance

## for humans

Supplementary file ```10531_2026_3395_MOESM2_ESM.xlsx``` was retrieved from https://media.springernature.com/original/springer-static/esm/art%3A10.1007%2Fs10531-026-03395-9/MediaObjects/10531_2026_3395_MOESM2_ESM.xlsx on 2026-07-31 via:

```
preston track \
 --algo md5 \
 https://media.springernature.com/original/springer-static/esm/art%3A10.1007%2Fs10531-026-03395-9/MediaObjects/10531_2026_3395_MOESM2_ESM.xlsx
```

 This file was then automatically converted to json-lines using ```preston xlsx-stream``` via

```
preston alias --algo md5 \
 | grep 10531_2026_3395_MOESM2_ESM \
 | preston xlsx-stream \
 > 10531_2026_3395_MOESM2_ESM.xlsx.json
```

Then, the table ```Plant-Insect%20interactions``` was converted into a tab-separated values file using:

```
cat 10531_2026_3395_MOESM2_ESM.xlsx.json \
 | grep Plant-Insect%20interactions \
 | mlr --ijsonl --otsvlite cat \
 > 10531_2026_3395_MOESM2_ESM_Plant-Insect-Interactions.tsv
```

with the first record printed via

```
cat 10531_2026_3395_MOESM2_ESM_Plant-Insect-Interactions.tsv \
 | head -2 \
 | mlr --itsvlite --oxtab cat
```

being

```
http://www.w3.org/ns/prov#wasDerivedFrom line:xlsx:hash://md5/e30629b27e502e131b9fbb6a6222e7bf!/Plant-Insect%20interactions!/L2
http://purl.org/dc/elements/1.1/format   application/vnd.openxmlformats-officedocument.spreadsheetml.sheet
Period                                   P1
Date                                     01/10/22
Site                                     G4
Transect                                 1
Subsection                               1.1
L_Subsection_m                           15
H_start                                  9:28
H_end                                    9:36
Num_sp                                   3
Insect_genus                             Polites
Insect_species                           ophites
Insect_Best_ID                           CONCATENATE(J2," ",K2)
Insect_family                            Hesperiidae
Insect_sex                               NA
Plant_genus                              Sphagneticola
Plant_species                            trilobata
Plant_Best_ID                            CONCATENATE(O2," ",P2)
Plant_family                             Asteraceae
```

## for machines

```preston history --algo md5```

produced:

```
<hash://md5/bb52cc5d14c921ca8f15a5f367bc7a6d> <http://www.w3.org/ns/prov#wasDerivedFrom> <hash://md5/5ecb1985af14ecc1666a09c1b40b1763> .
<urn:uuid:0659a54f-b713-4f86-a917-5be166a14110> <http://purl.org/pav/hasVersion> <hash://md5/5ecb1985af14ecc1666a09c1b40b1763> .
```

with ```preston ls --algo md5``` being:

```
<https://preston.guoda.bio> <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> <http://www.w3.org/ns/prov#SoftwareAgent> <urn:uuid:b5e30fb1-dc19-4cfc-88d2-04e6ae0bc972> .
<https://preston.guoda.bio> <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> <http://www.w3.org/ns/prov#Agent> <urn:uuid:b5e30fb1-dc19-4cfc-88d2-04e6ae0bc972> .
<https://preston.guoda.bio> <http://purl.org/dc/terms/description> "Preston is a software program that finds, archives and provides access to biodiversity datasets."@en <urn:uuid:b5e30fb1-dc19-4cfc-88d2-04e6ae0bc972> .
<urn:uuid:b5e30fb1-dc19-4cfc-88d2-04e6ae0bc972> <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> <http://www.w3.org/ns/prov#Activity> <urn:uuid:b5e30fb1-dc19-4cfc-88d2-04e6ae0bc972> .
<urn:uuid:b5e30fb1-dc19-4cfc-88d2-04e6ae0bc972> <http://purl.org/dc/terms/description> "A crawl event that discovers biodiversity archives."@en <urn:uuid:b5e30fb1-dc19-4cfc-88d2-04e6ae0bc972> .
<urn:uuid:b5e30fb1-dc19-4cfc-88d2-04e6ae0bc972> <http://www.w3.org/ns/prov#startedAtTime> "2026-07-31T12:39:25.065Z"^^<http://www.w3.org/2001/XMLSchema#dateTime> <urn:uuid:b5e30fb1-dc19-4cfc-88d2-04e6ae0bc972> .
<urn:uuid:b5e30fb1-dc19-4cfc-88d2-04e6ae0bc972> <http://www.w3.org/ns/prov#wasStartedBy> <https://preston.guoda.bio> <urn:uuid:b5e30fb1-dc19-4cfc-88d2-04e6ae0bc972> .
<https://doi.org/10.5281/zenodo.1410543> <http://www.w3.org/ns/prov#usedBy> <urn:uuid:b5e30fb1-dc19-4cfc-88d2-04e6ae0bc972> <urn:uuid:b5e30fb1-dc19-4cfc-88d2-04e6ae0bc972> .
<https://doi.org/10.5281/zenodo.1410543> <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> <http://purl.org/dc/dcmitype/Software> <urn:uuid:b5e30fb1-dc19-4cfc-88d2-04e6ae0bc972> .
<https://doi.org/10.5281/zenodo.1410543> <http://purl.org/dc/terms/bibliographicCitation> "Jorrit Poelen, Icaro Alzuru, & Michael Elliott. 2018-2026. Preston: a biodiversity dataset tracker (Version 0.11.7@89924ba4e84f906f56e5908b16bfc03226654565) [Software]. Zenodo. https://doi.org/10.5281/zenodo.1410543"@en <urn:uuid:b5e30fb1-dc19-4cfc-88d2-04e6ae0bc972> .
<urn:uuid:0659a54f-b713-4f86-a917-5be166a14110> <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> <http://www.w3.org/ns/prov#Entity> <urn:uuid:b5e30fb1-dc19-4cfc-88d2-04e6ae0bc972> .
<urn:uuid:0659a54f-b713-4f86-a917-5be166a14110> <http://purl.org/dc/terms/description> "A biodiversity dataset graph archive."@en <urn:uuid:b5e30fb1-dc19-4cfc-88d2-04e6ae0bc972> .
<hash://md5/5ecb1985af14ecc1666a09c1b40b1763> <http://www.w3.org/ns/prov#usedBy> <urn:uuid:b5e30fb1-dc19-4cfc-88d2-04e6ae0bc972> <urn:uuid:b5e30fb1-dc19-4cfc-88d2-04e6ae0bc972> .
<hash://md5/4b21dce4fe347da60acb574be7f7fa10> <http://www.w3.org/ns/prov#wasGeneratedBy> <urn:uuid:457ca683-eb6a-491d-b0d3-fe6085251f88> <urn:uuid:457ca683-eb6a-491d-b0d3-fe6085251f88> .
<hash://md5/4b21dce4fe347da60acb574be7f7fa10> <http://www.w3.org/ns/prov#qualifiedGeneration> <urn:uuid:457ca683-eb6a-491d-b0d3-fe6085251f88> <urn:uuid:457ca683-eb6a-491d-b0d3-fe6085251f88> .
<urn:uuid:457ca683-eb6a-491d-b0d3-fe6085251f88> <http://www.w3.org/ns/prov#generatedAtTime> "2026-07-31T12:39:25.692Z"^^<http://www.w3.org/2001/XMLSchema#dateTime> <urn:uuid:457ca683-eb6a-491d-b0d3-fe6085251f88> .
<urn:uuid:457ca683-eb6a-491d-b0d3-fe6085251f88> <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> <http://www.w3.org/ns/prov#Generation> <urn:uuid:457ca683-eb6a-491d-b0d3-fe6085251f88> .
<urn:uuid:457ca683-eb6a-491d-b0d3-fe6085251f88> <http://www.w3.org/ns/prov#wasInformedBy> <urn:uuid:b5e30fb1-dc19-4cfc-88d2-04e6ae0bc972> <urn:uuid:457ca683-eb6a-491d-b0d3-fe6085251f88> .
<urn:uuid:457ca683-eb6a-491d-b0d3-fe6085251f88> <http://www.w3.org/ns/prov#used> <https://media.springernature.com/original/springer-static/esm/art%3A10.1007%2Fs10531-026-03395-9/MediaObjects/10531_2026_3395_MOESM5_ESM.xlsx> <urn:uuid:457ca683-eb6a-491d-b0d3-fe6085251f88> .
<https://media.springernature.com/original/springer-static/esm/art%3A10.1007%2Fs10531-026-03395-9/MediaObjects/10531_2026_3395_MOESM5_ESM.xlsx> <http://purl.org/pav/hasVersion> <hash://md5/4b21dce4fe347da60acb574be7f7fa10> <urn:uuid:457ca683-eb6a-491d-b0d3-fe6085251f88> .
<https://preston.guoda.bio> <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> <http://www.w3.org/ns/prov#SoftwareAgent> <urn:uuid:7d6fead4-e82a-4eae-b4a5-d2e46c7f43f1> .
<https://preston.guoda.bio> <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> <http://www.w3.org/ns/prov#Agent> <urn:uuid:7d6fead4-e82a-4eae-b4a5-d2e46c7f43f1> .
<https://preston.guoda.bio> <http://purl.org/dc/terms/description> "Preston is a software program that finds, archives and provides access to biodiversity datasets."@en <urn:uuid:7d6fead4-e82a-4eae-b4a5-d2e46c7f43f1> .
<urn:uuid:7d6fead4-e82a-4eae-b4a5-d2e46c7f43f1> <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> <http://www.w3.org/ns/prov#Activity> <urn:uuid:7d6fead4-e82a-4eae-b4a5-d2e46c7f43f1> .
<urn:uuid:7d6fead4-e82a-4eae-b4a5-d2e46c7f43f1> <http://purl.org/dc/terms/description> "A crawl event that discovers biodiversity archives."@en <urn:uuid:7d6fead4-e82a-4eae-b4a5-d2e46c7f43f1> .
<urn:uuid:7d6fead4-e82a-4eae-b4a5-d2e46c7f43f1> <http://www.w3.org/ns/prov#startedAtTime> "2026-07-31T12:38:00.111Z"^^<http://www.w3.org/2001/XMLSchema#dateTime> <urn:uuid:7d6fead4-e82a-4eae-b4a5-d2e46c7f43f1> .
<urn:uuid:7d6fead4-e82a-4eae-b4a5-d2e46c7f43f1> <http://www.w3.org/ns/prov#wasStartedBy> <https://preston.guoda.bio> <urn:uuid:7d6fead4-e82a-4eae-b4a5-d2e46c7f43f1> .
<https://doi.org/10.5281/zenodo.1410543> <http://www.w3.org/ns/prov#usedBy> <urn:uuid:7d6fead4-e82a-4eae-b4a5-d2e46c7f43f1> <urn:uuid:7d6fead4-e82a-4eae-b4a5-d2e46c7f43f1> .
<https://doi.org/10.5281/zenodo.1410543> <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> <http://purl.org/dc/dcmitype/Software> <urn:uuid:7d6fead4-e82a-4eae-b4a5-d2e46c7f43f1> .
<https://doi.org/10.5281/zenodo.1410543> <http://purl.org/dc/terms/bibliographicCitation> "Jorrit Poelen, Icaro Alzuru, & Michael Elliott. 2018-2026. Preston: a biodiversity dataset tracker (Version 0.11.7@89924ba4e84f906f56e5908b16bfc03226654565) [Software]. Zenodo. https://doi.org/10.5281/zenodo.1410543"@en <urn:uuid:7d6fead4-e82a-4eae-b4a5-d2e46c7f43f1> .
<urn:uuid:0659a54f-b713-4f86-a917-5be166a14110> <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> <http://www.w3.org/ns/prov#Entity> <urn:uuid:7d6fead4-e82a-4eae-b4a5-d2e46c7f43f1> .
<urn:uuid:0659a54f-b713-4f86-a917-5be166a14110> <http://purl.org/dc/terms/description> "A biodiversity dataset graph archive."@en <urn:uuid:7d6fead4-e82a-4eae-b4a5-d2e46c7f43f1> .
<hash://md5/e30629b27e502e131b9fbb6a6222e7bf> <http://www.w3.org/ns/prov#wasGeneratedBy> <urn:uuid:b5382bdd-11e6-4418-8608-3aca9b36fa26> <urn:uuid:b5382bdd-11e6-4418-8608-3aca9b36fa26> .
<hash://md5/e30629b27e502e131b9fbb6a6222e7bf> <http://www.w3.org/ns/prov#qualifiedGeneration> <urn:uuid:b5382bdd-11e6-4418-8608-3aca9b36fa26> <urn:uuid:b5382bdd-11e6-4418-8608-3aca9b36fa26> .
<urn:uuid:b5382bdd-11e6-4418-8608-3aca9b36fa26> <http://www.w3.org/ns/prov#generatedAtTime> "2026-07-31T12:38:01.282Z"^^<http://www.w3.org/2001/XMLSchema#dateTime> <urn:uuid:b5382bdd-11e6-4418-8608-3aca9b36fa26> .
<urn:uuid:b5382bdd-11e6-4418-8608-3aca9b36fa26> <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> <http://www.w3.org/ns/prov#Generation> <urn:uuid:b5382bdd-11e6-4418-8608-3aca9b36fa26> .
<urn:uuid:b5382bdd-11e6-4418-8608-3aca9b36fa26> <http://www.w3.org/ns/prov#wasInformedBy> <urn:uuid:7d6fead4-e82a-4eae-b4a5-d2e46c7f43f1> <urn:uuid:b5382bdd-11e6-4418-8608-3aca9b36fa26> .
<urn:uuid:b5382bdd-11e6-4418-8608-3aca9b36fa26> <http://www.w3.org/ns/prov#used> <https://media.springernature.com/original/springer-static/esm/art%3A10.1007%2Fs10531-026-03395-9/MediaObjects/10531_2026_3395_MOESM2_ESM.xlsx> <urn:uuid:b5382bdd-11e6-4418-8608-3aca9b36fa26> .
<https://media.springernature.com/original/springer-static/esm/art%3A10.1007%2Fs10531-026-03395-9/MediaObjects/10531_2026_3395_MOESM2_ESM.xlsx> <http://purl.org/pav/hasVersion> <hash://md5/e30629b27e502e131b9fbb6a6222e7bf> <urn:uuid:b5382bdd-11e6-4418-8608-3aca9b36fa26> .
```
