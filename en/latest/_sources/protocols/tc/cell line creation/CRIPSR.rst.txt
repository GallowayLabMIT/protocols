CRISPR
=========

Clustered regularly interspaced short palindromic repeats (CRISPR) is a programmable gene-editing technology that allows for site-specific
integration of user-defined payloads. CRISPR has been used to generate mouse lines, model reporter cells and the original `STRAIGHT-IN lines <https://doi.org/10.1038/s41596-024-01039-2>`_ in addition
to many others. Targeting with CRISPR requires a payload of interest with ample homology arms to the insertion area and a sgRNA to target the 
CRISPR RNP to the desired area.

293T line creation using CRISPR
----------------------------------

Deon recommends CRISPR at 12-well scale, as this is the smallest scale that yielded a workable number of surviving cells after multiple transfections, CRISPR genotoxicity, and drug selection.  
The following seeding density permits sufficient transfection efficiency while obviating the need for passaging in between pDNA and modRNA transfections:

**Day -1:** Seed 293Ts at 150k cells on a gelatin coated 12-well one day prior to transfection.

**Day 0:** Transfect the donor plasmid(s). If targeting two loci, transfect each donor at a 1:1 mass ratio (1 ug total DNA)

.. note::
    It is recommended to use Mirus LT1 or MessengerMax as the DNA transfection reagent to avoid PEI mediated toxicity.

.. important::
    Include control wells with transfected plasmids but not Cas9 and/or sgRNA to monitor plasmid dilution and drug selection.


**Day 1:** Transfect cells with 300 ng Cas9 modRNA and sgRNA(s) for your target locus/loci at a 3:1 mass ratio of Cas9 to sgRNA. Below is an example for Rogi1/2 targeting:

===========   ===========
RNA species   Amount (ng)
===========   ===========
Cas9 modRNA     300 ng 
Rogi1 sgRNA      50 ng
Rogi2 sgRNA      50 ng
===========   ===========

**Day 2:** Depending on the health of your cells/confluency, passage onto a 6-well plate. If cells are not ready, perform a full media change to remove the transfection reagents.

**Day 3:** If cells were not passaged on Day 2, passage here. Proceed to downstream `clonal selection protocols <clonal_isolation>` (DASIT, colony-picking, flow sorting, dilution, etc.)

**Day X:** After clonal isolation, be sure to save a small aliquot of cells for genotyping analysis



iPSC line creation using CRISPR
--------------------------------

**Day -1:** Seed iPSCs on a laminin coated plate at 24-well scale to reach ~30% confluency the follow day

**Day 0:** Co-transfect the iPSCs with Lipofectamine STEM with one of the combinations below:

* Cas9 expression plasmid + sgRNA plasmid targeting the safe harbor locus + HDR donor plasmid + (optional: p53DD modRNA)
* AIO Cas9 & sgRNA plasmid  + HDR donor plasmid + (optional: p53DD modRNA)

.. note::
    Be sure to include a well with a control HDR donor plasmid only (this will give background fluorescence from the landing pad and an indicator for dilution out of the HDR plasmid)


**Lipofectamine STEM Transfection Overview (24-well format)**

+------+----------------------------------------------------------+-----------------------------+--------------------------------------------------+
| Step | Tube                                                     | Components                  | Amount per Well                                  |
+======+==========================================================+=============================+==================================================+
|| 1   || Tube 1                                                  || OptiMEM\                   || 22 µL\                                          |
||     ||                                                         || Lipofectamine Stem Reagent || 3 µL                                            |
+------+----------------------------------------------------------+-----------------------------+--------------------------------------------------+
|| 2   || Tube 2                                                  || OptiMEM\                   || 25 µL - DNA volume\                             |
||     ||                                                         || DNA                        || 600 ng HDR\+ 400 ng Cas9/sgRNA  \+ 400 ng p53DD |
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

**Day 1:** Perform a full media change. Allow cells to outgrow

**Day X:** Proceed to downstream `clonal selection protocols <clonal_isolation>` (DASIT, colony-picking, flow sorting, dilution, etc.)

.. note:: 
    We have observed p53DD modRNA boosts knock-in efficiency in co-transfection
