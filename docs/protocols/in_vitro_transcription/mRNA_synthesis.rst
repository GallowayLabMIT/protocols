=================
modRNA IVT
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
8. Set aside a small aliquot (~500 ng) of modRNA for quality control testing (see :doc:`IVT quality control <RNA_gel>`)

9. Aliquot remaining modRNA into single-use tubes (scale appropriately for your experiment) and store in -80 C. We have a common box for
    synthesized modRNA in Elsa. If ~2,400 ng aliquots, you'll have ~20 aliquots.



 

