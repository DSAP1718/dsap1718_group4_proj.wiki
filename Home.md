<h1 align="center">
  <br>
  <a href="https://github.com/DSAP1718/dsap1718_group4_proj"><img src="./img/sample.jpg"/></a>
  <br>
  <br>
  SPEECH ANALYSIS
  <br>
</h1>

<h4 align="center">by Generating Mel Frequency Cepstrum Coefficients</h4>

<p align="center">
<a href="">Reynald Alolor</a> · <a href="">Jan Andrew Camero</a> · <a href="">Jairus Roben Catacutan</a> · <a href="">John Edwin Ibe</a> 
<br>
<a href="https://github.com/redperiabras">Redentor Periabras</a> · <a href="">Clint Lennard Santos</a> · <a href="">Shekiera Ann Soria</a>
</p>

_**Abstract**_
<p align="center">
This project describes an approach of speech analysis by implementing the Mel-Scale Frequency Cepstral Coefficients (MFCC) given a speech signal of spoken words as an input. The tool will be designed to observe the collective use of different disciplines under Signal Processing such as Windowing, Frameshift, FFT, and DCT.
</p>

## Overview
<p>In signal processing, the mel-frequency cepstrum (MFC) is a representation of the short-term power spectrum of a sound. This feature extraction method that was first mentioned by Bridle and Brown in 1974 and is based on experiments of the human misconception of words.</p>
<p>The ideal objective of implementing MFCC is to extract a feature vector containing all information about the linguistic message, in this case, the MFCC is expected to mimic some parts of the human speech production and speech perception. Moreover, the MFCC mimics the logarithmic perception of loudness and pitch of human auditory system and tries to eliminate speaker dependent characteristics by excluding the fundamental frequency and their harmonics. </p>

## How to Use

1.) Type in _**SpeechAnalysis(x)**_ in Matlab, having "x" as the desired length of record in seconds.
![0_0](./img/0_0.PNG)
<br>
<br>
2.) Once the recording is done, wait for the Excel file to be initialized. The tool is ready once the "START" button appears.
![1_0](./img/1_0.PNG)
<br>
<br>
3.) In the _**"Windowing"**_ sheet, two buttons are present:
- START button will simulate the Windowing function, in which it will frame the signal into 25ms frames.
- NEXT button will direct the simulation to "Fourier Transform" sheet.

![2_2](./img/2_2.PNG)
<br>
<br>
4.) _**"Fourier Transform"**_ sheet will calculate the Discrete Fourier Transform (DFT) of the signal per frame:
- START button will perform Fast Fourier Transform for each frame. Complex values will be generated once done.
- NEXT button will direct the simulation to "Power Spectrum" sheet.

![3_2](./img/3_2.PNG)
<br>
<br>
5.) At this point, the _**"Power Spectrum"**_ sheet will be displaying the Periodogram estimate per DFT.
- START button will calculate the Periodogram of each DFT in each cell by using the amplitude spectrum of the DFT.
- NEXT button will direct the simulation to "Mel Filterbank" sheet.

![4_2](./img/4_2.PNG)
<br>
<br>
6.) In the _**"Mel Filterbank"**_ sheet, there will be three (3) set of values that will be generated:
- START button will display the three (3) Filterbanks.
- "Hz" column contains the Filterbank frequencies measured in Hertz
- "Mel" column contains the Filterbank frequencies converted into Mel
- "FFT Bin" column contains Filterbank frequencies that are rounded to the nearest FFT bin.
- NEXT button will direct the simulation to "Filterbank Energy" sheet.

![5_2](./img/5_2.PNG)
<br>
<br>
7.) For the last sheet, the _**"Filterbank Energy"**_ sheet will display the generated 26 MFCC.
- START button will display the transformation of the Filterbank Energy from raw form to Mel-Frequency Cepstral Coefficient.
- "Filterbank Energy 'FE'" column contains the Filterbank Energy in raw form.
- "Log of FE" column contains the Logarithm of every Energy.
- "MFCC" column contains the Discrete Cosine Transform of the Logarithm of the raw Energy, which represents the **26 MFCC result**.


![6_2](./img/6_2.PNG)
