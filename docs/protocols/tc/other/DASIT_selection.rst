DASIT 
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

DASIT modRNA selection
-----------------------




DASIT Lentiviral selection
---------------------------