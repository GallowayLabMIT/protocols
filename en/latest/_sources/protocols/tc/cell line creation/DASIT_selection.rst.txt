DASIT Selection
===============

Background
-----------------

Destabilized Antigen Identification and Selection Tool (DASIT) is a powerful tool to select for cell populations that express a specific antigen.
In the `DASIT paper <https://www.biorxiv.org/content/10.64898/2026.02.22.707289v1>`_, we show that DASIT can be used for rapid generation of iPSC acceptor lines, base editing screens, and purification of induced motor nebuffer-performance-chart-with-restriction-enzymes
from a mixed population. DASIT combines a destabilized nanobody with a selection module and typically a fluorescent protein for identification.

Destabilization of the entire DASIT construct does not necessarily follow the same rules used to destabilize the original EGFP nanobody
reported `here <https://elifesciences.org/articles/15312>`_. Thus, we have DASIT constructs that work for the following antigens:

* EGFP or EBFP2
* ALFA (small peptide tag)

.. important::
    The wtNB(ALFA) DASIT construct is already destabilized. **DO NOT** use the desNB(ALFA), it will not work.

DASIT selection is compatible with many delivery modalities across multiple cell types. The delivery modalities that have been tested are:

* Lentiviral integration
* Retroviral integration
* modRNA transfection
* Plasmid transfection

.. note::
    DASIT selection via plasmid transfection **only works in iPSCs**.

Each delivery modality has its own advantages. If looking for prolonged selection, choose lentiviral or retroviral integration of DASIT. If 1-2 days of selection is sufficient,
modRNA transfection is an easier choice.

DASIT constructs
----------------------------

DASIT constructs consist of 2-3 essential modules:


1. Destabilized or conditionally stable nanobody
2. Selection/functional module (antibiotic resistance marker, recombinase, etc)
3. (Optional) Identification marker

Below is a table of to most-used functional DASIT selection constructs in the lab, sorted by antigen:


**ALFA Constructs:**
  =================== ======================= ======================
  pKG0XXXX            Delivery Modality       Antibiotic Resistance
  =================== ======================= ======================
  2962                Retrovirus                Puro
  4002                modRNA                    Puro
  4429                Lentivirus (EF1a-WPRE)    Puro
  =================== ======================= ======================


**EGFP Constructs:**
  =================== ======================= ======================
  pKG0XXXX            Delivery Modality       Antibiotic Resistance
  =================== ======================= ======================
  2714                  Retrovirus              Puro
  4001                  modRNA                  Puro                
  4190                  modRNA                  Bleo    
  4438                Lentivirus (EF1a-WPRE)    Blast
  4439                Lentivirus (EF1a-WPRE)    Bleo
  4440                Lentivirus (EF1a-WPRE)    Puro
  4609                  modRNA                  Blast    
  4701                  modRNA                  Puro 
  5001                  modRNA                  Puro
  5002                Lentivirus (EF1a-WPRE)    Puro
  =================== ======================= ======================


.. important::
    Before you begin, if your cell have been transfected with a plasmid, you must passaged them once before performing DASIT selection to dilute out the plasmid. If not, you risk unintegrated cells surviving selection.



DASIT modRNA selection (iPSCs)
-------------------------------

Selection using DASIT modRNA works particularly well for iPSCs, but not as well for other cell types that take longer to kill (i.e. 293Ts).

1. Follow protocols for :doc:`iPSC modRNA transfection <ipsc_transfection>`
2. **1 dpt:** Perform a full media change. Include antibiotic in this media.

   * **Puro:** 1:1000 dilution
   * **Zeocin:** 1:6666 dilution
  
3. **2 dpt:** Refresh antibiotic media.
4. **3 dpt+:** Remove antibiotic media. Allow cells to outgrow 3-4 days before passaging/use in downstream experiments.

.. note::
    If there is significant death in the well, it may take longer for cells to outgrow. You can passage cells at ~50% confluency to a new well to
    aid in growth.

DASIT Lentiviral/Retroviral selection
--------------------------------------

If prolonged selection is needed, integration of the DASIT module is preferred. Integration of the DASIT module at a multiplicity of infection (MOI)
of 5 has yielded good results.

1. Follow protocols for :doc:`virus production <virus_production>` and :doc:`titering <viral_titer>`
2. Infect cells to be selected with DASIT at MOI 5
3. Allow cells to expand for 1-2 days.
4. Reseed cells at a lower density (i.e. 20,000 per 96-well) into antibiotic containing media. Typical antibiotic concentrations that work well for 293Ts are listed below:
   
   * **Puro:** 20-40 ug/mL
   * **Zeocin:** 0.5-1 mg/mL
   * **Blasticidin:** 10-20 ug/mL

.. important:: 
    If selecting 293Ts with Zeocin, allow cells to settle for 4-6 hours and then place on ice for 1-2 hours. This greatly increases the efficiency
    of the selection. You can also use HEPES buffered DMEM + 10% FBS to further increase efficiency.

5. Refresh antibiotic containing media every other day.
6. Once selection is complete (8-10 days for Zeo/Blast, 6 days for Puro) remove antibiotic and use cells for downstream applications


DASIT iMN selection
--------------------

DASIT can be used to purify induced motor neurons (iMNs) from unconverted MEFs during the reprogramming process.
DASIT must be integrated via retrovirus or lentivirus for the prolonged selection required.

1. Set up MEF reprogramming according to this :doc:`protocol <platE_MEF_reprogramming>`
2. Add DASIT retrovirus in addition to other viruses (SDDIR, LNI, etc.)
3. At 7 days post infection, cells need to be reseeded in antibiotic. Dissociate cells using trypsin.
    
    * **96-well scale:** split each 96-well 1:2 and replate in media containing 50 ug/mL puro.
    * **6-well:** reseed 300,000 EGFP+ cells into a PEI/Gelatin coated 6-well. Count cells with the hemocytometer and flow a small aliquot to assess %EGFP+.

4. Media change cells into fresh antibiotic one day post replating.
5. Media change cells every other day and perform 1/2 media changes every day from day 11 onward.

.. important::
    See the `DASIT methods <https://doi.org/10.64898/2026.02.22.707289>`_ for the full protocol