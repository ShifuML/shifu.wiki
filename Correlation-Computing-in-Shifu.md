Starting from Shifu 0.10.0, Shifu supports to computing correlation values in all feature pairs and from 0.11.0, correlation MapReduce job is optimized to be 2 hours for 3400 columns correlation computing.

# How to Enable Correlation Computing in Shifu

```bash
  shifu stats -correlation(c)
```

Please run correlation after 'shifu stats' running or you will get an alert. 

# Where is Correlation Output and Which Format?

Correlation values are dumped in correlation.csv in current working dir. The format is:

```csv
  column_index,,0,1,2,3,4,5
  ,column_name,x,a,b,c,d,e
  1,a,0.1,0.2,0.3,0.4,0.5
  ...
```
 

