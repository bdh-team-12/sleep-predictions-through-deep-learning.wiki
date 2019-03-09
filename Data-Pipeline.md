### Preprocessing

*Input*:
- Raw polysomnography (PSG) data in EDF files.
- Sleep stage annotations stored in XML files.

*Output*:
- Spectral density representations of PSG over 30-second time windows, annotated with dominant sleep stage in each window.

*Stages*:
1. Read raw EDF files from SHHS database and convert to MNE EDF objects.
2. Read annotation XML files from SHHS database and convert to MNE annotation objects.
3. Mark EDF objects with annotation objects.
4. Convert raw EDF signals to spectral density representations over 30-second windows, using the [multitaper method](https://en.wikipedia.org/wiki/Multitaper).

### Sleep Stage Annotation Training
TODO

### Patient Clustering
TODO

### Cardiovascular Disease Prediction Training
TODO
