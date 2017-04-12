Starting from Shifu 0.10.0, Shifu supports to computing correlation values in all feature pairs and from 0.11.0, correlation MapReduce job is optimized to be 2 hours for 3400 columns correlation computing.

# How to Enable Correlation Computing in Shifu

```bash
  shifu stats -correlation(c)
```

Please run correlation after 'shifu stats' running or you will get an alert. The final correlation results will be output to 'correlation.csv' as matrix format in current working dir.

 

