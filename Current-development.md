# Data structure
![Data Structure](https://docs.google.com/drawings/d/1VeTHNV7lOum0cUweJuDhB0acCozkUEgVadqvZPFCyj4/pub?w=960&amp;h=720)

`ccRecord`, `ccPatient` and `ccEpisode` are S4 class which hold the data from the XML file. The XML file will be first broken down into inidvidual episodes, which will be held by `ccEpisode`. Afterward, `ccEpisode` will be allocated to its corresponding patients (`ccPatients`). Likewise, at the end, we use `ccRecord` to wrap up all the `ccPatients`.

### How to get `ccRecord` from XML file?
```R
xmldata <- xmlLoad("../CriticalCare/anon_CC.xml")
ccd <- xml2Data(xmldata, quiet=FALSE)
ccd <- xml2Data(xmldata, c(5, 10), quiet=FALSE)# for testing : parse 5th and 10th patient


class(ccd)
[1] "ccRecord"
attr(,"package")
[1] "dataplay"


# check information
print(ccd)
Critial Care Record [ccRecord]: 2 patients.
```
* It takes around 5 hours to finish `xml2Data` for ~1800 patients.

### How to check the data from a `ccRecord`?
```R
ccd <- xml2Data(xmldata, seq(5), quiet=FALSE)

# get "NIHR_HIC_ICU_0142" from the 1st episode of the 2st patient
data <- ccd@patients[[2]]@episodes[[1]]@data[["NIHR_HIC_ICU_0142"]]
# alternatively 
data <- ccd@patients[["58014f10860311e4ae76005056b34847"]]@episode[["20140506"]]@data[["NIHR_HIC_ICU_0142"]]


# To know the information
# how many patients are there in the record?
ccd@npatient
[1] 5
```
### Information in the data structure
```R
# what are the patients ids contained in a record?
ccd@patient_id # ids are PAS number
[1] "58014f10860311e4ae76005056b34847" "5813e3a0860311e4ae76005056b34847"
[3] "582b8e56860311e4ae76005056b34847" "58410010860311e4ae76005056b34847"
[5] "5858a9ea860311e4ae76005056b34847"

# what are the episode ids of one patient?
ccd@patients[[1]]@episode_id
[1] 20140506 20140507
```

# Accessing the data
### Item name and NHIC code conversion
```R
select_data <- c("Heart rate", "PaO2/FiO2 ratio", "Sex", "Admission type", "Date of discharge from your hospital")
select_data_code <- as.vector(sapply(select_data, function(a) {getItemInfo(a)["NHIC_code"]}))

select_data_code
[1] "NIHR_HIC_ICU_0108" "NIHR_HIC_ICU_0913" "NIHR_HIC_ICU_0093"
[4] "NIHR_HIC_ICU_0398" "NIHR_HIC_ICU_0406"
```

### Retrieve data from an `ccEpisode`
```R
simple_table <- getEpisodeData(ep)
# selected data; table(time, NHIC_code, value)
simple_table <- getEpisodeData(ep, select_data_code)

# time table (time, item1, item2, item3 ...)
time_table <- getEpisodeTimeTable(ep, select_data_code)
```

### Retrieve data from a `ccRecord`
```R
cctable <- ccdata2Table(ccd, select_data_code, pseudo=TRUE, file="test")
```
# Adding new records
```R
# new episode
new_ep <- cEpisode()
new_ep <- new_ep + simple_table

new_record <- ccRecord()
new_record <- new_record + new_ep
```
# SOFA
[[Examples]]
