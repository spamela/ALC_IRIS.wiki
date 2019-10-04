== Activity log for VECMA apps ==

Following VECMA Hackathon on 23-24 Sept 2019 at Brunell university, recording activities.

=== Running easyVVUQ with JOREK ===

easyVVUQ is a tool to launch varying parameter sample scans for a given application. Similarly to Dakota, it can run to launch a blackbox code. The input and output of that blackbox application need to be adapted to the tool. The input is given as a template, including specific flags to change the values of your input variables. Whereas in Dakota the flag to point to a variable value is defined as <code>{x1}</code>, for easyVVUQ the flag is defined as <code>$x1</code>. However in Dakota you are required to do the preprocessing of the input.template by hand, in your script, in easyVVUQ this is done automatically.<br/>
Following the tutorial, the blackbox step of the workflow is created by a perl script that handles the JOREK input/output. For example, you can use the following file <code>run_jorek.perl</code>
 #!/usr/bin/perl<br/>
 use strict;
 use warnings;<br/>
 # --- Arguments
 my $n_arg = $#ARGV + 1;
 my @my_args = ();
 foreach my $a(@ARGV)
 {
   push @my_args, $a;
 }<br/>
 my $jorek_dir = "/marconi_work/FUA33_ELM-UK/spamela/VECMA/jorek_test/jorek";
 my $jorek_exe = "jorek_model303";<br/>
 my $jorek_bin = $jorek_dir."/".$jorek_exe;
 my $jorek_inp = $my_args[0];<br/>
 my $command = $jorek_bin." < ".$jorek_inp." > jorek_output.txt 2>&1";
 my $jorek_out = `$command`;
 $jorek_out = `cat jorek_output.txt`;
 my @split_output = split("current          :",$jorek_out);
 my $split_output = $split_output[1];
 @split_output = split("icurrent  (in/out)        :",$split_output);
 $split_output = $split_output[0];
 my @get_current = split("beta_p           :",$split_output);
 my $get_current = $get_current[0];
 @get_current = split("MA",$get_current);
 $get_current = $get_current[0];
 $get_current =~ s/^\s+|\s+$//g;<br/>
 my @get_volume = split("Volume           :", $split_output);
 my $get_volume = $get_volume[1];
 @get_volume = split(/\s+/, $get_volume);
 $get_volume = $get_volume[1];<br/>
 my $filename = 'output.csv';
 open(my $fh, '>', $filename) or die "Could not open file '$filename' $!";
 print $fh "Volume,Current\n$get_volume,$get_current\n";
 close $fh;
<br/>
This script expects the name of the JOREK input file as argument, ie. it is run as:
 ./run_jorek.perl intear
and it outputs the expected CSV format for easyVVUQ. In this case, we record the volume and the current, eg. the file <code>output.csv</code>
 Volume,Current
 197.3787825,0.2038152
<br/>
In order to launch easyVVUQ with this script, of course you need to have the code installed, in this case in <code>/marconi_work/FUA33_ELM-UK/spamela/VECMA/jorek_test/jorek</code>, and the template input file <code>intear.template</code> should look like this:
 &in1<br/>
  restart = .f.
  regrid  = .f.
  tstep   = 1!1000.
  nstep   = 0!2<br/>
  nout = 1<br/>
  fbnd(1)   = 2.
  fbnd(2:4) = 0.
  mf        = 0<br/>
  ellip  = 1.
  tria_u = 0.
  tria_l = 0.
  quad_u = -0.
  quad_l = -0.<br/>
  xampl  = +0.
  xsig   = 0.6
  xwidth = 1.5
  xtheta = 4.7
  xshift = 0.0
  xpoint = .f.<br/>
  R_begin = 2.9
  R_end   = 3.1
  Z_begin = -0.1
  Z_end   = 0.1<br/>
  R_geo = $R_geo_input !10.0
  Z_geo = 0.<br/>
  F0    = 10.0<br/>
  amin     = 1.<br/>
  n_R      = 0
  n_Z      = 0
  n_radial = 41
  n_pol    = 16<br/>
  n_flux   = 41
  n_tht    = 16
  n_open   = 0
  n_leg    = 0
  n_private = 0<br/>
  eta   = 1.d-6
  visco = 1.d-7<br/>
  eta_num = 0.d-10
  visco_num = 0.d0<br/>
  D_par  = 0.d0
  D_perp = 1.d-7<br/>
  ZK_par  = 1.d0
  ZK_perp = 1.d-7<br/>
  FF_0 = $FF_0_input !1.173
  FF_1 = 0.
  FF_coef(1)  = -1.0
  FF_coef(2)  = 0.d0
  FF_coef(3)  = 0.d0
  FF_coef(4)  = 0.03d0
  FF_coef(5)  = 5.0d0
  FF_coef(6)  = 1.d0
  FF_coef(7)  = 10.d0
  FF_coef(8)  = 1.d0<br/>
  heatsource     = 0.d0
  particlesource = 0.d0<br/>
  T_0 = $T_0_input !1.d-6
  T_1 = 1.d-8
  T_coef(1) = -0.8d0
  T_coef(2) = +0.0d0
  T_coef(3) = 0.d0
  T_coef(4) = 1.d0
  T_coef(5) = 5.d0<br/>
  rho_0 = 1.
  rho_1 = 1.
  rho_coef(1)  =  0.0
  rho_coef(2)  =  0.0
  rho_coef(3)  =  0.0
  rho_coef(4)  =  1.d0
  rho_coef(5)  =  5.d0<br/>
 /
