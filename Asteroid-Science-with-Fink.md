# Solar System Science with Fink

## What is the science provided by Fink for Solar System object ?
All night, Fink process the alert stream from the ZTF and execute science module on each individuals alerts of the stream. Many informations are added to each alerts in respect to the outputs of these sciences modules pipeline. One of this science module is able to produce a number of Solar System candidates. 

The documentation of this module can be found [here](https://github.com/astrolabsoftware/fink-science/tree/master/fink_science/asteroids).

Two tags are added to the alerts by this module. One of this tag are 'Solar System MPC'. These alerts can be observed with the fink science portal via the Solar System tab. One example of Solar System object can be found [here](https://fink-portal.org/ZTF21aakkltu). 

You are invited to click on the Solar System panel to observed the light curve and the sky trajectories of this object. The sky trajectories of this object is expressed in the equatorial coordinates system and can produced some weird trajectories due to the object orbit around the sun, the earth rotation and others interactions in the solar system. These solar system objects visible in the science portal are already known object. These alerts have been cross-matched with the [Minor Planet Center](https://www.minorplanetcenter.net/iau/mpc.html) by ZTF. Fink recover these alerts and plot it into the science portal.

## A&A purpose 
The other tag output by the asteroid science module in Fink is 'Solar System Candidates'. It is a set of alerts that behave like solar system object but not detected by the cross-match with the MPC database. All of these alerts belonging to this set can be potential new solar system object or something else. The goal of A&A is the detection of new trajectories in the set of Solar System Candidates alerts.

To know how Fink give the Solar System Candidates tag, we can refer to the asteroid science module documentation.

## Idea behind A&A
Knowing the set of known solar system object, we wanted to create a method that allow us to track the new asteroids over time via the alert stream of ZTF. To do that, we have explored the dynamics of the known solar system object in terms of sky velocity and magnitude evolution.
All the exploration work have been done in a jupyter notebook that compile all our observations and conclusions.

The values seen in the cumulative distributions in the notebook will be used to set the parameters of our linkage algorithm.

This notebook can be found [here](https://github.com/FusRoman/Asteroids_and_Associations/blob/main/asteroid_study/SolarSystemObjectDatabaseExploration.ipynb)