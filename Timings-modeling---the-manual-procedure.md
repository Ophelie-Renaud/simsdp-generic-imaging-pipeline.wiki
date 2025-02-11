Here are the manual and tedious method for modeling the computation time varying parameters, this allow facilitating algorithm exploration to identify scaling bottleneck:

1. Build the the benchmark that will be stored in [averages](https://gitlab-research.centralesupelec.fr/dark-era/simsdp-generic-imaging-pipeline/-/tree/main/polynomial_timing/averages?ref_type=heads) folder:

   1. In **PREESM**, the timings algorithm are provided in the algo/ folder select for example `grid_timing.diagram` and tune the parameter values: `NUM_VIS` [1000000; 2000000;3000000;4000000], `GRID_SIZE` [65536; 262144; 589824; 1048576; 1638400; 2359296; 3211264; 4194304]; , `NUM_MINOR_CYCLE`.
   2. Open `timing.scenario` and check that the algorithm is `grid_timing.pi`
   3. Generated the code: click on `codegen2.worklow` > `run workflow` > select `timing.scenario. This has to be done for each configuration.

2. Run the code: `cd Code` > `cmake.` > `make` > `./project_name`, a file with the computed timing is generated in the folder.

3. For each configuration concatenate the file such as : `time acquisition1; GRID_SIZE1; NUM_VISIBILITY1;time acquisition2; GRID_SIZE2; NUM_VISIBILITY2;...`

4. Executing the `plot_and_fit_averages.py` script to obtain the fit function. Install scipy `pip install scipy`. Execute : `python plot_and_fit_averages.py <input_file> <num_axis[1-2]> <dof[1-2]> <num_x_datapoints[1]> <num_y_datapoints [file_len/3]>` where the two last parameter are used for deconv,degridding etc. ex `python plot_and_fit_averages.py degrid.csv 2 1 8 4`(on the benchmark there is 8 GRID_SIZE and 4 NUM_VIS).

   <div style="text-align: center;">
       <img src="https://raw.githubusercontent.com/Ophelie-Renaud/simsdp-generic-imaging-pipeline/refs/heads/main/polynomial_timing/Figure_1.png" alt="Description alternative" style="max-width: 80%;">
       <p><b>Figure 1:</b> 
       <pre><code>python plot_and_fit_averages.py degrid.csv 2 1 8 4</code></pre>  
   	RMSE: 2929.136239024687; <br>
      Polynomials: [-7.57870456e+02  1.11207625e-03  4.67772660e-04]
      </p>
   </div>


   <div style="text-align: center;">
       <img src="https://raw.githubusercontent.com/Ophelie-Renaud/simsdp-generic-imaging-pipeline/refs/heads/main/polynomial_timing/Figure_2.png" alt="Description alternative" style="max-width: 80%;">
       <p><b>Figure 2:</b> 
   	In the original GIP paper the retain value are:
       <pre><code>python plot_and_fit_averages.py degrid.csv 2 2 8 4</code></pre>   
   	RMSE: 1310.353129574978; <br>
    Polynomials:  [-5.38868774e+02  8.93032173e-04 -1.99593895e-11  9.06752993e-04
     1.90789332e-10 -2.23468265e-10]
      </p>
   </div>


   <div style="text-align: center;">
    <img src="https://raw.githubusercontent.com/Ophelie-Renaud/simsdp-generic-imaging-pipeline/refs/heads/main/polynomial_timing/Figure_3.png" alt="Description alternative" style="max-width: 80%;">
    <p><b>Figure 3:</b> 
   The dof value that offer the best RMSE for 8x4 input parameter is 6:
    <pre><code>python plot_and_fit_averages.py degrid.csv 2 6 8 4</code></pre>  
   RMSE: 254.3481181405604; <br>
   Polynomials: [ 5.31713245e+04 -8.30510174e-02  2.42638662e-08  1.12866458e-14
    -5.01452759e-21  3.07430467e-31  1.10957450e-34 -2.16795144e-02
     3.83814482e-08 -2.25243447e-14  4.15817783e-21  2.80271118e-28
    -1.08010603e-34  8.34323283e-09 -5.89982326e-15  4.00900882e-21
    -1.06617401e-27  1.09531005e-34 -5.42048113e-15 -2.23817508e-22
    -1.06094371e-28 -3.91299875e-36  2.55420177e-21  1.59977576e-28
     1.48860113e-35 -5.80263610e-28 -2.24210276e-35  5.00611356e-35]
   </p>
   </div>


   > [!NOTE]
   >
   > The axis represent: 
   >
   > - z:  the execution time for each configuration.
   >
   > - x: the fisrt parameter, here GRID_SIZE.
   >
   > - y: the second parameter, here NUM_VIS
   >
   > For each Figure:
   >
   > - The upper plot represent the measured data for each x,y value.
   >
   > - The bottom plot represent the polynomial model of the fitting function.

We target a Root Mean Square Error (RMSE) as short as possible while minimizing the number of coefficient , the value are the coefficient of the polynomials. The number of coefficients has an impact on the RMSE and must be less than the number of points acquired, otherwise it crashes, you should respect the following:

	num_coeffs = (dof + 1)(dof + 2) / 2 ≤ num_points

hence:

	dof ≤ (-3 + sqrt(9 + 8 × num_points)) / 2

As you can see all these steps while necessary are tedious manually. We provide a solution in [polynomials_timing](https://gitlab-research.centralesupelec.fr/dark-era/simsdp-generic-imaging-pipeline/-/tree/main/polynomial_timing?ref_type=heads) folder.