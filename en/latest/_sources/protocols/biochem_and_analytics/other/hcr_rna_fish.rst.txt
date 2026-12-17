************
HCR RNA-FISH
************

.. warning::
   Both PFA (used in the fixation) and Formamide (used in the hybridization and wash buffers) are hazardous, so all steps must be performed in the fume hood.

.. note::
    All spins are performed at ~500 rcf for 4 min. Our centrifuge follows RCF = 1e-4*[rpm]^2 + 4e-2*[rpm] - 6e1, where **2200 rpm = 512 rcf**.
    It is recommended to perform all spins at 4°C once the cells have been fixed to prevent pellet loss. 


Before beginning
================

Prepare necessary buffers as described in :doc:`/recipes/biochem_and_analytics/fish_buffers`. The total amount needed per sample (without replicates or extra) is:

=====================   ========================
Buffer                  Total amount per sample
=====================   ========================
4% PFA                  100 µL
0.5% Tween              100 µL
Hybridization buffer    270 µL
Wash buffer             200 µL
Amplification buffer    270 µL
5x SSCT                 600 µL
=====================   ========================

Hybridization buffer should be made on the day of use. Other buffers can be stored and used later.

You will also need a probe for each target and hairpins (h1 and h2, aka amplifiers) compatible with each probe. 

   - Per sample, you need 1 µL of 1 µM stock of probe, and 3 µL of 3 µM stock of each hairpin.
   - Check that there is enough of each, as some of these reagents can take several weeks to ship.
   - Probes and amplifiers/hairpins are stores in the HCR box in Grand Pabbie –20ºC.


Day 1
========================

.. time:: 3-4 hours, 2 hours after dissociation

1. Dissociate cells and spin down. Resuspend in PBS and transfer to a 96-well V-bottom plate.

   .. tip:: 
      Organize samples in columns, leaving several columns in between each set of 8 (e.g., fill columns 1, 4, 7, 10). 
      This allows you split each sample across several wells in the last step before flowing (to hedge against any loss from the flow cytometer).

2. Spin down and aspirate PBS. Resusepnd in 100 µL of 4% PFA and incubate for 15 min at room temp.

   .. tip::
      Spin with the top of the plate toward the outside (farther from the center) so the cells always pellet toward the bottom of the well.
      (They will pellet toward the bottom right for wells on the left half of the plate and toward the bottom left for wells on the right half.)
      When aspirating, place the aspirator tip at the junction where the well turns from vertical to angled. This will help remove 
      the most liquid without disrupting the pellet.

3. During the fixation incubation, make the probe hybridization buffer.
4. Add 150 µL of PBS to the plate (i.e., do not remove any liquid), spin down, and aspirate.
5. Resuspend in 100 µL of 0.5% Tween, and incubate for 15 min at room temp.
6. Add 150 µL of PBS to the plate, spin down, and aspirate.
7. Resuspend in 200 µL of probe hybridization buffer. Wrap the plate in foil and incubate for 30 min at 37ºC (use the small bacterial plate incubators).
8. Prepare probe solution by adding 1 µL of 1 µM probe stock to 70 µL of probe hybridization buffer per sample. Make enough for all probe-containing conditions plus extra. Warm to 37ºC in the water bath.
9. Spin down the plate with reduced deceleration and aspirate the hybridization buffer.

   .. important:: 
      The hybridization buffer is viscous, so the deceleration setting on the centrifuge should be lowered to 5 to get a good pellet.

10. Resuspend in 70 µL of the prepared probe solution. Wrap the plate in foil again and incubate samples **overnight (at least 12 hr**) at 37ºC.

Day 2
=========================

.. time:: 2 hours

1. Spin down at reduced deceleration, and aspirate probe solution.

   .. important:: 
      The hybridization buffer is viscous, so the deceleration setting on the centrifuge should be lowered to 5 to get a good pellet.

2. Resuspend in 200 µL of probe wash buffer, and incubate for 15 min at 37ºC.
3. Spin down, and aspirate wash buffer.
4. Resuspend in 200 µL of 5X SSCT, and incubate for 5 minutes at room temp.
5. Spin down, and aspirate 5X SSCT.

   .. important::
      At this point, the samples no longer contain formamide, so the plate can be safely removed from the fume hood.

6. Pre-amplify samples in 200 µL of amplification buffer for 30 min at room temp.
   While waiting, begin *Hairpin Preparation*:

   a. Prepare 9 pmol each of hairpin h1 and h2 by pipetting 3 µL of 3 µM stock (per sample) in PCR tubes. Use a **separate tube** for each hairpin.
   b. Denature hairpin secondary structure by incubating the tubes at 95ºC for 90 seconds. Use the "Instant incubate" function on the black thermocyclers.
   c. Cool hairpins in the dark by placing them in a foil-wrapped jar at room temperature for 30 minutes.
   d. Prepare hairpin solution by combining h1 and h2 hairpins with 70 µL amplification buffer (per sample) in an Eppendorf tube.

7. Spin down, and aspirate amplification buffer.
8. Resuspend in 70 µL of the hairpin/amplification buffer solution, and incubate samples **overnight (at least 12 hours)** in the dark at room temperature.

   .. note:: 
      After adding the hairpins, keep the plate in the dark (i.e., wrapped in foil) from here on.

Day 3
===========

.. time:: 1 hour

1. Spin down, and aspirate hairpin solution.
2. Resuspend in 200 µL of 5X SSCT, and incubate for 30 min in the dark at room temp.
3. Spin down, and aspirate 5X SSCT.
4. Resuspend in 200 µL of 5X SSCT, and incubate for 5 min in the dark at room temp.
5. Spin down, and aspirate 5X SSCT.
6. Resuspend in PBS. Optionally, split each sample across several wells (the columns you left empty at the beginning). Store at 4ºC in the dark until flow cytometry.