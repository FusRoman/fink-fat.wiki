# Solar System Science with Fink

## What is the science provided by Fink for Solar System object ?
All night, Fink process the alert stream from the ZTF and execute science module on each individuals alerts of the stream. Many informations are added to each alerts in respect to the outputs of these sciences modules pipeline. One of this science module is able to produce a number of Solar System candidates. 

The documentation of this module can be found [here](https://github.com/astrolabsoftware/fink-science/tree/master/fink_science/asteroids).

Two tags are added to the alerts by this module. One of this tag are 'Solar System MPC'. These alerts can be observed with the fink science portal via the Solar System tab. One example of Solar System object can be found [here](https://fink-portal.org/ZTF21aakkltu). 

The FINK Science portal provide many informations for the SSO alerts by clinking on the Solar System panel. 

![](https://github.com/FusRoman/FINK-Asteroids-Tracker/blob/main/data/WIKI_IMAGE/sso_fink_main_pages.png)

## FAT purpose 
The other tag output by the asteroid science module in Fink is 'Solar System Candidates'. It is a set of alerts that behave like solar system object but not detected by the cross-match with the MPC database. All of these alerts belonging to this set can be potential new solar system object or something else. The goal of FAT is the detection of new trajectories in this set of Solar System Candidates alerts. At the end, we expect to have a set of trajectories form of Solar System Candidates and a set of alone observations. This set of alone observations will be useful for the research of other transient objects. 

To know how Fink give the Solar System Candidates tag, we can refer to the asteroid science module documentation.

## Idea behind FAT
Knowing the set of known solar system object, we wanted to create a method that allow us to track the new asteroids over time via the alert stream of ZTF. To do that, we have explored the dynamics of the known solar system object in terms of sky velocity and magnitude evolution.
All the exploration work have been done in a jupyter notebook that compile all our observations and conclusions.

The values seen in the cumulative distributions in the notebook will be used to set the parameters of the linkage algorithm.

This notebook can be found [here](https://github.com/FusRoman/Asteroids_and_Associations/blob/main/asteroid_study/SolarSystemObjectDatabaseExploration.ipynb)