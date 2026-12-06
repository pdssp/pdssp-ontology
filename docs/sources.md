# Sources of the PDSSP thesaurus

Where each value in `vocab/thesaurus/` comes from, and how it was checked.
The machine-readable version is the `dct:source` list on each
`skos:ConceptScheme`; this page says what was taken from each source.
Accessed on 2026-10-18 unless stated otherwise.

## Seed values

| Source | Used for |
|---|---|
| ODE STAC catalogue, staging (<https://odestac.staging.stacplanet.pdssp.eu/collections>): the 5 MRO collections (HiRISE EDR, RDR, DTM, anaglyph; CTX EDR) and one Item each, plus CQL2 searches for the unusual targets | Which targets, platforms, instruments, missions, bands and CRS to create, and the source spellings kept as alt/hidden labels ("MARS RECONNAISSANCE ORBITER (MRO)", "HIRISE", "Jupitr", "Mgs"). The searches identified "Comet" (ISON 2013, Siding Spring 2014, 3I/ATLAS 2025) and "Mgs" (Mars Global Surveyor, Nov. 2006) from the Item descriptions and dates. |
| MESSENGER MDIS EDR archive, PDS Imaging node volume MSGRMDS_1001 (<https://pds-imaging.jpl.nasa.gov/data/messenger/MSGRMDS_1001/>): `CATALOG/MDIS_EDR_DS.CAT`, `CATALOG/MDIS_WAC_INST.CAT`, `DOCUMENT/MDISEDRSIS.TXT`, and the RAW GeoPackage evidence of the request `2026-12-07-mess-mdis-edr` (agent-derived). Accessed 2026-12-07 | Targets Mercury, Venus, Saturn, Uranus, Neptune, 2P/Encke, the nine named stars (TARGET.CAT TARGET_TYPE STAR) and the archive spellings "FOMAHAULT", "2P/ENCKE 1 (1818 W1)", "C/ISON (2012 S1)" (hidden labels); platform MESSENGER ("MESS", "MESSENGER (MESS)"); the MDIS WAC and NAC instruments (INSTRUMENT_NAME, INSTRUMENT_ID); the MDIS camera descriptions (field of view, filter wheel, spectral range) |

## Identifiers and alignments

| Source | Used for | Scheme(s) |
|---|---|---|
| NAIF ID table, <https://naif.jpl.nasa.gov/pub/naif/toolkit_docs/C/req/naif_ids.html> | `pdssp:naifId` of planets, satellites and spacecraft (Mars 499, Phobos 401, Deimos 402, Earth 399, Moon 301, Jupiter 599, MGS −94, MRO −74) | target, platform |
| NAIF ID table, same page, accessed 2026-12-07 | Mercury 199, Venus 299, Saturn 699, Uranus 799, Neptune 899, MESSENGER −236, comet Encke 1000025 | target, platform |
| MRO frames kernel `mro_v17.tf`, <https://naif.jpl.nasa.gov/pub/naif/MRO/kernels/fk/mro_v17.tf> | `pdssp:naifId` of HiRISE (−74699) and CTX (−74021) | instrument |
| MESSENGER MDIS instrument kernel `msgr_mdis_v160.ti` (NAIF_BODY_CODE), <https://naif.jpl.nasa.gov/pub/naif/pds/data/mess-e_v_h-spice-6-v1.0/messsp_1000/data/ik/msgr_mdis_v160.ti>, consistent with the frames kernel `msgr_v231.tf`. Accessed 2026-12-07 | `pdssp:naifId` of MDIS-WAC (−236800) and MDIS-NAC (−236820) | instrument |
| JPL Horizons lookup API, <https://ssd.jpl.nasa.gov/api/horizons_lookup.api> | SPK-ID of C/2012 S1 (1003203), C/2013 A1 (1003228), 3I/ATLAS = C/2025 N1 (1004083) | target |
| JPL Small-Body Database API, <https://ssd-api.jpl.nasa.gov/sbdb.api> (and the Horizons lookup API). Accessed 2026-12-07 | 2P/Encke: full name "2P/Encke" (prefLabel), SPK-ID 1000025, orbit class Encke-type, period 1210 d | target |
| IAU Catalog of Star Names (WGSN), <https://www.pas.rochester.edu/~emamajek/WGSN/IAU-CSN.txt> (last updated 2022-04-04). Accessed 2026-12-07 | prefLabel and Bayer designation of the named stars Sirius, Mirzam, Arcturus, Rigel, Fomalhaut, Alioth, Vega (Eta Carinae and Epsilon Centauri have no IAU name: Wikidata label = PDS4 title). SIMBAD TAP was unavailable (HTTP 404) that day | target |
| NSSDCA Master Catalog, <https://nssdc.gsfc.nasa.gov/nmc/spacecraft/display.action?id=2004-030A>. Accessed 2026-12-07 | MESSENGER: COSPAR ID 2004-030A (also on Wikidata), launch 3 August 2004, Mercury orbit insertion 18 March 2011, impact 30 April 2015 | platform |
| Wikidata (`wbsearchentities` API) | `skos:exactMatch wd:…` of every target, platform and instrument; `closeMatch` for the mission (the item describes the spacecraft). 2026-12-07: Mercury Q308, Venus Q313, Saturn Q193, Uranus Q324, Neptune Q332, Encke Q166940, star Q523, MESSENGER Q182539 (NAIF/COSPAR claims checked); stars Sirius Q3409, Mirzam Q13415, Arcturus Q12985, Eta Carinae Q12185, Rigel Q12126, Fomalhaut Q13169, Epsilon Centauri Q14228, Alioth Q13091, Vega Q3427; no item found for MDIS or its cameras | target, platform, instrument, mission |
| PDS registry API, <https://pds.mcp.nasa.gov/api/search/1/products/{lid}> | PDS4 context products (LIDs), each one resolved before use. Not found: C/2013 A1 (Siding Spring); MGS exists only as an instrument host (`closeMatch`). 2026-12-07: planet.mercury/venus/saturn/uranus/neptune, comet.2p_encke, spacecraft.mess, mdis-wac.mess, mdis-nac.mess, mission.messenger all resolved; stars (title search on Product_Context): star.alf_cma, bet_cma, alf_boo, eta_car, bet_ori, alf_psa, eps_cen, alf_lyr; none for Alioth | target, platform, instrument, mission |
| PADC EPN target-class, <http://voparis-ns.obspm.fr/rdf/epn/2.0/target-class/2024-11-04> (snapshot in `vocab/external/`) | The 15 target classes, one to one (`exactMatch`, notation = PADC id) | target class |
| USGS Thesaurus, <https://apps.usgs.gov/thesaurus/download/USGSThesaurus.rdf> | Product type and method concepts (`exact/close/relatedMatch`); for methods, the USGS scope notes are kept verbatim as `skos:scopeNote`, next to a PDSSP `skos:definition` written for planetary data (USGS has no `skos:definition`) | product type, method |
| Unified Astronomy Thesaurus 6.0.0, <https://github.com/astrothesaurus/UAT/releases/tag/v6.0.0> (label snapshot `vocab/external/uat-labels.json`) | `exact/close/broad/narrowMatch` to UAT concepts, chosen by reading the UAT labels and broader terms | target, target class, platform, instrument |
| OGC definitions server, IAU 2015 CRS, <http://www.opengis.net/def/crs/IAU/2015/> | Name, axes (49901: longitude positive west; 49900, 49902: east) and radius of the Mars CRS, read from the GML definitions | CRS |
| OGC definitions server, same, accessed 2026-12-07 | Name, axes and radius of 19900 (Mercury sphere, user choice over 19902) and 29900 (Venus sphere; 29901 and 29902 are not served), read from the GML definitions. 19902, 39900 and 39902 were read but not added (not used) | CRS |
| Archinal et al. 2018, IAU WGCCRE report, <https://doi.org/10.1007/s10569-017-9805-5> | Source of the IAU coordinate systems, as cited by the OGC definitions | CRS |
| IVOA messenger vocabulary 2020-08-26, <http://www.ivoa.net/rdf/messenger> (snapshot `vocab/external/ivoa-messenger.desise.json`) | The 9 photon terms of the Wavelength Type scheme (`exactMatch`, notation = IVOA id), their wavelength bounds (energy bounds converted with λ = 1.23984 µm·eV / E); the wavelength types of each band (`pdssp:wavelengthType`: every domain its centre ± FWHM/2 covers) | wavelength type, band |
| Bell et al. 2013, <https://doi.org/10.1555/mars.2013.0001> | CTX band centre 611 ± 189 nm (as cited in the ODE CTX Item) | band |
| MESSENGER MDIS: `CATALOG/MDIS_WAC_INST.CAT` ("Filters Bandpasses" table) and `DOCUMENT/MDISEDRSIS.TXT` (MDISBPWa table, sample label) of <https://pds-imaging.jpl.nasa.gov/data/messenger/MSGRMDS_1001/>. Accessed 2026-12-07 | The 12 WAC filters and the NAC band: centre and bandpass width (INST.CAT), notation = SIS nominal FILTER_NAME, filter letters; label spellings "750 BW 5" (SIS sample label) and "700 BW 600", "748 BP 53" (RAW product labels, request 2026-12-07-mess-mdis-edr) | band |
| ODE Items (`eo:center_wavelength`, `eo:full_width_half_max`) | HiRISE band centres and widths (0.5/0.2, 0.7/0.3, 0.9/0.3 µm). Catalogue values, not re-checked against the instrument paper | band |

## Analyses behind modelling choices

| Source | Finding |
|---|---|
| OGC Topic 20 / ISO 19156:2023 (OMS), <https://docs.ogc.org/as/20-082r4/20-082r4.html> | Attribute list of Observation, ObservationCollection, parameter, metadata, used to review the `oms-anchors` |
| SOSA/SSN 2023 edition, <https://www.w3.org/TR/vocab-ssn-2023/>, RDF in <https://github.com/w3c/sdw-sosa-ssn> (`sosa-oms.ttl`); snapshot of commit 610c0ae in `vocab/external/sosa-2023` | Names of the OMS concepts of every STAC field and EPN-TAP column (`pdssp:omsConcept`: `sosa-oms:observationType`, `sosa-oms:parameter`, `sosa-oms:metadata`, `sosa-oms:madeOnPlatform`, `sosa:isMemberOf`, `sosa:hasResult`…), and the links `sosa:isHostedBy`, `sosa:deployedOnPlatform`, `sosa:isSubSystemOf` of the thesaurus. Still a W3C Working Draft; CI checks every term used exists in the snapshot |
| PDS3 SCR 3-1162, <https://pds-engineering.jpl.nasa.gov/wp-content/uploads/documents/standards/SCRs/3-1162_au/SCR_3-1162_v2.pdf> | PDS3 `SOLAR_DISTANCE` defaults to km since 1989; AU allowed since 2009 when stated in the label |
| EPN-TAP 2.0, <https://www.ivoa.net/documents/EPNTAP/20220822/REC-EPNTAP-2.0.html> | `sun_distance_min/max` in AU |
| ssys STAC extension, <https://github.com/stac-extensions/ssys> | v1.1.1 (latest) defines only `ssys:targets`, `ssys:target_class`, `ssys:local_time`; v1.2.0 does not exist |

## Refreshing

`uv run python -m pdssp_ontology.fetch_external` re-downloads the PADC
vocabularies and the UAT label table at their pinned releases. CI checks
that every target-class notation is a PADC term and that every UAT link
points at an existing, non-deprecated concept.
