## automake

### adding and distributing documents

몇가지 이슈가 복잡하게 얽혀 있다. 문서파일을 패키징하고 배포하는 방법에 크게 2가지 방법이 있다.

* automake 기반으로 문서를 설치하려는 경우
* rpm spec 에서 문서파일을 지정하여 설치하려는 경우

이 가운데, 후자의 방법을 선택하도록 한다. rpm spec 파일을 이용해 설치하는 경우, 배포본이나 설치위치의 특성에 맞추어 설치를 제대로 하기 편리하다. automake 기반으로 문서를 설치하려는 경우, rpm spec 파일에서 명시하는 방법과 중복되어 파일을 두 번 설치하는 현상이 벌어진다.

#### automake 기반으로 문서를 설치하려는 경우

##### automake

```automake
# Here we defines `docdir' for automake 1.9.6.
# Automake 1.10 or later defines docdir by default.
docdir = ${datadir}/doc/${PACKAGE}
 
noinst_DATA = COPYING
dist_doc_DATA = COPYING
```

##### 에러가 발생하는 경우 - `Makefile.am:5: `dist_doc_DATA' is used but `docdir' is undefined`

```
$ ./buildconf
+ trap 'rm -f aclocal.m4 ; exit 0' 1 2 3 13 15
+ aclocal -I build
+ libtoolize --automake --force --copy
+ autoheader
+ automake --foreign --add-missing --copy --no-force --include-deps
Makefile.am:5: `dist_doc_DATA' is used but `docdir' is undefined
+ autoconf
+ exit 0
```

* see http://lists.gnu.org/archive/html/automake/2007-11/msg00128.html
  * add `docdir = ${datadir}/doc/${PACKAGE}` to Makefile.am.

#### rpm spec 에서 문서파일을 지정하려 설치하려는 경우

##### automake

```automake
noinst_DATA = COPYING
```

##### rpm spec

```SPEC
....
%files
%defattr(-,root,root)
%doc COPYING
%{_bindir}/makehash
%{_bindir}/searchhash
%{_bindir}/showhash
%{_bindir}/testhash
%{_includedir}/finger_time_hash.h
%{_libdir}/libhanlhash.a
%{_libdir}/libhanlhash.so
%{_libdir}/libhanlhash.la
....
```

#### binary package build

##### references

http://autotoolset.sourceforge.net/tutorial.html#Making-a-binary-distribution

http://www.gnu.org/software/automake/manual/html_node/DESTDIR.html
> ... the DESTDIR should be set to the __absolute name of a directory__ into which the installation will be diverted.
> Using `cat ../files.lst` instead of ‘.’ as argument for tar avoids entries for each subdirectory in the archive: we would not like tar to restore the modification time of /, /usr/, etc.

##### notes

* `${build}, ${host}, ${target}`
  * build - compile을 실행하는 시스템의 환경
  * host - compile된 프로그램이 실행될 시스템의 환경
  * target - cross-compile을 지원하는 compiler를 빌드할 때, 이 compiler가 만들어 낼 바이너리 프로그램의 실행 환경
  * 따라서 일반적으로 생성되는 바이너리 패키지는 `${host}`로 구분하는 것이 적확한 것이다.  
  see http://www.gnu.org/software/automake/manual/html_node/Cross_002dCompilation.html .
* `tar -C ...`
  * <del>앞에 링크한 레퍼런스의 문서( http://autotoolset.sourceforge.net/tutorial.html#Making-a-binary-distribution )에서 tar 명령을 사용하는데 오류가 있다. </del>
  * <del>`tar -C ... -cvf blah.tar` 라고 된 부분에서 마지막에 현재디렉토리를 가리키는 . 를 추가해야 한다. </del>
  * `tar -C ...` 를 사용할 때, tar로 묶을 디렉토리를 . 로 지정하는 것보다, 개별 파일의 이름을 나열하는 것이 좋다.  
    ```
tar -C ... -cvf blah.tar `cat files.lst`
    ```

##### top_builddir 의 Makefile.am

아래 Makefile.am 을 참고하면 된다.

```automake
# Makefile.am for top_builddir
 
SUBDIRS = include src
 
noinst_DATA =
 
PACKAGE_FULL_NAME="${PACKAGE}-${VERSION}-${host}"
 
dist-bin :
    rm -rf ${PACKAGE_FULL_NAME}
    make DESTDIR=`pwd`/${PACKAGE_FULL_NAME} install
    cd ${PACKAGE_FULL_NAME} && find . -type f -print > ../files.lst
    tar -C ${PACKAGE_FULL_NAME} -zcvf ${PACKAGE_FULL_NAME}.tar.gz `cat files.lst`
```
