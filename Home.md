# GTFock: A Distributed Framework for Fock Matrix Construction

Fock matrix construction is an essential kernel in many quantum chemistry calculations, including the Hartree-Fock (HF) and Density Functional Theory (DFT) methods. GTFock uses a new scalable parallel algorithm for distributed Fock matrix construction, which significantly reduces communication and has better load balance than other current codes. GTFock has been tested using 8100 nodes of the Tianhe-2 supercomputer (utilizing 2 Xeon and 3 Intel Xeon Phi processors per node).

## Features of the software
* Provides a generalized interface for constructing Fock matrices that can be easily used to build customized quantum chemistry codes.
* Can compute multiple Fock matrices at the same time.
* Allows nonsymmetric density matrices for special applications.
* Includes a sample HF-SCF code.

## References

E. Chow, X. Liu, S. Misra, M. Dukhan, M. Smelyanskiy, J. R. Hammond, Y. Du, X.-K. Liao, and P. Dubey, Scaling Up Hartree-Fock Calculations on Tianhe-2, _International Journal of High Performance Computing Applications_, 30, 85-102 (2016). DOI: 10.1177/1094342015592960

E. Chow, X. Liu, M. Smelyanskiy, and J. R. Hammond, Parallel Scalability of Hartree-Fock Calculations, _The Journal of Chemical Physics_, 142, 104103 (2015). DOI: 10.1063/1.4913961 

X. Liu, A. Patel, and E. Chow, A New Scalable Parallel Algorithm for Fock Matrix Construction, _28th IEEE International Parallel and Distributed Processing Symposium_ (IPDPS), Phoenix, AZ, May 19-23, 2014, pp. 902-914. (Best Paper Award in Applications Track)

## Acknowlegements

Funding for GTFock has been provided by NSF and Intel.
