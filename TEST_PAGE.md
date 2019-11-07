### Web Front-end for Dakota containers
Here is the log that describes the work done to develop a web front-end to launch Dakota containers running images of codes: [[Dakota web front-end|Dakota\_Web\_Front]].
<br/><br/><br/>


### Installing Dakota
Dakota seems to be available on most architectures.<br/>
On freia machines at CCFE, simply load the dakota module: `module load dakota`.<br/>
On Marconi, you need to apply the following modules to get dakota:
```
module load profile/eng
module load autoload dakota
```
<br/>
The full documentation for Dakota can be found here: [https://dakota.sandia.gov/](https://dakota.sandia.gov/).<br/>
Also, some useful Dakota examples and docs on the web:
[https://dakota.sandia.gov/sites/default/files/docs/6.3/html-ref/input_file_examples.html](https://dakota.sandia.gov/sites/default/files/docs/6.3/html-ref/input_file_examples.html)
<br/><br/><br/>

### Using Dakota for a basic multi-dimentional scan
In order to make a simple scan, first install JOREK wherever you are running. Then, clone the main dakota example:
```
git clone https://github.com/spamela/ALC_IRIS.git
cd ALC_IRIS/Dakota/dakota_simple
```
In that folder you will find several files and folders.<br/>
First, consider the python script `modify_profiles.py`:
```
chmod +x modify_profiles.py
./modify_profiles.py
```
which simply illustrates what we are doing here with Dakota. Given a JT-60SA equilibrium, based on JETTO simulations, and used by S.Futatani for pellet simulations, we scan the pedestal pressure gradient. Indeed, the pedestal profile given by JETTO is absolutely not physical (much too wide), and therefore this is a good exercise to scan both the density and temperature gradients in order to find a peeling-ballooning unstable case. In addition, the interest here is to find an equilibrium which is only slightly below the stability threshold, which will be very beneficial to S.Futatani, who needs to trigger the ELM starting from a stable equilibrium. ie. if he uses a very stable case, like the one sent by JETTO, the pellet probably won't ever trigger an ELM, but if he uses an unstable case, he will not know if the pellet triggers, since there would be a natural ELM anyway, hence, he needs to be just below the threshold.<br/>
Anyway, when scanning the pressure gradient, this changes the edge current, and therefore the edge FFprime also needs to be modified. This can be seen in the file `files_for_dakota/injt60sa.scan`, which includes flags for the variables to change:
```
 rho_0       = 1.000000
 rho_1       = 0.030000
 rho_coef(1) = -0.440000
 rho_coef(2) = -0.885000
 rho_coef(3) = 0.673000
 rho_coef(4) = CHANGE_RHO4 !0.080000
 rho_coef(5) = CHANGE_RHO5 !0.960000
 
 T_0         = 0.426600
 T_1         = 0.006200
 T_coef(1)   = -0.747898
 T_coef(2)   = -0.085174
 T_coef(3)   = 0.216169
 T_coef(4)   = CHANGE_T4 !0.057743
 T_coef(5)   = CHANGE_T5 !0.947335
 
 FF_0       = 1.4
 FF_1       = 0.0
 FF_coef(1) = -0.4
 FF_coef(2) = -0.8
 FF_coef(3) = +0.2
 FF_coef(4) = 0.005
 FF_coef(5) = 1.005
 FF_coef(6) = CHANGE_FF6 !-0.35
 FF_coef(7) = CHANGE_FF7 !0.92
 FF_coef(8) = CHANGE_FF8 !0.07
```
Note that in Dakota, there is a `dprepro` code that can replace variables from your input file directly, eg. by using flags like `{x1}`. However in this case, because we want to have a smooth scan, the FFprime depends on our choice of the pressure gradients, and so we use the Dakota variables as rulers for the amplitude of our gradients. Basically, we have two Dakota variables, `{x1}` and `{x2}`, each going from 0 to 1, to scan the density and temperature gradient respectively between the two extrema plotted in `modify_profiles.py`. As seen in the JOREK wrapper script `simulator_script.perl`, the `{x1}` and `{x2}` are retrieved from Dakota using a very simple template input file `files_for_dakota/get_dakota_input.template`, then, these variables are used to scan the `tanh` width and position for the density and temperature, as
```
rho_width  = rho_width_min  + x1 * (rho_width_max  - rho_width_min)
T_width    = T_width_min    + x2 * (T_width_max    - T_width_min)
rho_position = rho_position_min  + x1 * (rho_position_max  - rho_position_min)
T_position   = T_position_min    + x2 * (T_position_max    - T_position_min)
```
where the min/max values are chosen as the same values that give the profiles of `modify_profiles.py`. Also, since the FFprime needs to be scaled as well, we use the average of the gradient scan, `(x1 + x2)/2`, to go from a low bootstrap to a high bootstrap. This can also be seen in the file `simulator_script.perl`. Then, the script replaces the values in the input file, using a homemade perl script `files_for_dakota/my_change_file.perl`, and runs JOREK to get an equilibrium. It also runs a post-processing of the equilibrium to get the bootstrap current. It is important to note that the JOREK post-processing code `jorek.git/diagnostics/jorek2vtk.f90` has been modified in order to print out the maximum edge current and bootstrap current (this will be used later). Such a file can be obtained here:
```
wget https://raw.githubusercontent.com/spamela/ALC_IRIS/master/Dakota/jorek2vtk.f90
```
<br/>
Now, the Dakota input file, dakota_jorek.in is very simple:

```
environment
  tabular_data
    tabular_data_file = 'dakota_jorek.dat'<br/>
method
  multidim_parameter_study
    partitions = 5 5<br/>
model
  single<br/>
variables
  continuous_design = 2
    descriptors       'x1'      "x2"
    lower_bounds      0.0       0.0
    upper_bounds      1.0       1.0<br/>
interface,
        fork
          analysis_driver = 'simulator_script.perl'
          parameters_file = 'dakota_params.in'
          results_file    = 'dakota_params.out'
          work_directory named='workdir_jorek' directory_tag directory_save file_save
          copy_files = 'files_for_dakota/*'
        asynchronous
          evaluation_concurrency = 48<br/>
responses
  response_functions = 4
  no_gradients
  no_hessians
```
Basically:
* we save the output data into `dakota_jorek.dat`
* we do a multi-dimensional partition with two variables with a 5x5 grid domain
* for variables `x1` and `x2` both going from 0 to 1
* we use a script interface to run JOREK, namely the `simulator_script.perl`
* we save all the working directories of Dakota as `workdir_jorek.##`
* we request all the files from the directory `files_for_dakota`
* we run all scan cases in parallel (since they are independent) using 48 cores (this is for one Marconi node)
* and we collect 4 functions at the end for Dakota to save into `dakota_jorek.dat` (these for function are the output of the `simulator_script.perl`: current, current-target, edge-current, bootstrap-current).
<br/>
The code is simply run as:
```
cp files_for_dakota/injt60sa.scan files_for_dakota/injt60sa.template
dakota -i dakota_jorek.scan -o dakota_jorek.out
```
Or using the run_job SLURM script for Marconi<br/>
After all this, you can also plot the 2D data using this simple python script `plot_2D_array.py`, which reads the `dakota_jorek.dat` file.
<br/><br/><br/>

### Running an optimisation with Dakota
Here we optimise an equilibrium to ensure that we have the correct total current and bootstrap current. Since changing the edge pressure gradient changes the bootstrap current and the plasma volume and total current etc., there is no guarantee that the simple scaling of our FFprime in the above scan will result in an equilibrium that is consistent with the initial case. Clone the example if you haven't already:
```
git clone https://github.com/spamela/ALC_IRIS.git
cd ALC_IRIS/Dakota/dakota_simple
```
In there you will fin several files and folders.<br/>
Again, there are two parameters, `x1` and `x2`, for the global current profile and the edge current respectively. However, in the JOREK template, we do not have any FLAG values, like `CHANGE_FF1`. The reason for this is that this optimisation is aimed at optimising a given JOREK input file. For example, a file that was previously produced by a dakota scan, and which therefore does not have any flag. Nevertheless, the values of the FFprime function that will be changed by `simulator_script.perl` are the following:
```
 FF_0       = 1.4
 FF_1       = 0.0
 FF_coef(1) = TO_BE_CHANGED !-0.4
 FF_coef(2) = TO_BE_CHANGED !-0.8
 FF_coef(3) = +0.2
 FF_coef(4) = 0.005
 FF_coef(5) = 1.005
 FF_coef(6) = TO_BE_CHANGED !-0.35
 FF_coef(7) = 0.92
 FF_coef(8) = 0.07
```
The first two are controlled by `x1` to change the global current. In the `simulator_script.perl`, the sum of `FF_coef(1)+FF_coef(2)+FF_coef(3)` is always kept to be -1. These parameters are a polynomial that looks like
```
P = FF_0 + FF_coef(1)*psi + FF_coef(2)*psi**2 + FF_coef(3)*psi**3
```
hence by keeping the sum to -1, we ensure the FFprime always goes from FF_0 (at psi=0) to 0 (at psi=1). So, for example, if FF_coef(1)=-1 and the other two are zero, you have a linear slope of the current, and if instead, you have FF_coef(2)=-1 and the other two are zero, you have a downward parabola in current, which will result in much more total current in the plasma. This is how we control the global current.<br/>
The third parameter is the amplitude of the edge current, which is controlled by `x2`, to make sure the edge current is close to the bootstrap current.<br/>
As seen at the end of the `simulator_script.perl`, we output a single function that needs to be minimised:
```
F = 100.0*(current - target_current)**2 / target_current**2 + (j_edge - 1.2*j_boot)**2 / (1.2*j_boot)**2
```
In other words, by minimising this function, we make sure the total current converges to the target current we set as input, and likewise we make sure the edge current converges to 120% of the bootstrap current for that corresponding equilibrium. Note that we have a factor 100 for the current, because changing the current profile has less effect than actually changing the edge current. But this value can be adjusted at will of course.<br/>
Here again, the dakota input file `dakota_jorek.in` is very simple:
```
environment
  tabular_data
    tabular_data_file = 'dakota_jorek.dat'

method
  optpp_fd_newton
    convergence_tolerance = 1e-5
    max_iterations = 100

model
  single

variables
  continuous_design = 2
    descriptors       'x1'      "x2"
    initial_point     -0.4      -0.4
    lower_bounds      -1.5      -0.6
    upper_bounds      -0.1      -0.35

interface,
        fork
          analysis_driver = 'simulator_script.perl'
          parameters_file = 'dakota_params.in'
          results_file    = 'dakota_params.out'
          work_directory named='workdir_jorek' directory_tag directory_save file_save
          copy_files = 'files_for_dakota/*'
          #aprepro
          #deactivate active_set_vector
        asynchronous
          evaluation_concurrency = 16

responses
  objective_functions = 1
  numerical_gradients
    method_source dakota
    interval_type forward
    fd_step_size = 1.e-5
  no_hessians
```
Basically:
* we save the output data into `dakota_jorek.dat`
* we do an optimisation using the Newton method with a convergence of 1.e-5 and 100 maximum steps
* for 2 variables `x1` and `x2`, starting both at values -0.4 and -0.4
* we use a script interface to run JOREK, namely the `simulator_script.perl`
* we save all the working directories of Dakota as `workdir_jorek.##`
* we request all the files from the directory `files_for_dakota`
* we run cases in parallel when possible using 16 cores (note that the optimisation is sequential and thus poorly parallelised, however, when Dakota calculates the gradients, it needs to evaluate the JOREK code for several input values, and these can be run in parallel at least...)
* and we collect 1 function at the end for Dakota to minimise
At the end of the run, at the bottom of the file `dakota_jorek.out`, you have the best run found.
<br/><br/><br/>

### Running Dakota in chain, to optimise each equilibrium of the multi-dim scan
Now, we want to combine the above Dakota utilities. There seems to be an hybrid way to run Dakota with multiple models sequentially, however, this seems to be aimed at single cases models, eg. coarse optimisation followed by precise optimisation. But I could not make it work for a multi-dim scan that produces several work-dirs, and then run the optimisation in each work dir. In the end, it seems much simpler to have a script that takes care of this by launching multiple dakota jobs... For the moment, this is done simply with a perl script:
```
git clone https://github.com/spamela/ALC_IRIS.git
cd ALC_IRIS/Dakota/dakota_simple
cp files_for_dakota/injt60sa.scan files_for_dakota/injt60sa.template
dakota -i dakota_jorek.scan -o dakota_jorek.out
./launch_optimisations.perl
```

=== DAKOTA and DOCKER together ===
Now, let's try to integrate [[Dakota and Jorek together into Docker|Dakota\_Jorek\_Docker]] containers.<br/>
[[See here|Docker\_docs]] for the Docker logs.

