# Prerequisites

To build the OGC Schemas project, you'll need the following installed:

* [Java 8](https://en.wikipedia.org/wiki/Java_version_history). Make sure `javac` is available from the command line. If you need to build with Java 11, refer to [this fork](/prusswan/ogc-schemas/tree/java11).
* [Maven](https://maven.apache.org/). Make sure `mvn` is available from the command line.
* [Node.js](https://nodejs.org/). Make sure `node` is available from the command line.
* [GIT](http://git-scm.com/). Make sure `git` and `patch` are available from the command line.

A tip for Windows user: download Git (http://sourceforge.net/projects/gitportable/files/latest/download) and add the bin directory to your PATH environment variable (it contains both _git_ and _patch_)
# Building

```
mvn clean install
```