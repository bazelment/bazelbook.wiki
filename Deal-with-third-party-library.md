Modern software has become so complicated that so it's often very necessary and even beneficial to use some existing libraries.

The traditonal approach is the actual building is left to the foreign building tools, and the generated artifacts are used as dependency. For example, we would download the openssl library from the upstream, apply some local patches, build the code with certain compilation setting, then the public headers and compliled libraries are put to certain location so they could be discovered.

However this approach has one big drawback: we couldn't treat the third party code uniformly as if they are our own code. If there is any bug discovered in the certain part library, we couldn't just jump into the code, perform a fix, and leverage bazel's dependency discovery and incremental build to test the changes against all the affected targets. Not to mention that one could easily switch between different C/C++ compilation mode to benefit from advanced settings like address sanitizer, thread sanitizer.

So there is great benefit to also build third party with bazel.

In the following sections, we will talk about a few different choices we can make.

# Using a library that comes with built-in bazel support

The examples of such a library incldues [absl](https://abseil.io/), [protobuf](https://github.com/protocolbuffers/protobuf), etc. The way we consider it's "full bazel ready" is it contains bazel `WORKSPACE` file in the top level source tree, and can be incorporated into another bazel workspace without issues.

Take absl an example, its documentataion page provides an example on how to incorporate its source tree:

```py
load("@bazel_tools//tools/build_defs/repo:http.bzl", "http_archive")

http_archive(
  name = "com_google_absl",
  urls = ["https://github.com/abseil/abseil-cpp/archive/98eb410c93ad059f9bba1bf43f5bb916fc92a5ea.zip"],
  strip_prefix = "abseil-cpp-98eb410c93ad059f9bba1bf43f5bb916fc92a5ea",
)
```

The detailed documentation of `http_archive` can be found [here](https://docs.bazel.build/versions/master/repo/http.html): 

> Downloads a Bazel repository as a compressed archive file, decompresses it, and makes its targets available for binding.

## Manage the source code under the same source tree

Sometimes it's desirable to put the thrid party code as part of the source tree to ease the management, provide a unified source code view. Or simply because it's not convinievnt to have random external access in some corp environment.

In such kind of scenarios, this mainly happens in two steps:
1. Use external tool like `git submodule` to incoporate the third party code into the source tree.
2. Use `local_repository` to make the workspace available to the main workspace.

Let's use a concrete example to demonstrate the process.

# Using a library that doesn't have bazel support