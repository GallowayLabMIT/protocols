===============================
qPCR for library quantification
===============================

To quantify genomics libraries (i.e., measure concentration), we perform qPCR
on two dilutions of each sample. We use the NEBNext Library Quant Kit (`NEB E7630 <https://www.neb.com/E7630>`_). 
This protocol is adapted from the one provided with the kit :download:`here </_static/files/neb_library_quant_kit_manual.pdf>`.

Materials
=========

- **NEBNext Library Quant Master Mix**: ~10 mL bottle stored at –20ºC (NEBNext box) and kept on ice; if opening new, add 500 µL NEBNext Library Quant Primer Mix and vortex to mix, then date the bottle
- **NEBNext Library Quant 10X Dilution Buffer**: ~10 mL bottle stored at –20ºC (NEBNext box)
- **NEBNext Library Quant DNA Standards**: 6 tubes stored at –20ºC ("Library Prep Reagents" box)
- 384-well white PCR plate and sealing film; request from the BMC
- Your final, unpooled genomics libraries

Request a PCR plate from the BMC when reserving the qPCR machine. In the iLabs reservation, choose "Add additional service charge" and under "Consumable/Reagent", 
add the number of plates to the "Quantity" field. Then, click the green plus button to add the charge. Pick up the plate from the BMC during business hours. 

.. image:: /img/bmc-request-plate.png
    :align: center
    :width: 80%

|

Plate layout
============

Plan your plate layout before you pipet. The 12-well multichannel aligns with every other row (i.e., evens or odds) in a 384-well plate,
so plan accordingly.

One convenient way to organize a plate is in block of six wells for each sample, where the odd/left column contains the first dilution, 
the even/right column contains the second dilution, and each row is a technical replicate (triplicate).

Example plate map:

   .. figure:: /img/qpcr-example-plate-map.png 

      Row A contains the no-template control (NTC) and six standards. The remaining wells (B1-D16) contain samples lib01 – lib08 
      at 10k or 100k dilution.


Protocol 
========

1. Thaw all reagents on ice. Keep the Master Mix on ice when not pipetting.
2. Prepare 1X Dilution Buffer by diluting the 10X solution in DEPC-treated water. Make enough for 600 µL per library, plus extra.
3. Dilute your libraries 1:1000 by mixing 0.5 µL library with 500 µL 1X Dilution Buffer in 1.7–mL low-binding tubes. Reverse pipet for precision. Vortex to mix.
4. Combine 5 µL of this 1:1000 dilution with 45 µL 1X Dilution Buffer in PCR strip tubes and mix well. This is the 1:10k dilution.
5. Using the multichannel, combine 5 µL of the 1:10k dilution with 45 µL 1X Dilution Buffer in a new set of PCR strip tubes and mix well. This is the 1:100k dilution.
6. Pipet 4 µL NEBNext Library Quant Master Mix into each well of a 384-well qPCR plate. Use the normal P2 micropipette and reverse pipet for accuracy.

   .. tip::
    Some qPCR loading tips:
      - Before beginning to pipet, mark the qPCR plate to help guide your pipetting. 
      - Pipet carefully! Reverse pipet where possible for accuracy.
      - Avoid bubbles.
      - Minimize disruptions; do what you need to do to "get in the zone" to avoid pipetting errors.
      - It is difficult to see liquid in the white qPCR plates. Check off groups of conditions on your plate map as you pipet them, or otherwise note completed wells. 
      - Except for the Master Mix, use a new pipette tip for each well.

7. Pipet 1 µL of each standard into the designated wells. Also include a no template control (NTC) condition using 1X Dilution Buffer.
   Pipet up and down several times to mix, avoiding bubbles.
8. Using the multichannel, pipet 1 µL of each sample of the 1:10k and 1:100k dilutions into the designated wells.
9. Seal the plate with the provided sealing film, using the scraper to make sure the edges of the seal are fully adhered. 
10. Transport the plate in a dark bag (in the drawer next to the genomics hood) to the BMC.
11. At the BMC, spin down the plate using the plate spinner between the LightCycler machines. 
12. Run the plate on the Roche LightCycler 480 II (instrument protocol :doc:`here </instruments/core_facilities/lightcycler>`).
    
    - Use the "Galloway_Library_Quant" template with a reaction volume of 5 µL.
    - Run the analysis "Abs Quant/2nd Derivative Max" in "High Sensitivity" mode on the Roche software.
    - Export the results as ``cp_table.txt`` and save to Smithsonian in the ``qPCR`` folder.

13. Analyze the data in Python to obtain the concentration in nM for each sample. See the notebook ``analysis_tutorials/qPCR-example.ipynb`` in the `example-training <https://github.com/GallowayLabMIT/example-training.git>`_ repo.

   - The kit standards 1-6 have concentrations 100 pM to 0.001 pM, respectively. Calculated efficiencies for the standards should be 90-100%.
   - Use the standard curve to calculate measured concentrations for each dilution of each sample. Compute the actual concentrations of each 
     sample by multiplying by the dilution. Look for agreement between dilutions.
   - Then, adjust the concentrations for size by multiplying by 399/N, where N is the average fragment size of the library in base pairs.