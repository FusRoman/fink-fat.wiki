## File description
The project is organised into two main files. Each functions are documented and tested with doctest. 
* intra_night_associations.py
  This file implements the intra night associations. It associates the observations seen in the same night and output a set of tracklets. Each tracklets has its own trajectory id. The intra night associations take as input the observation of one night and output the set of tracklets detected in this night.
* night_to_night_associations.py
  This file contains the code to make the nigth to night associations.The night to night associations take as input the set of trajectories, the set of old observations and the set of new observations and output all the associations that can be made during the two involved night. Four differents associations are made between the nights.
  * (1) Trajectories and tracklets associations : The extremity of the trajectories are associated with the extremity of the tracklets detected by the intra nigth association.
  * (2) Trajectories and observations : the extremity of the trajectories are associated with a new observations from the new night.
  * (3) tracklets and observations : the extremity of the tracklets are associated with the new observations from the new night.
  * (4) observations and observations : the old observations from the previous nights are associated with the new observation from the new night.

## Association process

The four types of associations are applied in that order during the night to night association process and each kind of associations are mutualy exclusive. It means that if a trajectory, a tracklet or an observation is associated during a step then it is removed for the other step of the association. Moreover, the observations associated during the intra night step are removed from the set of new observations for the night to night step.

## Inputs of the association algorithm
The association algorithm have 3 main input named trajectory_df, old_observation and new_observation. All are pandas dataframe and need to have some column requirement in order to execute the algorithm.
* All inputs need at least the following columns :
  * ra : right ascension
  * dec : declinaison
  * dcmag : apparent magnitude
  * fid : photometric filter used during the observation
  * candid : alert id
  * nid : night identifer of the observation night
  * jd : julian date of the observations
  * trajectory_id : the trajectory identifier assign by the association algorithm

## Parameters
The linkage algorithm used a number of parameters to perform the association. The common parameters between the intra and the inter night association are :
* separation criterion : the separation limit between two alerts to be associated
* magnitude criterion : the maximum of magnitude difference that can occur between two alerts. This parameters exist in two version, one to apply the mgnitude limit between alert that have been observed in the same filte and the other to apply between two alerts not observed in the same filter.

The angle criterion is specific to the inter night association and used to constraint the aperture angle during the association process. This angle computation needs three observation to be performed and can only be applied during associations that involved trajectories.

## Report
All night, a report is produce by the night to night association process. This report contains a lot of statistics about the association process like the number of association done by separation, the number of association filtered by magnitude, ...
These reports are save under json format. A plotting function is planned in the futur.