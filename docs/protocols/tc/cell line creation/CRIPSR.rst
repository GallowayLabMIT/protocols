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

1. **Day -1:** Seed 293Ts at 150k cells on a gelatin coated 12-well one day prior to transfection.
2. **Day 0:** Transfect the donor plasmid(s). If targeting two loci, transfect each donor at a 1:1 mass ratio (1 ug total DNA)

.. note::
    It is recommended to use Mirus LT1 or MessengerMax as the DNA transfection reagent to avoid PEI mediated toxicity.

.. important::
    Include control wells with transfected plasmids but not Cas9 and/or sgRNA to monitor plasmid dilution and drug selection.

3. **Day 1:** Transfect cells with 300 ng Cas9 modRNA and sgRNA(s) for your target locus/loci at a 3:1 mass ratio of Cas9 to sgRNA. Below is an example for Rogi1/2 targeting:

===========   ===========
RNA species   Amount (ng)
===========   ===========
Cas9 modRNA     300 ng 
Rogi1 sgRNA      50 ng
Rogi2 sgRNA      50 ng
===========   ===========

4. **Day 2:** Depending on the health of your cells/confluency, passage onto a 6-well plate. If cells are not ready, perform a full media change to remove the transfection reagents.
5. **Day 3:** If cells were not passaged on Day 2, passage here. Proceed to downstream clonal selection protocols (DASIT, colony-picking, flow sorting, dilution, etc.)
6. **Day X:** After clonal isolation, be sure to save a small aliquot of cells for genotyping analysis