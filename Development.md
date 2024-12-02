Before running the test suite, download the necessary test data by executing the following make commands:

```
make hifidata
make nanodata
make metadata
```

Once the test data is downloaded, users can run various `make` commands to execute tests based on their changes:

```
#===== development tasks =====#
test:        run only short-running automated tests
testlong:    run only long-running automated tests
testillumina:run only Illumina short-read automated tests
testhifi:    run only PacBio HiFi-read automated tests
testnano:    run only Oxford Nanopore-read automated tests
testhybrid:  run only Hybrid automated tests
testbandage: run only Bandage required automated tests
testlinux:   run only Linux required automated tests
testgrid:    run only grid required automated tests
testall:     run all tests but Bandage, Linux, and grid required tests
```

Before pushing any changes, users can automatically format their code using Python's code formatter, **Black**:

```
#===== development tasks =====#
style:       check code style vs Black
format:      autoformat Python code
hooks:       deploy git pre-commit hooks for development
```