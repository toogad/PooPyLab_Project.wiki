(The main_loop() function is still under development. It is going to be part of the utils.run routines. The tested routines from testing will be included in the main_loop().)

The main loop is basically top level control of the simulation procedure. The user-defined process flow diagram (PFD) will be imported into main loop.

The main loop:

1. Checks the validity of the user-defined process flow diagram (PFD);

2. Prepares the simulation by generating initial guess and assigns the results to the relevant 
   process units;

3. Initiates flow balancing of the PFD for steady state simulation;

4. Runs the simulation until the convergence criteria are met or the maximum number of iterations 
   is reached;

5. Outputs simulation results.
