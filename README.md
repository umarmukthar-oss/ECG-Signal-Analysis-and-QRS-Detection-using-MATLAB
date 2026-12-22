# ECG Signal Analysis and QRS Detection using MATLAB
# AIM:

To analyze an ECG signal and detect QRS complexes using MATLAB.

# THEORY:

Electrocardiography (ECG) is a diagnostic technique used to measure the electrical activity of the heart. The ECG signal is generated due to the depolarization and repolarization of cardiac muscle cells during each heartbeat.
A typical ECG waveform consists of several components:

•	P wave – atrial depolarization

•	QRS complex – ventricular depolarization

•	T wave – ventricular repolarization

Among these components, the QRS complex has the highest amplitude and is the most significant feature used for detecting heart rate and cardiac abnormalities.
ECG signals are often affected by noise such as:

•	baseline wander

•	muscle noise

•	power-line interference (50 Hz)

Signal processing techniques are used to filter noise and extract useful features from ECG signals. One important technique is QRS detection, which identifies the location of ventricular depolarization peaks.
MATLAB provides functions such as findpeaks() that help detect QRS complexes automatically. Detecting QRS peaks allows biomedical engineers and doctors to calculate heart rate and identify arrhythmias.

# ALGORITHM :
1.	Load ECG signal data.
2.	Define the sampling frequency.
3.	Plot the ECG signal waveform.
4.	Apply a threshold-based method to detect QRS peaks.
5.	Mark the detected peaks on the ECG signal.
6.	Display the result.

# MATLAB CODE :
<img width="720" height="1280" alt="aa3da185-d398-4e69-ab63-31df99f09822" src="https://github.com/user-attachments/assets/cb4cd0c5-dee1-4c68-a5d2-ace7ab136905" />
<img width="720" height="1280" alt="74c2c2c3-e9dd-4f73-af02-45f52b3a9725" src="https://github.com/user-attachments/assets/49fc6be2-6140-4002-94d7-2fd537d8802a" />

# OUTPUT GRAPH :
<img width="720" height="1280" alt="4738cd43-b187-4119-a533-047b1a4ac70e" src="https://github.com/user-attachments/assets/4ab17a66-1de3-4e3d-97f5-79458864bbc2" />
<img width="720" height="1280" alt="bef01271-274c-4852-bc23-32d5782343d8" src="https://github.com/user-attachments/assets/aa64e588-4861-441b-a312-fda23e08ca67" />

# RESULT :
The ECG signal was analyzed and QRS complexes were successfully detected using MATLAB.

