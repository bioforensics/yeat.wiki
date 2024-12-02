### Running PacBio Hifi and Nanopore-Reads Tests For Developers

Before running the test suite, download the test data by calling the following make commands.

```
make hifidata
make nanodata
make metadata
```

Users can then execute various make commands to test the code before making a commit.

```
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

```
style:       check code style vs Black
format:      autoformat Python code
hooks:       deploy git pre-commit hooks for development
```