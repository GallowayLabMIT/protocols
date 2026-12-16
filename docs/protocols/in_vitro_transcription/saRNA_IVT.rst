=========================
Self-amplifying RNA IVT
=========================

Self-amplifying RNAs (saRNA) are derived from positive-strand RNA viruses. They include elements called non-structural proteins that facilitate self-replication
of the RNA molecule in the cytoplasm of the host cell. Proteins produced from saRNA molecules can persist for
greater than 30 days in vitro and provide a way for sustained protein expression without the need for genomic integration.
For more specifics, check out the paper on saRNA published by the lab in `2026 <https://www.sciencedirect.com/science/article/pii/S2667237526003036?via%3Dihub>.`_

The saRNA constructs we use in the lab are derived from the Venezuelan equine encephalitis (VEE) alphavirus. All constructs have been cloned from
Addgene Plasmid `#58977 <https://www.addgene.org/58977/>`_ .
There is no Harbor or SHIP backbone for Golden Gate cloning of saRNA templates, but vectors can be cloned off of
any existing VEE constructs in the database. The gene(s) of interest should be placed in between the
5' and 3' UTR sequences. 

All current VEE constructs can be linearized with MluI and have the polyA hardcoded into the backbone. These constructs also
contain an AT directly downstream of the T7 promoter element where simultaneously capping using CleanCap AU reagent will occur.

saRNA IVT protocol
-------------------

1. Linearize the saRNA DNA template by MluI digestion. See :doc: `restriction enzyme digest <digest>` for protocol.
2. :doc: `DNA clean-up <dna_cleanup>` the digested template
3. Assemble IVT reaction as follows using the `HiScribe T7 High Yield RNA Synthesis Kit: <https://www.neb.com/en-us/products/e2040-hiscribe-t7-high-yield-rna-synthesis-kit>`_

    .. important::
        Before assembling the reaction be sure to spray the bench with RNase-Free. Wear a blue lab coat and use
        filter tips for extra sterility.

================================= =================================================
  Component                          Amount
================================= =================================================
 Nuclease-free water               10.2 - X µL (for 20 µL final volume)
 10X T7 IVT reaction buffer        2.0 µL
 ATP (100 mM)                      1.0 µL 
 CTP (100 mM)                      1.0 µL 
 GTP (100 mM)                      1.0 µL 
 m1Ψ-UTP (100 mM)                  1.0 µL 
 CleanCap AU (100 mM)              0.8 µL
 Template DNA                      500 ng, X µL
 Pyrophosphatase (ECIPP)           1.0 µL
 T7 RNA Polymerase Mix             2.0 µL
================================= =================================================

4. Incubate reaction at 37C for 4-6 hours
5. Remove reaction after 4-6 hours, add 30 uL of nuclease free water and 2 uL of DNase I and incubate at 37C for 30 minutes to degrade the IVT DNA template
6. Purify saRNA used the `Monarch RNA cleanup Kit <https://www.neb.com/en-us/products/t2040-monarch-spin-rna-cleanup-kit-50-ug>`_ and elute with 60 uL of nuclease free water. 

    .. note::
        There are 50 ug and 500 ug versions of the `Monarch RNA cleanup Kit <https://www.neb.com/en-us/products/t2040-monarch-spin-rna-cleanup-kit-50-ug>`_. The 500 ug kit can be used
        when pooling multiple reactions together, otherwise the 50 ug columns provide sufficient yield.

7. Run a small sample on an agarose gel made with SYBR Safe for quality control
   
    .. note::
        The length of the saRNA **IS NOT** the length of the plasmid. The length can be calculated from the T7 promoter to the MluI digest site on the plasmid map. This is around ~2000 bp less than the total plasmid size. 
8. Aliquot saRNA and store at -80C