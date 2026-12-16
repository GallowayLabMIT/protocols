PB Integration and DASIT Selection in iPSCs
==============================================

This protocol describes a step-by-step transfection and DASIT selection of piggyBac constructs in iPSCs.
The piggyBac transposon backbone is pKG4859 and can be used as a Harbor in Golden Gate reactions. This backbone has long ITRs and
usually integrates in higher copies. PiggyBac transposons integrate at TTAA sites in the genome and preferentially at transcription start sites.

This protocol goes over piggyBac integration in iPSCs (at 24-well scale) with :doc:`DASIT selection <DASIT_selection>`.

1. Seed iPSCs 1 day prior to reach 30-40% confluency the next day for transfection. From a confluent 24-well, put around 1/8 to 1/9th into a new 24-well to reach this confluency.
2. Day 0: Follow procedure below

+------+----------------------------------------------------------+-----------------------------+------------------------------------------------------+
| Step | Tube                                                     | Components                  | Amount per Well                                      |
+======+==========================================================+=============================+======================================================+
|| 1   || Tube 1                                                  || OptiMEM\                   || 22 µL\                                              |
||     ||                                                         || Lipofectamine Stem Reagent || 3 µL                                                |
+------+----------------------------------------------------------+-----------------------------+------------------------------------------------------+
|| 2   || Tube 2                                                  || OptiMEM\                   || 25 µL - DNA volume\                                 |
||     ||                                                         || DNA                        || 600 ng donor + 400 ng PB Transposase + 400 ng p53DD |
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

2. Day 1-2: Media change cells with fresh StemFlex
3. Day 3: Passage cells once they reach confluency. Seed cells to reach 30-40% confluency the next day for DASIT selection.
   
    .. note:: 
        Cells need to be passaged before DASIT selection to dilute out the plasmid. Failure to allow the plasmid to dilute out can result in unintegrated cells surviving the selection process.

4. Day 4: Transfect DASIT modRNA following the protocol outlined in :doc:`iPSC modRNA transfection <ipsc_transfection>`
   
    * **DASIT (eGFP-Puro):** pKG4001, pKG5002
    * **DASIT (ALFA-Puro):** pKG4002

5. Day 5: Start antibiotic selection (either Puro/Zeo/Blast based on DASIT construct)
6. Day 6: Refresh antibiotic. Be sure to do at least one PBS wash.
7. Day 7: Remove antibiotic and place cells in fresh media. 
8. Day 8+: Allow cells to outgrow. Continue passage to expand and freeze down lines. 