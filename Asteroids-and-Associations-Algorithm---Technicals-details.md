The project is organised into two main files. Each functions are documented and tested with doctest. 
* intra_night_associations.py
  This file implements the intra night associations. It associates the observations seen in the same night and output a set of tracklets. Each tracklets has its own trajectory id.
* night_to_night_associations.py
  This file contains the code to make the nigth to night associations. Four differents associations are made between the night.
  * (1) Trajectories and tracklets associations : The extremity of the trajectories are associated with the extremity of the tracklets detected by the intra nigth association.
  * (2) Trajectories and observations : the extremity of the trajectories are associated with a new observations from the new night.
  * (3) tracklets and observations : the extremity of the tracklets are associated with the new observations from the new night.
  * (4) observations and observations : the old observations from the previous nights are associated with the new observation from the new night.

The four associations are applied in this order during the night to night association process and each kind of associations are mutualy exclusive. It means that if a trajectory, a tracklet or an observation is associated during a step then it is removed for the other step of the association. Moreover, the observations associated during the intra night step are removed from the set of new observations for the night to night step.
