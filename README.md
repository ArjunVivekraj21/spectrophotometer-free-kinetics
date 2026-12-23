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

## Confirmation  

Before testing the CV and NaOH reaction, the pipeline was confirmed using non-reacting samples under various conditions to confirm that the pipeline correctly detects no color change when none is present. This would be indicated if the graphs were not decreasing from a certain value exponentially. 

The following image shows the experimental setup used for confirmation testing, consisting of a colored sample as the vial and a colored reference patch positioned beside it. In this case a part of a pink Styrofoam with a small container with a red lid. 

![Experimental Setup](images/confirmation/Frame.png)

Some of the tests done included: 

- Different colored samples (blue, green, purple)
- Consistent lighting conditions
- Random flashing lights
- Gradual lighting changes from dark to bright
- Different lighting changes every 30 seconds

The following results show three representative confirmation tests: 

### Two Pink Styrofoam - Consistent Lighting 

Both the vial and reference were pink styrofoam pieces under consistent lighting. The normalized saturation remained stable around 0.93-0.96 with no downward trend, confirming no reaction was detected

![Two Pink Styrofoam](images/confirmation/TPstyro.png)

### Blue Sample - Consistent Lighting 

A blue colored sample was tested to confirm the pipeline works across different colors. The normalized saturation remained stable around 1.13 with no downward trend

![Blue Validation](images/confirmation/Blue.png)

### Different Lighting Changes Every 30 Seconds 

Lighting was changed every 30 seconds to simulate varying conditions during flight. Dramatic lighting changes caused spikes in raw vial saturation, which was due to iPad camera adjusting, the saturation stabilized after each transition. 

**Note:** Saturation drops to zero under extremely dark conditions. A minimum threshold filter is implemented in the pipeline to automatically discard frames captured under extremely dark conditions. This filter was intentionally disabled during confirmation testing to demonstrate the pipeline's behavior under extreme low light. 

![Different Lighting Changes](images/confirmation/DLChanges.png)

## Experimental Trials 

### Experimental Setup 

All experiments were conducted on the ground under room temperature conditions, around 22-23°C in the ballooning lab. The pipeline has not yet been tested with in-flight data, which is a possible next step. 

Two solvent conditions were tested with three replicates each: 

**Water Condition (3 replicates):** 
0.41 mL of CV (2.45 × 10⁻⁴ M), 5.0 mL of NaOH (0.1 M), and 4.59 mL of distilled water for a total volume of 10 mL, giving an effective NaOH concentration of 0.05 M. 

**IPA Condition (3 replicates):**
0.41 mL of CV (2.45 × 10⁻⁴ M), 5.0 mL of NaOH (0.1 M), 2.50 mL of isopropyl alcohol (91%), 2.09 mL of distilled water for a total volume of 10 mL, giving an effective NaOH concentration of 0.05 M. 

The following frames show the progression of the CV + NaOH reaction from start to finish. The reaction vial is a cup containing the liquid mixture, with a red reference patch cut from a plastic cup used for color normalization.

| Initial | Middle | End |
|---------|--------|-----|
| ![Initial](images/trials/Initial.png) | ![Middle](images/trials/Middle.png) | ![End](images/trials/End.png) |

## Understanding the Graphs  

The pipeline fits the normalized saturation data to an exponential decay model of the form  S(t) = S∞ + (S₀ - S∞)e^(-kt), where k is the pseudo first-order rate constant. A higher k value indicates a faster reaction. The natural log plot (ln(S - S∞) vs time) linearizes the exponential decay - if the reaction follows first-order kinetics the ln plot should be linear with the slope = -k. The R² value of this linear fit indicates how well the data follows first-order kinetics, with values closer to 1.0 indicating a better fit.

The success of the pipeline was evaluated based on three criteria: 
1. **R² value** - how well the normalized saturation data fits an exponential decay model, where values closer to 1.0 indicated a better fit.
2. **Agreement with literature** - how closely k matches published values (Yu et al.)
3. **Repeatability** - how consistent k is across of the three replicates of each condition

## Results

| Condition | Mean k (s⁻¹) | Mean R² | Notes |
|-----------|--------------|---------|-------|
| Water | 0.00239 | 0.9954 | 12% above the value predicted from literature, 8 replicates |
| IPA | 0.00174 | 0.9544 | 27% lower than water, 5 replicates |

### Example: Water Trial 
![Water example](images/trials/C1NIPA.png)

### Example: IPA Trial 
![IPA example](images/trials/CUP1IPA.png)

The water trials fit the first-order model closely (mean R² = 0.9954), which suggest the pipeline can track this reaction without a spectrophotometer. The IPA trials gave a lower k and a lower mean R² (0.9544), with more noise and sudden spikes in the normalized saturation. The spikes had a smaller effect on the fitted curves than on the raw data, but their effect on k has not yet been measured. 

## Requirements 

- Python 3
- Jupyter Notebook 
- opencv-python 
- numpy 
- pandas
- matplotlib
- scipy 

## How to Run 

1. Download or clone this repository and install the libraries under Requirements
2. Open 'Color_Tracking.ipynb' in Jupyter Notebook on your own computer and upload the video on the same folder where the program is located at
3. In the first cell, set 'VIDEO_PATH' to your video file and run the cell 
4. In the preview window, click the top-left and bottom-right corners of a small area inside the liquid, the do the same on the reference patch. Press any key to close the window
5. In the second cell, set 'VIDEO_PATH' again and enter the coordinates as 'VIAL_ROI' and 'REF_ROI'. The order is (y_start, x_start, y_end, x_end), while clicks print as x, y
6. Set 'START_SKIP_SECONDS' to skip the mixing period, underneath the Graphs section set the subtitle, then run the cell 

## Known Limitations 

- The payload has not flown, so the pipeline has not been tested on in-flight data
- Trials were run only at room temperature 
- The vial and reference regions are fixed, so moving the camera or cup during a recording affects the results 
- Coordinates are selected and entered by hand 
- No outlier removal is applied, so sudden spikes are included in the curve fit 
- The reference patch often read at or near the maximum saturation (255), which limits how well it can correct for lighting changes 
- Videos not uploaded at a normal frame rate (30, 60, 90 etc), were not analyzed correctly

## Possible Future Work 

This project is no longer being worked on, but it could be extended in these ways 

- Validate the pipeline with in-flight data
- Run trials across a range of temperatures and light conditions
- Track the vial and reference patch automatically 
- Fill in the region coordinates directly from mouse clicks
- Remove outliers before fitting and compare the resulting k values
- Use a reference color that stays below maximum saturation, and lock camera exposure and white balance 

## Acknowledgements 

This pipeline was developed through the NASA Minnesota Space Grant Consortium stratospheric ballooning program. Thanks to Dr. Flaten for his support and the other members of the program.

## Reference 

Yu, Q., Florentino, M., Abplanalp, E., Liang, Y., Kremer, S., Choi, G., Park, C., Jung, H. J., Halada, G., Nitodas, S., Meng, Y., & Kim, T. (2022). Liquid-liquid phase reaction between crystal violet and sodium hydroxide: kinetic study and precipitate analysis. *Royal Society Open Science*, 9, 220494. https://doi.org/10.1098/rsos.220494

