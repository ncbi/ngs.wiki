Welcome to the **ngs** wiki!

_NGS_ is a new, domain-specific API for accessing reads, alignments and pileups produced from Next Generation Sequencing. The API itself is independent from any particular back-end implementation, and supports use of multiple back-ends simultaneously. It also provides a library for building new back-end "engines". The engine for accessing SRA data is contained within the sister repository **ncbi-vdb**.

The API is currently expressed in C++, Java and Python languages. The design makes it possible to maintain a high degree of similarity between the code in one language and code in another - especially between C++ and Java.

## NOTICE:
Our ngs engine within _ncbi-vdb_ is currently missing support for pileup. This will be addressed in the next release.

The current version of the NGS interface is 1.0.2. With version 1.1 we will have support for pileup. The code that implements pileup in the NCBI engine is complete and in test, and will be released within the upcoming days.