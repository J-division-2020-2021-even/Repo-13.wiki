# . Mass of components
|**Sl.No**|**Component names**|**Mass in grams**|
|---------|-------------------|-----------------|
|1|DC motor|300|
|2|relay|40|
|3|Arduino|40|
|4|battery|800|
|5|metal rods|400|
|6|sketch pens|30|
|7|servo motors|20|
|8|other loads|150|

# Motor sizing
### . F=Fa+mg(sinQ + UcosQ) where U=0.4
### . T=FD/2n where n=0.9

# After calculation we need one dc motor of 15 Rpm
### . F=mg
### . T=Fr1.5

# After calculation we need two dc motor of 10 Rpm
### . F=uw
### . T=FrFOS

## stall torque  operating voltage  stall current
### 1.2 kg-cm    3-7.2 v             650mA

# Battery Sizing
|**components**|**stall current(mA)**|**voltage(V)**|
|--------------|-----------------|-----------|
|Dc motor|900|12|
|Servo motor|650|5|
|Ir sensor|40|5|
|Arduino|100|5-12|
|Relay module|160|5|


## Total current required by the components of 12v is 2.91A/h
## Total current required by the components of 15v is 3.42A/h