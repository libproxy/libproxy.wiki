# Introduction #

Instructions to make a libproxy release.


# Details #

  * Update NEWS file and version number in libproxy/CMakeLists.txt
  * Commit those changes with comment "Version X.X.X"
    * git commit -m "Version X.X.X"
  * Create a version tag (git tag x.y.z)
  * Create source packages
    * cd build; cmake .. && make package\_source
  * Upload the ZIP and Tar.gz in the download section with lables Type-Source, OpSys-All and Featured
  * Removed featured tag from previous files
  * Send announcement email to libproxy@googlegroups.com