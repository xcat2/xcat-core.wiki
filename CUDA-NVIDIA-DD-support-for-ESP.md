NVIDIA will ship CUDA 8.0-44-1 and NVIDIA DD 361.103 for ESP.  when they delivered the MPS DD fix, they built an rpm with just the DD instead of building one rpm that had the DD and CUDA.  The procedure to install the CUDA with this new DD would be:
1) install the cuda repo rpm:  cuda-repo-rhel7-8-0-local-8.0.44-1.ppc64le.rpm
2) yum install nvidia-driver-local-repo-rhel7-361.103-1.ppc64le.rpm
   yum install cuda-drivers
   reboot

For xCAT to support this, need to add new cuda-drivers to pkglist (diskful) or otherpkgs (diskless).  this documentation provide steps how to install CUDA with New DD.
