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

## get_flow_data_src(self):
Return the three flow data source tags for inlet/main_outlet/side_outlet.

## assign_initial_guess(self):
Set the process unit with the initial guess model component state (concentrations) before the integration procedure.

## is_converged(self, limit):
Return True if the relative difference of the model components between the previous and current simulation rounds is within the given limit. False, otherwise.

## get_type(self):
Return the type of process unit of self: Splitter, Pipe, ASMReactor, Influent, Effluent, WAS, etc.

## has_sidestream(self):
Return True if the process unit has a sidestream. False otherwise.
In fact, the splitter class is the first generation of inheritance from poopylab_obj. Therefore, all process units have a "sidestream". However, for classes like pipe, asm_reactor, influent, effluent, and WAS, their sidestream is set to "None" with zero flow.

## add_upstream(self, discharger, branch):
Add the branch of the discharger to self's inlet{}.

## has_discharger(self):
Return True if the process unit has been connected with an upstream unit. False otherwise.

## totalize_inflow(self):
Return the sum of all inlet flows for the process unit.

## blend_inlet_comps(self):
Based on the current total inlet flow (may or may not be updated), calculate the average concentration of each model component. Generally, it is a good idea to call after totalize_inflow().

## update_combined_input(self):
Wrapper to update both inlet flows and concentrations. It first calls totalize_inflow() and then blend_inlet_comps().


