The status of common-lisp-jupyter on various Lisp implementations is listed in the table below. If there is no entry under an OS for that implementation the status is currently unknown.

| Implementation |  Linux  |  MacOS  | Windows | Notes                                                 |
|----------------|:-------:|:-------:|:-------:|-------------------------------------------------------|
| [ABCL][]       | &check; |         |         |                                                       |
| [ACL][]        |         |         |         |                                                       |
| [CCL][]        | &check; | &check; | &check; |                                                       |
| [CLASP][]      | &check; | &check; |         |                                                       |
| [CLISP][]      | &check; |         |         | See CLISP notes                                       |
| [CMUCL][]      | &check; | &cross; |         | MacOS requires 32bit ZeroMQ which is not in homebrew  |
| [ECL][]        | &check; |         |         |                                                       |
| [LispWorks][]  |         |         |         |                                                       |
| [MKCL][]       |         |         |         |                                                       |
| [SBCL][]       | &check; | &check; | &check; |                                                       |

## CLISP Notes

CLISP support requires a recent version from [CLISP repo][] compiled with thread support. On Arch Linux
the following package [CLISP aur][] will work. The binary path to the clip executable also needs to 
specified during installation:

```common-lisp
(ql:quickload :common-lisp-jupyter)
(cl-jupyter:install :bin-path "/usr/bin/clisp" :use-implementation t)
```

## CMUCL Notes

Some recent versions of CMUCL appear to be broken because of an inability to load ironclad.

## ABCL Notes

Widgets do not currently work in ABCL due to MOP issues.

[bordeaux-threads]: https://github.com/sionescu/bordeaux-threads
[CLISP repo]: https://gitlab.com/gnu-clisp/clisp
[CLISP aur]: https://aur.archlinux.org/packages/clisp-git/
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