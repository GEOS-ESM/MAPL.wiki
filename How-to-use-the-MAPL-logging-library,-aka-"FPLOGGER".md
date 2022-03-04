# Introduction
MAPL now includes an logging library known as "FPLOGGER". The library is similar in spirit to the python logger. The logging specification are described by a Yaml file that if using a MAPL applicaiton application such the GEOSgcm.x, GEOSldas.x etc... that uses the MAPL_Cap, the logging file can be passed to the application via the command line argument `--logging_config`.
# Lock Description

# Formatter Description

# Handler Description

# Example with ExtData

```
   CAP.EXTDATA:
       handlers: [mpi_shared]
       level: WARNING
       root_level: DEBUG
```
