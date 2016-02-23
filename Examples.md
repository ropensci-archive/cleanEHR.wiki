## SOFA Score
* Specify items concerned by SOFA
```R
items.sofa <- c("PaO2/FiO2 ratio", "Platelets", "Bilirubin", 
                "GCS - total", "Creatinine")
```
* Specify values, refernce ranges, functions and so on 
```R
range <- list("PaO2/FiO2 ratio" = c(0, 100, 200, 300, 400),#mmHg
              "Platelets"       = c(0, 20, 50, 100, 150), #x10^3/mm^3
              #TODO: dummy upper limit should be improved.
              "Bilirubin"       = c(20, 33, 102, 204, 10000000),# umol/l
              "GCS - total"     = c(0, 6, 10, 13, 14), # N/A
              "Creatinine"      = c(0, 110, 171, 300, 440)) #umol/l

score.ref <- list("PaO2/FiO2 ratio" = seq(4, 1), 
                  "Platelets"       = seq(4, 1), 
                  "Bilirubin"       = seq(1, 4), 
                  "GCS - total"     = seq(4, 1),
                  "Creatinine"      = seq(1, 4))

fun.list <- list("PaO2/FiO2 ratio" =  sofaMin,
                 "Platelets"       =  sofaMin,
                 "Bilirubin"       =  sofaMax,
                 "GCS - total"     =  sofaMin,
                 "Creatinine"      =  sofaMax)
```
* compute SOFA
```R
sofa.score <- computeScore(ccd, items.sofa.code, 
                           range, score.ref, fun.list, 
                           check.items.code)
```
![](https://github.com/UCL-HIC/data-play/blob/master/tests/plots/sofa_vs_mortality.png)
