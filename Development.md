Before running the test suite, download the necessary test data by executing the following make commands:

```
make hifidata
make nanodata
make metadata
```

Once the test data is downloaded, users can run various `make` commands to execute tests based on their changes:

```
#===== development tasks =====#
test:         Run short-running automated tests
testlong:     Run long-running automated tests
testillumina: Run Illumina short-read automated tests
testhifi:     Run PacBio HiFi-read automated tests
testnano:     Run Oxford Nanopore-read automated tests
testhybrid:   Run hybrid automated tests
testbandage:  Run Bandage-specific automated tests
testlinux:    Run Linux-specific automated tests
testgrid:     Run grid-specific automated tests
testall:      Run all tests, excluding Bandage, Linux, and grid-specific tests
```

Before pushing any changes, users can automatically format their code using Python's code formatter, **Black**:

```
#===== development tasks =====#
style:        Check code style against Black
format:       Autoformat Python code
hooks:        Deploy Git pre-commit hooks for development
```