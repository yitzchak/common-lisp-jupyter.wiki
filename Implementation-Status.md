The status of common-lisp-jupyter on various Lisp implementations is listed in the table below. If there is no entry under an OS for that implementation the status is currently unknown.

| Implementation |  Linux  |  MacOS  | Windows | Notes                                                 |
|----------------|:-------:|:-------:|:-------:|-------------------------------------------------------|
| [ABCL][]       | &check; |         |         |                                                       |
| [ACL][]        |         |         |         |                                                       |
| [CCL][]        | &check; | &check; | &check; |                                                       |
| [CLASP][]      | &check; |         |         | See package notes below                               |
| [CLISP][]      |         |         |         |                                                       |
| [CMUCL][]      | &check; | &cross; |         | MacOS requires 32bit ZeroMQ which is not in homebrew  |
| [ECL][]        | &check; |         |         |                                                       |
| [LispWorks][]  |         |         |         |                                                       |
| [MKCL][]       |         |         |         |                                                       |
| [SBCL][]       | &check; | &check; | &check; |                                                       |

## CLASP notes

CLASP support in bordeaux-threads is not currently in Quicklisp. Therefore a copy of [bordeaux-threads][] should be put into Quicklisp's `local-projects`. Also, in order to allow usage of the iterate package the following lines need to be put into `.clasprc`

```common-lisp
(setq eclector.readtable:*readtable* cl:*readtable*)

(defmethod eclector.readtable:syntax-type  ((readtable cl:readtable) char)
  (core:syntax-type readtable char))

(defmethod eclector.readtable:get-macro-character ((readtable cl:readtable) char)
  (cl:get-macro-character char readtable))
```

[bordeaux-threads]: https://github.com/sionescu/bordeaux-threads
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