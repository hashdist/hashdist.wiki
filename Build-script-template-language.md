```yaml
expr: machine == 'lonestar'
condition:
  expr: mkl and toolchain == 'intel'
  stages:
    - name: apply-mkl-patch
      after: patch-site
      before: configure
      bash: |
        patch -p1 < numpy-with-mkl.patch
    - name: foo
      before: fetch-mkl-var
      bash: |
        MKL=$(pkgconfig --cflags mkl)
```