Comparative and Quantitative Analysis of Deformation Styles: Japan Trench vs Izu-Bonin Trench
Supplementary Materials

The electronic supplementary materials contain files and data that are used to produce graphs and maps as shown in this dissertation. The description of these files is as follows.

1. Alvin_Chung_Supplementary_Code contains all Python codes used for filtering data, calculating summed moment tensors, strain rates, relative plate velocities, and reproducing model results.

2. All .gmt files are scripts used to produce maps and cross-section focal mechanisms.

3. The directory Zone Boundaries contains all .kml files with the coordinates of the divided zones in this study, while Plate_Boundaries.txt files contain all the plate boundary coordinates used in maps.

4. CMT_ALL_Record_Region.txt contains all the earthquakes recorded in the CMT catalog. Zone filtered files are listed as Backarc_Zone.txt and Forearc_Zone.txt. These files were further filtered by depth, producing Depth_n_Zone.csv. Note that Shallow_1 represents the depth range 0–14 km, Shallow_2 for 14–28 km, Shallow_3 for 28–70 km, Int for 70–300 km, and Deep for >300 km.

5. Summed_FM_Geographic.txt contains all summed moment tensors by zone, and a corresponding map can be produced by running Summed_FM_Geographic.gmt.

6. Summed_FM_Zone.txt lists summed moment tensors by depth subdivision, and running the code named Analysis_Depth_Zone_FM.gmt produces cross-sectional focal-mechanism plots.

7. M0_Zone.txt contains scalar moments by zone, and Mw_Zone.txt contains moment magnitudes by zone. These files were then filtered to plot Gutenberg-Richter graphs and calculate relative velocities.

8. H_Strain_n.csv contains data for plotting the strain rate map using Strain_Map.gmt.

9. Velocity_Model_Location_Samples.txt contains all plate velocity details used to plot the vectors derived from the ITRF2020 model by running Velocity_Model_Map.gmt.

10. GSRM_Strain.txt contains data of the Global Strain Model of Kreemer et al. (2014). The strain model is reconstructed using Python code.
