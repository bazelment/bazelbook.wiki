Modern software has become so complicated that so it's often very necessary and even beneficial to use some existing libraries.

The traditonal approach is the actual building is left to the foreign building tools, and the generated artifacts are used as dependency. For example, we would download the openssl library from the upstream, apply some local patches, build the code with certain compilation setting, then the public headers and compliled libraries are put to certain location so they could be discovered.

However this approach has one big drawback: we couldn't treat the third party code uniformly as if they are our own code. If there is any bug discovered in the certain part library, we couldn't just jump into the code, perform a fix, and leverage bazel's dependency discovery and incremental build to test the changes against all the affected targets. Not to mention that one could easily switch between different C/C++ compilation mode to benefit from advanced settings like address sanitizer, thread sanitizer.

So there is great benefit to also build third party with bazel.

In the following sections, we will talk about a few different choices we can make.