# Spectrophotometer-Free Reaction Kinetics Pipeline
A Python and OpenCV based computer vision pipeline for measuring the reaction kinetics of Crystal Violet and Sodium Hydroxide without the need for a spectrophotometer, developed for use in stratospheric balloon payloads where weight and remote operation make traditional instrumentation impractical.
## Background and Motivation 
In stratospheric ballooning, a weather balloon carrying scientific payloads is launched to the stratosphere. The benefit of this is because of the low cost and to access similar data as one would in space. Payloads have strict weight limits and operate unattended during flight, making traditional laboratory instruments like spectrophotometers impractical due to their size, weight, and need for active control. 

This project investigates the reaction kinetics of Crystal Violet (CV) and Sodium Hydroxide (NaOH), a well studied pseudo first-order reaction commonly used to demonstrate reaction kinetics in chemistry classrooms. The payload was designed to study how temperature and visible light, both of which vary throughout a stratospheric flight, affect the rate of this reaction. Rather than measuring absorbance at a specific wavelength like a traditional spectrophotometer, this pipeline uses computer vision (the OpenCV library) to track the color change of the CV + NaOH reaction over time through HSV saturation analysis.

A colored reference patch normalization system was implemented to correct for lighting variation during flight, dividing vial saturation by reference saturation frame by frame to produce accurate kinetic curves.

**Note**: The payload has not yet flown. The pipeline was developed and validated using ground-based laboratory experiments to prepare for future stratospheric flight.

## How the Pipeline Works

The pipeline is contained in a single Jupyter notebook ('to be named') and consists of two main stages that run sequentially 

**Stage 1 - Frame Analysis**

Processes raw video footage to identify and track the coordinates of the reaction vial and colored reference patch frame by frame using OpenCV

**Stage 2 - Saturation Analysis**

Uses the identified coordinates to extract HSV saturation values from each frame, normalizes them using the reference patch to correct for lightning variation, and fits the result to an exponential decay model to extract the pseudo first-order rate constant k. 

##Validation 

Before testing the CV + NaOH reaction, the pipeline was validated through many experiment