<br/>
Here it is clear that we have chosen to allow the variation of three variables, <code>$R_geo_input</code>, <code>$FF_0_input</code> and <code>$T_0_input</code>.<br/>
Finally, we launch easyVVUQ using the python script <code>easyvvuq_jorek_test.py</code>
 import os
 import easyvvuq as uq
 import chaospy as cp<br/>
 # 0. Setup some variables describing app to be run
 #
 #    gauss.py is in current directory and takes one input file
 #    and writes to 'output.csv'.
 cwd = os.getcwd()
 input_filename = 'intear_input'
 cmd = f"{cwd}/run_jorek.perl {input_filename}"
 out_file = "output.csv"
 # Template input to substitute values into for each run
 template = f"{cwd}/intear.template"<br/>
 # 1. Create campaign
 my_campaign = uq.Campaign(name='jorek_intear', work_dir=".")<br/>
 # 2. Parameter space definition
 params = {
     "FF_0_input": {
         "type": "float",
         "min": 1.0,
         "max": 2.0,
         "default": 1.173
     },
     "T_0_input": {
         "type": "float",
         "min": 1.e-7,
         "max": 1.e-4,
         "default": 1.e-6
     },
     "R_geo_input": {
         "type": "float",
         "min": 9.0,
         "max": 11.0,
         "default": 10.0
     }
 }<br/>
 # 3. Wrap Application
 #    - Define a new application (we'll call it 'gauss'), and the encoding/decoding elements it needs
 encoder = uq.encoders.GenericEncoder(template_fname=template,
                                      target_filename=input_filename)<br/>
 decoder = uq.decoders.SimpleCSV(
             target_filename=out_file,
             output_columns=['Volume', 'Current'],
             header=0)<br/>
 my_campaign.add_app(name="jorek_intear",
                     params=params,
                     encoder=encoder,
                     decoder=decoder
                     )<br/>
 # 4. Set a collation element
 #    - This will be responsible for aggregating the results
 collater = uq.collate.AggregateSamples(average=True)
 my_campaign.set_collater(collater)<br/>
 # 5. Specify Sampler
 #    -  vary the `mu` parameter only
 vary = {
     "FF_0_input": cp.Uniform(1.0, 2.0),
 }<br/>
 my_sampler = uq.sampling.RandomSampler(vary=vary)<br/>
 my_campaign.set_sampler(my_sampler)<br/>
 # 6. Get run parameters
 my_campaign.draw_samples(num_samples=3,
                          replicas=2)<br/>
 # 7. Create run input directories
 my_campaign.populate_runs_dir()<br/>
 # 8. Run Application
 #    - gauss is executed for each sample
 my_campaign.apply_for_each_run_dir(uq.actions.ExecuteLocal(cmd))<br/>
 # 9. Collate output
 my_campaign.collate()<br/>
 my_campaign.get_collation_result().to_csv('error.csv')<br/>
 # 10. Run Analysis
 #     - Calculate bootstrap statistics for collated data
 stats = uq.analysis.EnsembleBoot(groupby=["FF_0_input"], qoi_cols=["Current"])
 my_campaign.apply_analysis(stats)
 print("stats:\n", my_campaign.get_last_analysis())<br/>
<br/>
This is run as:
 python3 ./easyvvuq_jorek_test.py
<br/>
It is important to note that the parameter <code>replicas=2</code> is quite important. This is designed for code that have some random generator element to them, such that if you run twice with the same input, you might get different outputs. Of course in the case of JOREK, this is not the case, and therefore you could assume that having <code>replicas=1</code> is sufficient. However, for some reason the analysis of the final result has a bug and it expects <code>replicas>=2</code>. This was raised as an issue on the VECMA-easyVVUQ github.

=== Running easyVVUQ-QCGPJ ===

The VECMA tool easyVVUQ runs your application in serial mode. It just creates the run-dirs with the appropriate input files and then runs each job one after the other. The QCG Pilot-Job (QCG-PJ) is designed to run applications like easyVVUQ in parallel, based on the SLURM scheduler. It has been integrated with easyVVUQ and a tutorial is available to show a simple example for this.<br/>
However, the official [https://github.com/vecma-project/VECMAtk/blob/master/tutorials/M12/easyvvuq-qcgpj/guide/EasyVVUQ%20%26%20QCGPJ%20-%20Tutorial.md EasyVVUQ-QCGPJ tutorial] does not work properly (problems with python dependencies probably). Instead, to run easyvvuq-qcgpj, run the following to install directly the latest version of the tutorial:
 git clone https://github.com/vecma-project/EasyVVUQ-QCGPJ.git
 cd EasyVVUQ-QCGPJ/
 module load python/3.6.4
 virtualenv ./virtualenvs/easyvvuq-qcgpj2
 . ./virtualenvs/easyvvuq-qcgpj2/bin/activate
 pip3 install .
 python3 ./tests/test_cooling_pj.py
this will run all the Campaign runs in /tmp/ directory...
