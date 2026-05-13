# Yi_et_al_2026

Python and matlab codes used for Yi et al. (2026)

### 1. Traveling wave analysis 

  - [ ] We adopted a traveling wave analysis method (Weakly Orthogonal Conjugate Contrast Analysis, WOCCA) developed in a paper entitled "Resolving whole-brain alpha traveling waves across brain states (https://pubmed.ncbi.nlm.nih.gov/41110655/)".
  - [ ] Original codes are available at https://github.com/HongLabTHU/WOCCA


### 2. Time-frequency analysis of broadband LFP
   
  - [ ] Morlet wavelet transform (the width of Gaussian as 6, frequency range from 4 Hz to 150 Hz) for individual vocal response, followed by averaging
  across vocal events.
  - [ ] Wavelet codes are modified from matlab EEG toolbox provided by Michael Khahana lab (https://memory.psych.upenn.edu/Software).


### 3. Extraction of LFPs from raw recording data
   
   - [ ]  Bandpass filter design: matlab function "butter" (e.g., [b,a]=butter(4,[4 8]/(1000/2),'bandpass');)
       - Broadband LFP (1-300 Hz)
       - Theta band (4-8 Hz)
       - High gamma band (50-100 Hz)

   - [ ]  Filtering: matlab function "filtfilt" (e.g., Data_filtered=filtfilt(b,a,Data))
   - [ ]  Baseline normalization: dividing activity by baseline activity
       Baseline period: 3-2.5s before vocal production

### 5. Vocal acoustic analysis
   
   custom-made matlab codes used for previous studies (e.g., Eliades and Tsunada, 2018)
   - [ ]  Detection of vocalizations based on crossings of a sound amplitude threshold
   - [ ]  Fine adjustment of vocal onset and offset times
   - [ ]  Classification of call types based on visual inspection of spectrograms
   - [ ]  Characterization of the acoustic properties and call structure of each vocalization, including fundamental frequency, call loudness, and duration. 
