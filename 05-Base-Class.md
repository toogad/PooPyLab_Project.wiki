The unit_procs/base.py defines the poopylab_obj class that serves as the base for all other unit process classes in the same project folder.

The poopylab_obj is meant to be a quick view of the common interface shared by its derived classes. All the common interface defined here can be virtual. Unique functions and methods to a specific unit process class are added to that class only.

# poopylab_obj:
    An abstract class serving as the base for splitter, pipe, influent, effluent, WAS, asm_reactor, 
    final_clarifier, etc.

    ## Functions:


    ### set_flow_data_src(self, branch, flow_data_src): 

        Set the flow data source of the specified branch for the flow balance calculations. For instance, a 
        splitter has one inlet connected to the underflow of a final_clarifier, one mainstream outlet connected 
        to return activated sludge (RAS) line, and one sidestream outlet connected to a waste activated sludge 
        (WAS) line. The RAS flow may be specified by the user and the WAS flow is driven by the desired sludge 
        retention time (SRT). As a result, the flow balance of this splitter is driven by its downstreams. 
        
            Inlet_flow = Mainstream_Outflow + Sidestream_Outflow
        
        This inlet flow then shall be passed along upstream to the final_clarifier's underflow, so on and so 
        forth. 

        In another process, a splitter may receive a flow rate determined by its upstream operation, with its 
        sidestream flow set by the user or program run time. As a result, its flow balance becomes 
        
            Mainstream_Outflow = Inlet_flow - Sidestream_Outflow 
        
        in each round of simulation run.

        Therefore, before the steady state simulation, the main loop will ensure all the branches in all the 
        units on the process flow diagram (PFD) are set with a flow data source tag (TBD|UPS|DNS|PRG, or 
        ToBeDetermined|Upstream|Downstream|Program).

        The flow data source setting of one process unit may influence its upstream and downstream neighbors. 
        This is done by calling the forward_set_flow() and backward_set_flow() functions in the utils.run 
        library by the main loop.