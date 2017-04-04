To run RTT, you have to supply a file with battery execution configuration. This configuration modifies the way in which the tests contained in the chosen battery will be executed. 

**Disclaimer**: The descriptions may contain certain RTT specific terms. To avoid confusion, you can read their explanations [here](#).

## Predefined configurations
The repository contains few predefined configuration files that can be used for RTT execution without further changes. Here is description of the configurations. 

Name of the file tells you how much data (at minumum) you should use with given configuration. E.g. it's okay to analyze two megabytes of data with file **1MB.json** but it is not okay to use configuration in file **10MB.json** and so on.

#### configuration_files/default-8GB.json
This configuration needs at least 8 388 608 000 (8 000 * 1 024 * 1 024) bytes of data. It is intended to run all batteries (except for TestU01 Big Crush, which consumes too much data) in their default settings. Therefore all tests in the batteries will be executed (almost) as if you provided the data directly into the battery (not through RTT). Execution time should not exceed one hour.

**Individual battery notes:**

* **NIST STS** All 15 variants of all tests will be executed. We consider testing 1 000 of 1 000 000 bit long sequences as default.
* **DIEHARDER** All 76 variants of all tests will be executed. Test RGB Lagged Sum from DIEHARDER is by default executed in 33 variants (with -n [0..32]). The -n setting affects the amount data the test will process. Starting from -n 20, this would be too much for 8GB, therefore variants with -n [20..32] have accordingly limited repetitions of the test.
* **TestU01 Small Crush** All 10 variants of all tests will be executed.
* **TestU01 Crush** All 96 variants of all tests will be executed.
* **TestU01 Big Crush** No tests will be executed.
* **TestU01 Rabbit, Alphabit, Block Alphabit** Batteries are set so that they will not process more than 8 388 608 000 bytes of data. All 26, 9, 54 variants of all tests (respectively) will be executed.
    
#### configuration_files/based-on-data-length/1MB.json
Configuration with focus on processing as little data as posible. Will not process more than 1MB of data (1 000 000 bytes). The run will finish very quickly (seconds).

**Individual battery notes:**

* **DIEHARDER** Only 14 variants of tests will be executed. Repetitions of these variants will be largely reduced.
* **NIST STS, TestU01 (Small, Big) Crush** No tests will be executed.
* **TestU01 Rabbit, Alphabit, Block Alphabit** Batteries are set so that they will not process more than 1 000 000 bytes of data. All 26, 9, 54 variants of all tests (respectively) will be executed.

#### configuration_files/based-on-data-length/10MB.json
This configuration will process 10MB (10 000 000 bytes) of data at most and will finish in seconds.

**Individual battery notes:**

* **NIST STS** All 15 variants of all tests will be executed. Each test will process 80 streams, each 1 000 000 bits long.
* **DIEHARDER** 39 variants of the tests will be executed. Repetitions are reduced.
* **TestU01 (Small, Big) Crush** No tests will be executed.
* **TestU01 Rabbit, Alphabit, Block Alphabit** Batteries are set so that they will not process more than 10 000 000 bytes of data. All 26, 9, 54 variants of all tests (respectively) will be executed.

#### configuration_files/based-on-data-length/50MB.json
This configuration will process 50MB (50 000 000) of data at most and will finish in few minutes.

**Individual battery notes:**

* **NIST STS** All 15 variants of all tests will be executed. Each test will process 400 streams, each 1 000 000 bits long.
* **DIEHARDER** 44 variants of the tests will be executed. Repetitions are reduced.
* **TestU01 Small Crush** 6 variants of the tests will be executed.
* **TestU01 (Big) Crush** No tests will be executed.
* **TestU01 Rabbit, Alphabit, Block Alphabit** Batteries are set so that they will not process more than 50 000 000 bytes of data. All 26, 9, 54 variants of all tests (respectively) will be executed.

#### configuration_files/based-on-data-length/75MB.json**  
This configuration will process 75MB (75 000 000) of data at most and will finish in few minutes.

**Individual battery notes:**

* **NIST STS** All 15 variants of all tests will be executed. Each test will process 400 streams, each 1 000 000 bits long.
* **DIEHARDER** 44 variants of the tests will be executed. Repetitions are reduced.
* **TestU01 Small Crush** 6 variants of the tests will be executed.
* **TestU01 (Big) Crush** No tests will be executed.
* **TestU01 Rabbit, Alphabit, Block Alphabit** Batteries are set so that they will not process more than 75 000 000 bytes of data. All 26, 9, 54 variants of all tests (respectively) will be executed.
    
#### configuration_files/based-on-data-length/100MB.json**  
This configuration will process 100MB (100 000 000) of data at most and will finish in about 10 minutes. More serious biases can be discovered even in this configuration.

**Individual battery notes:**

* **NIST STS** All 15 variants of all tests will be executed. Each test will process 800 streams, each 1 000 000 bits long.
* **DIEHARDER** 63 variants of the tests will be executed. Repetitions are reduced.
* **TestU01 Small Crush** 7 variants of the tests will be executed.
* **TestU01 (Big) Crush** No tests will be executed.
* **TestU01 Rabbit, Alphabit, Block Alphabit** Batteries are set so that they will not process more than 100 000 000 bytes of data. All 26, 9, 54 variants of all tests (respectively) will be executed.
    
#### configuration_files/based-on-data-length/250MB.json**  
This configuration will process 250MB (250 000 000) of data at most and will finish in about 20 minutes. More serious biases can be discovered in this configuration.

**Individual battery notes:**

* **NIST STS** All 15 variants of all tests will be executed. Each test will process 2 000 streams, each 1 000 000 bits long.
* **DIEHARDER** 73 variants of the tests will be executed. Repetitions are reduced.
* **TestU01 Small Crush** All 10 variants of all tests will be executed.
* **TestU01 (Big) Crush** No tests will be executed.
* **TestU01 Rabbit, Alphabit, Block Alphabit** Batteries are set so that they will not process more than 250 000 000 bytes of data. All 26, 9, 54 variants of all tests (respectively) will be executed.
    
#### configuration_files/based-on-data-length/500MB.json**  
This configuration will process 500MB (500 000 000) of data at most and will finish in about 30-40 minutes. Serious biases can be discovered in this configuration.

**Individual battery notes:**

* **NIST STS** All 15 variants of all tests will be executed. Each test will process 4 000 streams, each 1 000 000 bits long.
* **DIEHARDER** 75 variants of the tests will be executed. Repetitions are reduced slightly, some tests are already running on their default settings.
* **TestU01 Small Crush** All 10 variants of all tests will be executed.
* **TestU01 Crush** 24 variants of the tests will be executed.
* **TestU01 Big Crush** No tests will be executed.
* **TestU01 Rabbit, Alphabit, Block Alphabit** Batteries are set so that they will not process more than 500 000 000 bytes of data. All 26, 9, 54 variants of all tests (respectively) will be executed.
    
#### configuration_files/based-on-data-length/1000MB.json**  
This configuration will process 1 000MB (1 000 000 000) of data at most and will finish in about an hour (will vary between batteries). Very serious biases can be discovered in this configuration.

**Individual battery notes:**

* **NIST STS** All 15 variants of all tests will be executed. Each test will process 8 000 streams, each 1 000 000 bits long.
* **DIEHARDER** All 76 variants of all tests will be executed. Repetitions are reduced slightly, some tests are already running on their default settings.
* **TestU01 Small Crush** All 10 variants of all tests will be executed.
* **TestU01 Crush** 37 variants of the tests will be executed.
* **TestU01 Big Crush** No tests will be executed.
* **TestU01 Rabbit, Alphabit, Block Alphabit** Batteries are set so that they will not process more than 1 000 000 000 bytes of data. All 26, 9, 54 variants of all tests (respectively) will be executed.


## Configuration file structure
### General settings
### Battery specific settings
#### NIST STS
#### DIEHARDER
#### TestU01
