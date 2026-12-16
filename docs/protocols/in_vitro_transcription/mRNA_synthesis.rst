=================
modRNA synthesis
=================


This procedure outlines modRNA synthesis with Cap 1 structure, where IVT and capping is conducted simultaneously using `CleanCap AG reagent <https://www.neb.com/protocols/2019/09/23/co-transcriptional-capping-using-cleancap-reagent-ag-from-trilink-and-hiscribe>`_. Just be certain that your IVT template contains an AG directly downstream of the T7 promoter element: 5’ TAATACGACTCACTATA **AG** 3’


You could also use Anti-Reverse Cap Analog `(ARCA) <https://www.neb.com/products/s1411-3-o-me-m7g5ppp5g-rna-cap-structure-analog#Product%20Information>`_, but this 
workflow has fallen out of favor since the development of CleanCap, as ARCA 1) reduces yield of capped mRNA and 2) contaminates the product with uncapped mRNA, which elicits an immunogenic response.   

.. important:: 
  Please be careful to avoid `degradation from RNase <https://www.neb.com/tools-and-resources/usage-guidelines/avoiding-ribonuclease-contamination>`_.
  
  IVT can be performed inside the genomics hood or at the bench. For both cases, wipe down all surfaces with the RNase surface decontaminant, and
  use a new pair of gloves sprayed with the decontaminant each time you enter/exit the lab.

  Also, use barrier tips when handling any of the reagents (nucleosides, buffers, enzymes).





IVT Reaction
--------------

The protocol for IVT is adapted from the `NEB HiScribe protocol <https://www.neb.com/protocols/2021/10/12/mrna-synthesis-protocol-with-modified-nucleotides-using-the-hiscribe-t7-mrna-kit-with-cleancap-reagent-agneb-e2080>`_.

.. note:: 
  Wear a blue lab coat and wipe down area and pipets before starting.
  Use barrier tips when handling any of the reagents (nucleosides, buffers, enzymes).


1. Prepare DNA IVT template according to :doc:`this protocol <DNA_template_design>`
2. Thaw the necessary kit components, gently invert to mix, and microfuge to collect solutions to tube bottoms.

.. note:: 
   DTT, dNTPs, and CleanCap can be thawed at room temp. If making a master mix, do not add the T7 polymerase to it. Add this separately to each tube.

3. Assemble the IVT reaction at room temperature (total volume = 20 µL):

================================= =================================================
  Component                          Amount
================================= =================================================
 10X T7 IVT rxn buffer              2 µL
 DTT                                1 µL
 GTP                                1 µL
 CTP                                1 µL
 ATP                                1 µL
 m1Ψ (100 mM)                       1 µL 
 CleanCap Reagent AG                0.8 µL 
 Template (~300-400 ng)             X µL
 Nuclease-free water                9.2 - X µL  
 Pyrophosphatase (ECIPP)            1 µL
 T7 RNAP mix                        2 µL
 Total                              20 µL
================================= =================================================  

4. Gently mix reactions, microfuge, and incubate at 37°C in a thermoblock for 2-4 hours (longer incubation times recommended for transcripts >3 kb).

.. note:: The reaction should be cloudy if successful. The ECIPP is a pyrophosphatase to counter pyrophosphates which will precipitate with magnesium and decrease IVT efficiency but even with the ECIPP, it will precipitate and look cloudy if successful.

5. Post IVT, treat your sample with DNase I to remove the DNA template. Add 30 µL nuclease-free water and 2 µL DNase I per reaction, and incubate at 37°C for 30 min. 
   
6. Purify modRNA with `NEB Monarch RNA Cleanup Kit <https://www.neb.com/products/t2050-monarch-rna-cleanup-kit-500-ug#Protocols,%20Manuals%20&%20Usage>`_ following manual provided in kit and elute with 60 uL of nuclease-free water
7. Nanodrop samples (for a 20 µL reaction, one should expect ~50-60 micrograms of RNA). 
8. Set aside a small aliquot (~500 ng) of modRNA for quality control testing.

9. Aliquot remaining modRNA into single-use tubes (scale appropriately for your experiment) and store in -80 C. We have a common box for
    synthesized modRNA in Elsa. If ~2,400 ng aliquots, you'll have ~20 aliquots.

 


IVT Quality Control (RNA Gel Electrophoresis)
----------------------------------------------
It is important after synthesizing modRNA that one checks the product is the expected length. The easiest way to do this
is to run a small sample of the product on an agarose gel.


1.  Prepare an :doc:`agarose gel <gel_electrophoresis>` with SYBR safe. Let cool for at least 30 minutes.

  .. important:: 
    Ethidium bromide does not stain ssRNA very well, prepare your gel using SYBR safe! Dilute SYBR safe 10,000x.


2.  Prepare RNA samples for gel electrophoresis. Add the RNA sample to a PCR tube containing 8 µL of NEB 2X RNA Loading Dye (blue reagent).

  .. note:: 
    You want >500 ng RNA to resolve on SYBR safe gel.

3.  In parallel, prep a `ssRNA ladder <https://www.neb.com/products/n0362-ssrna-ladder#Product%20Information>`_ to serve as a standard. Use 2 µL ssRNA + 8 µL RNA loading dye.
4.  Incubate samples and ssRNA ladder at 90 C for 3 minutes, and immediately place on ice for 2 minutes. This is to denature RNA secondary structure so it can be resolved on a native agarose gel.
5.  Run your denatured RNA samples on a gel to confirm product size. 

 .. note::
        The length of the modRNA **IS NOT** the length of the plasmid. The length can be calculated from the T7 promoter to the MluI digest site on the plasmid map. This is around ~1600 bp less than the total plasmid size. 


 

