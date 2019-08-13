**Build with Bazel Remote Caching enabled**

compile.sh
```bash
bazel_build "src:bazel_nojdk${EXE_EXT}" \
  --host_javabase=@local_jdk//:jdk \
  --action_env=PATH \
  --host_platform=@bazel_tools//platforms:host_platform \
  --platforms=@bazel_tools//platforms:target_platform \
  --remote_http_cache=https://xxxx \
  --google_credentials=/home/debian/yyyy.json \
  || fail "Could not build Bazel"
```