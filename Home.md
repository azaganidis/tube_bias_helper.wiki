Welcome to the tube_bias_helper wiki!
# Adding plate characteristic curves
Each tube_curve_* file describes one curve.
The files are structure as one data point per line, with first column the voltage and second the Ia in mA.
A logarithmic function is fitted on the points, so the more points you add -by looking at the data-sheet- the more accurate the curve will be. 

To display the curves, modify the script (tube_plot.gp) and follow the example of curve_file_2. The data file for curve_file_1 can be modified, but only modify the code for that if you know what you are doing, as it is used in calculations of expected power.

Finally, if you wish, open an issue sharing the files. If there are contributed profiles, I will modify the script to accept tube model as input, and use the saved curves.  