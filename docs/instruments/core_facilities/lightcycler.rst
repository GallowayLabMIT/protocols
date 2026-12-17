=========================
Roche LightCycler 480 II
=========================

This protocol describes how to run a plate on the Roche LightCycler 480 II (`Roche 05015243001 <https://lifescience.roche.com/global/en/products/instruments/lightcycler-480-ins-445.html>`_),
located in the MIT BioMicroCenter. This is a real-time PCR system that we use for qPCR.

Prepare the plate
=================

1. Reserve the instrument on `iLabs <https://mit.ilabsolutions.com/equipment/show/261680/?tab=schedule>`_, typically 90 minutes for one plate. 
    
   Request a compatible PCR plate. In the iLabs reservation, choose "Add additional service charge" and under "Consumable/Reagent", 
   add the number of plates to the "Quantity" field. Then, click the green plus button to add the charge. 
   Pick up the plate from the BMC during business hours. 

   .. image:: /img/bmc-request-plate.png
        :align: center
        :width: 80%

   |

   .. note:: 
        The generic, white 96-well PCR plates we have in lab are not compatible with the Roche LightCycler 480 II.

   If needed, also request KAPA SYBR FAST Universal qPCR Master Mix 2X (`Roche 04707516001 <https://lifescience.roche.com/global/en/products/others/lightcycler-480-sybr-green-i-master-358112.html>`_ [*]_) 
   in iLabs. Existing tubes can be found in the "qPCR" box in Sven –20ºC.

   .. [*] Exact product code not confirmed with BMC.

2. Prepare reactions. Typically, we use KAPA SYBR FAST Universal qPCR Master Mix (protocol :doc:`here </protocols/biochem_and_analytics/other/kapa_sybr_fast_qpcr>`).
   However, other mixes like the NEBNext Library Quant Kit (protocol :doc:`here </protocols/biochem_and_analytics/genomics_sequencing/qpcr_lib_quant>`)
   are also compatible.

3. Seal the plate with the provided sealing film, using the scraper to make sure the edges of the seal are fully adhered. 
4. Transport the plate in the dark to the BMC. At the BMC, spin down the plate using the plate spinner between the LightCycler machines. Fill out the BMC sign-in sheet.

Run the plate
=============

5. Press the front-most button on the left side of the machine (red arrow below) to load the plate into the instrument.

   .. figure:: /img/qpcr/lightcycler-load-plate.png
      :align: center
      :width: 50%

      Red arrow points to the button that opens/closes the plate loader.

      |

6. In the software, create a new experiment or load one from a template (right side menu).

   .. figure:: /img/qpcr/main-page.JPG
      :align: center
      :width: 90%
   |

   Edit the protocol to match the one required for your reagent and experiment. Check the following:
   
   - Dye ("Detection Format")
   - Reaction volume (top right)
   - Quantification steps ("Quantification" selected under "Analysis Mode" for each program, shown as green dots in the "Overview" section)
   - Cycling steps ("Cycling Temperature Targets" section)
   
   |

   .. figure:: /img/qpcr/lib-quant-protocol.JPG
      :align: center
      :width: 90%

      Example of the protocol used for the NEBNext Library Quant Kit.

   Save the experiment.

   .. figure:: /img/qpcr/save-exp.JPG
      :align: center
      :width: 70%
   
   |

7. Click "Start Run". It will take ~90 minutes to complete.

Save the data
=============

8. Once the run has finished, create a new analysis in the "Analysis" tab. 
   The choice of analysis will depend on your experiment, but "Abs Quant/2nd Derivative Max" with "High Sensitivity" mode 
   (bottom right) is likely relevant. Click "Calculate" (bottom left) to perform the analysis on the selected samples.

   .. figure:: /img/qpcr/new-analysis.JPG
      :align: center
      :width: 40%
   
   |

   .. figure:: /img/qpcr/high-sensitivity-mode.JPG
      :align: center
      :width: 90%

   |

9. Export the data to a flashdrive. There is a lab flashdrive that is stored in the second floor office for this purpose.

   First, export the calculated values from the analysis you ran. In the bottom left, select "Save table data" for all the samples 
   and save it as ``cp_table.txt``. (This is likely what you will load in python.)

   .. figure:: /img/qpcr/save-cp-table-2.JPG
      :align: center
      :width: 90%

   |

   Second, save the raw data. Right click the "Amplification Curves" graph and select "Export chart". Save this as ``cp_data.txt``.

   .. figure:: /img/qpcr/save-cp-data.JPG
      :align: center
      :width: 90%

   |

   Finally, back in lab, upload the exported data to Smithsonian in the ``qPCR`` folder.

10. Clean up by saving your experiment and tossing the used plate.
