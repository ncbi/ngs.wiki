Welcome to the **ngs** wiki!

_NGS_ is a new, domain-specific API for accessing reads, alignments and pileups produced from Next Generation Sequencing. The API itself is independent from any particular back-end implementation, and supports use of multiple back-ends simultaneously. It also provides a library for building new back-end "engines". The engine for accessing SRA data is contained within the sister repository **ncbi-vdb**.

The API is currently expressed in C++, Java and Python languages. The design makes it possible to maintain a high degree of similarity between the code in one language and code in another - especially between C++ and Java.

## NOTICE:
Our ngs engine within _ncbi-vdb_ is currently missing support for pileup. This will be addressed shortly.

This is the first release to use an install target in the makefiles. It was not provided previously because the majority of our users never had the admin privileges required to actually perform an installation. We will probably be modifying the scripts involved, so please bear with us as we make this adjustment.

Similarly, we are now running a traditional-style configure script. In the past our build did not require much along the lines of configuration, but we will be shifting more of the work from the make pass to the configure pass during the coming days and perhaps weeks.
