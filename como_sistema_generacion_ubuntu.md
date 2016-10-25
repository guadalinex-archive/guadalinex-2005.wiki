Como preparar el sistema de generación de ubuntu
================================================

Es recomendable hacer esta instalación sobre hoary.

1.  apt-get install bazaar build-essential libapt-pkg-dev python2.4-dev

2.  baz register-archive <a href="http://people.ubuntu.com/~cjwatson/archives/colin.watson@canonical.com--2005" class="uri" class="urlextern" title="http://people.ubuntu.com/~cjwatson/archives/colin.watson@canonical.com--2005">http://people.ubuntu.com/~cjwatson/archives/colin.watson@canonical.com--2005</a>

3.  baz get colin.watson at canonical.com–2005/cdimage–mainline–0 cdimage

4.  cd cdimage

5.  baz build-config configs/devel

6.  make -C britney/update\_out


