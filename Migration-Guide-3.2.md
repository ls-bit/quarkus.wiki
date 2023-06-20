## Native executables and .so files

If you are using an extension that is relying on .so files (such as the AWT extension), you need to add them to your native container similarly to:

```
...
# Copy of the .so files to the container
COPY --chown=1001:root target/*.so /work/
COPY --chown=1001:root target/*-runner /work/application
...
```