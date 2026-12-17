Transient Transfection of iPSCs
=================================

Conceptually, transfection of iPSCs is the same as of other cell types. However, transfections tend to be less efficient, and iPSCs 
are more sensitive to the transfection reagents. Thus, we do not use PEI; instead, we've found that the 
`FuGENE® HD <https://fugene.com/wp-content/uploads/2022/12/FuGENE_HD-Users-Guide_2023.pdf>`_ reagent works well
(at least for the iPS11 cell line) and 
`Lipofectamine 3000 <https://assets.thermofisher.com/TFS-Assets/LSG/manuals/lipofectamine3000_protocol.pdf>`_
is a reasonable substitute for plasmid DNA. For mRNA, the 
`Lipofectamine Stem <https://assets.thermofisher.com/TFS-Assets%2FBID%2Fmanuals%2Ftransfection-psc-lipofectamine-stem-mtesr1-protocol.pdf>`_ 
reagent is optimal. 

Calculations
------------

For all calculations, you can refer to the 
`iPSC transfection template <https://mitprod.sharepoint.com/:x:/s/GallowayLab/ES4uWltgGuFPp4ySG7b3ZbgBSlJ-3WxlB4nHcQb2l2-hSA?e=jClhpT>`_ 
in the shared projects folder.

Empirically determined reagent amounts to use:

=============================================================================================================================================== ==========================================
 Reagent                                                                                                                                         Ratio [reagent (µL) : nucleic acid (µg)]
=============================================================================================================================================== ==========================================
 `FuGENE® HD <https://fugene.com/wp-content/uploads/2022/12/FuGENE_HD-Users-Guide_2023.pdf>`_                                                      3:1
 `Lipofectamine 3000 <https://assets.thermofisher.com/TFS-Assets/LSG/manuals/lipofectamine3000_protocol.pdf>`_                                     2:1 
 `Lipofectamine Stem <https://assets.thermofisher.com/TFS-Assets%2FBID%2Fmanuals%2Ftransfection-psc-lipofectamine-stem-mtesr1-protocol.pdf>`_      2:1
=============================================================================================================================================== ==========================================

.. note:: Not all reagent amounts have been rigorously optimized. 
.. note:: These amounts can be scaled  to various plate sizes and DNA amounts. 
.. note:: The protocol for Lipofectamine 3000 can be applied to transfection of Jurkat cells in suspension at low efficiency (1-3%).


Protocol
--------

1. One day prior to transfection, seed healthy iPSCs on Geltrex or Laminin-coated plates with ROCK inhibitor (Ri) or RevitaCell (RC), at a density equivalent to 50K - 100K cells/well in a 24-well plate.

    - Dissociate iPSCs to single cells for seeding using :ref:`Gentle Cell Dissociation Reagent <gcdr-dissociation>`.
    - Addition of Ri or RC is important to promote survival of single cells.
    - The equivalent density for a 96-well plate is 20,000 (2e4) cells/well; for a 6-well plate it is 500,000 (5e5) cells/well.

   .. tip::
      Splitting a confluent well 1:8 typically gives a good seeding density for next-day transfection in a 24-well plate.


2. On the day of transfection, first prepare condition mixes of nucleic acid (pDNA or mRNA) diluted in Opti-MEM for a final volume of 
   5µL (96-well plate), 25µL (24-well plate), or 125µL (6-well plate) per well. These volumes are specified in the 
   `transfection template <https://mitprod.sharepoint.com/:x:/s/GallowayLab/ES4uWltgGuFPp4ySG7b3ZbgBSlJ-3WxlB4nHcQb2l2-hSA?e=jClhpT>`_.

    - If using Lipofectamine 3000, add P3000 to each condition mix at 2µL/µg DNA.

3. If using Lipofectamine 3000 or Lipofectamine Stem, prepare the reagent master mix. Dilute the appropriate volume of reagent in Opti-MEM
   for a final volume of 5µL (96-well plate), 25µL (24-well plate), or 125µL (6-well plate) per well.
4. Add the FuGENE® HD reagent or Lipofectamine Stem master mix to each condition mix to form the final complexes. Incubate for 10 minutes at room temperature.
5. While the complexes are incubating, replace the culture medium with Opti-MEM (100µL/well for a 96-well plate, 500µL for 24-well, 2mL for 6-well).
6. Add the final complexes dropwise to the cells, 5µL (96-well plate), 25µL (24-well plate), or 125µL (6-well plate) per well for FuGENE® HD
   transfections, and twice that amount for Lipofectamine stem transfections.
7. Gently rock the plate back-and-forth, side-to-side to distribute the complexes. Return the cells to the incubator.
8. After 4-6 hours, add fresh mTeSR-Plus or StemFlex (without antibiotics) on top of the Opti-MEM without removing it (100µL/well for a 96-well plate, 500µL for 24-well, 2mL for 6-well). Waiting longer than this may compromise cell health.
9. Analyze expression via microscopy or :doc:`flow cytometry </protocols/tc/tc-basics/flow_cytometry>`, or continue with downstream experimental steps.

   - mRNA expression peaks at ~12 hours post-transfection.
   - If transfecting modRNA for DASIT selection continue `here <DASIT_selection>`
   - pDNA expression is visible at 24 hours post-transfection (1 dpt) and increases through at least 3 dpt.
   - To analyze via flow cytometry, follow the framework for analysis of other cell types, except dissociate in GCDR instead of trypsin.