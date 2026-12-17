TALENs
===========

Transcription activator-like effector nucleases (TALENs) are a useful tool for site-specific directed integration of payloads.
TALENs have been used to make the `SI DUAL acceptor lines <https://www.nature.com/articles/s41551-026-01677-9>`_ in the Leiden iPSC (LU99) line and in the `iPS11s <https://www.sciencedirect.com/science/article/pii/S1873506126001649?via%3Dihub#s0015>`_.

In the lab we currently have TALENs that target AAVS1 and CLYBL. Below are their respective pKG numbers and targets:

=================== =============================================== 
pKG0XXXX            Target       
=================== =============================================== 
1079                `AAVS1.L1 <https://www.addgene.org/52637/>`_
1080                `AAVS1.R1 <https://www.addgene.org/52638/>`_
1081                `CLYBL.L1 <https://www.addgene.org/62196/>`_
1082                `CLYBL.R1 <https://www.addgene.org/62197/>`_
4016                `CLYBL.L1 <https://www.addgene.org/252226/>`_               
4017                `CLYBL.R1 <https://www.addgene.org/252227/>`_                   
=================== ===============================================


iPSC line creation using TALENs
----------------------------------

**Day -1:** Seed 1x10^5 cells in a rhLaminin-521 coated 24-well one day prior.

**Day 0:** Transfect 600 ng of each plasmid using Lipofectamine STEM. See sample overview below:

**Lipofectamine STEM Transfection Overview (24-well format)**

+------+----------------------------------------------------------+-----------------------------+--------------------------------------------------+
| Step | Tube                                                     | Components                  | Amount per Well                                  |
+======+==========================================================+=============================+==================================================+
|| 1   || Tube 1                                                  || OptiMEM\                   || 22 µL\                                          |
||     ||                                                         || Lipofectamine Stem Reagent || 3 µL                                            |
+------+----------------------------------------------------------+-----------------------------+--------------------------------------------------+
|| 2   || Tube 2                                                  || OptiMEM\                   || 25 µL - DNA volume\                             |
||     ||                                                         || DNA                        || 600 ng each TALEN\+ 600 ng donor\+ 600 ng p53DD |
+------+----------------------------------------------------------+-----------------------------+--------------------------------------------------+
| 3    | Add Tube 2 into Tube 1 and mix well                      |                             |                                                  |
+------+----------------------------------------------------------+-----------------------------+--------------------------------------------------+
| 4    | Incubate 10 minutes at room temperature                  |                             |                                                  |
+------+----------------------------------------------------------+-----------------------------+--------------------------------------------------+
| 5    | Rinse cells with PBS -/- and add 0.5 mL OptiMEM          |                             |                                                  |
+------+----------------------------------------------------------+-----------------------------+--------------------------------------------------+
| 6    | Add 50 µL complex to each well and swirl to distribute   |                             |                                                  |
+------+----------------------------------------------------------+-----------------------------+--------------------------------------------------+
| 7    | Incubate 4 hours at 37°C with 5% CO₂                     |                             |                                                  |
+------+----------------------------------------------------------+-----------------------------+--------------------------------------------------+
| 8    | Add 0.5 mL warm StemFlex per well and incubate overnight |                             |                                                  |
+------+----------------------------------------------------------+-----------------------------+--------------------------------------------------+

**Day 1:** One day post transfection, perform a full media change.

**Day 2:** Allow cells to outgrow to 80% confluency before passaging.

**Day X:** Proceed to downstream `clonal selection protocols <clonal_isolation>` (DASIT, colony-picking, flow sorting, dilution, etc.)

293T and U2-OS line creation using TALENs
-------------------------------------------

TALENs have also been used to edit HEK293Ts and U2-OS cells int he lab. Recommended seeding densities for 30-40% confluency the next day are listed below:

*Note: Justin has seen high toxicity in HEK293Ts when transfecting TALEN plasmids with PEI, so it is recommended to double this seeding density to account for cell death. 
Alternatively, the CLYBL-targeting TALENs have been cloned into the IVT backbone for modRNA delivery (pKG5897 and pKG5898), but this is still being validated.*

=========       ============================
Cell type       Seeding amount (per 96 well)
=========       ============================
293T            12.5k cells
U2-OS           7.5k cells
=========       ============================

**Day -1:** Seed desired cells at recommend ratio above. Well size can be scaled up.

**Day 0:** Co-transfect the TALEN plasmids and your donor plasmid with locus-specific recognition sites at a 1:1:1 mass ratio. 

.. note::
    KO-DMEM/PEI can be used as the transfection reagent. Be sure to include some untransfected wells with only KO-DMEM/PEI to monitor cell death.

**Day 1:** Perform a full media change. Allow cells to outgrow.

**Day 2-3:** Once cells reach 80% confluency, passage cells and proceed to downstream :doc:`clonal selection protocols <clonal_isolation>` (DASIT, colony-picking, flow sorting, dilution, etc.)  