The status of common-lisp-jupyter on various Lisp implementations is listed in the table below. If there is no entry under an OS for that implementation the status is currently unknown.

| Implementation |  Linux  |  MacOS  | Windows | Notes                                                 |
|----------------|:-------:|:-------:|:-------:|-------------------------------------------------------|
| [ABCL][]       | &cross; | &cross; | &cross; | Loads but cl-containers use prevented by [ABCL bug][] |
| [ACL][]        |         |         |         |                                                       |
| [CCL][]        | &check; | &check; | &check; |                                                       |
| [CLASP][]      |         |         |         |                                                       |
| [CLISP][]      |         |         |         |                                                       |
| [CMUCL][]      | &check; | &cross; |         | MacOS requires 32bit ZeroMQ which is not in homebrew  |
| [ECL][]        | &check; |         |         |                                                       |
| [LispWorks][]  |         |         |         |                                                       |
| [MKCL][]       |         |         |         |                                                       |
| [SBCL][]       | &check; | &check; | &check; |                                                       |


[ABCL]:  https://abcl.org/
[ABCL bug]: https://github.com/gwkkwg/cl-containers/issues/5
[ACL]: https://franz.com/products/allegro-common-lisp/
[CCL]: https://ccl.clozure.com/
[CLASP]: https://github.com/clasp-developers/clasp/
[CLISP]: https://clisp.sourceforge.io/
[CMUCL]: https://common-lisp.net/project/cmucl/
[ECL]: https://common-lisp.net/project/ecl/
[LispWorks]: http://www.lispworks.com/products/lispworks.html
[MKCL]: https://github.com/jcbeaudoin/MKCL/
[SBCL]: http://www.sbcl.org/