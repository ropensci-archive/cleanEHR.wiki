### NHIC ID
Variables of each patient have one unique label, which is the `NHICcode`. It usually looks like "NIHR_HIC_ICU_0xxx". In general, there are two types of variables,
* time-denpent: e.g. heart rate measured by every 2 hours. So we have to store the measurement time along side with the reading value `NHICdtCode`. Each `NHICdtCode` has a unique corresponding `NHICCcode`. 
* non-time-dependent: e.g. name, age, sex

`NHICmetaCode`


