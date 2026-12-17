PiggyBac
============

This protocol describes a step-by-step transfection and DASIT selection of piggyBac constructs in iPSCs and other cell types.
The piggyBac transposon backbone is pKG4859 and can be used as a Harbor in Golden Gate reactions. This backbone has long ITRs and
usually integrates in higher copies. PiggyBac transposons integrate at TTAA sites in the genome and preferentially at transcription start sites.

iPSC cell line creation using PiggyBac
-----------------------------------------------

**Day -1:** Seed iPSCs 1 day prior to reach 30-40% confluency the next day for transfection. From a confluent 24-well, put around 1/8 to 1/9th into a new 24-well to reach this confluency.

**Day 0:** Transfect donor to transposase at a 3:1 mass ratio. See below:

.. note::
    Inclusion of p53DD during transfection significantly increases the transfection efficiency in iPSCs.

+------+----------------------------------------------------------+-----------------------------+------------------------------------------------------+
| Step | Tube                                                     | Components                  | Amount per Well                                      |
+======+==========================================================+=============================+======================================================+
|| 1   || Tube 1                                                  || OptiMEM\                   || 22 µL\                                              |
||     ||                                                         || Lipofectamine Stem Reagent || 3 µL                                                |
+------+----------------------------------------------------------+-----------------------------+------------------------------------------------------+
|| 2   || Tube 2                                                  || OptiMEM\                   || 25 µL - DNA volume\                                 |
||     ||                                                         || DNA                        || 600 ng donor + 200 ng PB Transposase + 400 ng p53DD |
+------+----------------------------------------------------------+-----------------------------+------------------------------------------------------+
| 3    | Add Tube 2 into Tube 1 and mix well                      |                             |                                                      |
+------+----------------------------------------------------------+-----------------------------+------------------------------------------------------+
| 4    | Incubate 10 minutes at room temperature                  |                             |                                                      |
+------+----------------------------------------------------------+-----------------------------+------------------------------------------------------+
| 5    | Rinse cells with PBS -/- and add 0.5 mL OptiMEM          |                             |                                                      |
+------+----------------------------------------------------------+-----------------------------+------------------------------------------------------+
| 6    | Add 50 µL complex to each well and swirl to distribute   |                             |                                                      |
+------+----------------------------------------------------------+-----------------------------+------------------------------------------------------+
| 7    | Incubate 4 hours at 37°C with 5% CO₂                     |                             |                                                      |
+------+----------------------------------------------------------+-----------------------------+------------------------------------------------------+
| 8    | Add 0.5 mL warm StemFlex per well and incubate overnight |                             |                                                      |
+------+----------------------------------------------------------+-----------------------------+------------------------------------------------------+

**Day 1-2:** Media change cells with fresh StemFlex

**Day 3:** Passage cells once they reach confluency. 

**Day X:** Proceed to downstream `clonal selection protocols <clonal_isolation>` (DASIT, colony-picking, flow sorting, dilution, etc.)
   
.. important:: 
    If proceeding to DASIT selection, cells need to be passaged to dilute out the plasmid. Failure to allow the plasmid to dilute out can result in unintegrated cells surviving the selection process.


293T and U2-OS line creation using PiggyBac
---------------------------------------------

Seed your cells such that they will be around 20-30% confluent on the next day.
Recommended rough seeding counts are:

=========       ============================
Cell type       Seeding amount (per 24 well)
=========       ============================
293T            40k cells
U2-OS           10k cells
=========       ============================

**Day -1:** Seed cells according to recommend counts above. 

**Day 0:** Co-transfect the donor plasmid and transposase at a 3:1 mass ratio.
   
.. note::
    KO-DMEM/PEI can be used as the transfection reagent. Be sure to include some untransfected wells with only KO-DMEM/PEI to monitor cell death.


**Day 1:** Media change cells. Allow cells to outgrow.

**Day X:** Proceed to downstream `clonal selection protocols <clonal_isolation>` (DASIT, colony-picking, flow sorting, dilution, etc.)

.. important:: 
    If proceeding to DASIT selection, cells need to be passaged to dilute out the plasmid. Failure to allow the plasmid to dilute out can result in unintegrated cells surviving the selection process.
