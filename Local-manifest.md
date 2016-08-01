    <?xml version="1.0" encoding="UTF-8"?>
    <manifest>

    <!-- Modified projects -->

      <remove-project name="CyanogenMod/android_bionic" />
      <project path="bionic" name="santos10-dev/android_bionic" remote="github" revision="stable/cm-13.0-ZNH0E" />

      <remove-project name="CyanogenMod/android_external_ffmpeg" />
      <project path="external/ffmpeg" name="santos10-dev/android_external_ffmpeg" remote="github" revision="stable/cm-13.0-ZNH0E" />

      <remove-project name="CyanogenMod/android_frameworks_base" />
      <project path="frameworks/base" name="santos10-dev/android_frameworks_base" remote="github" revision="stable/cm-13.0-ZNH0E" />

      <remove-project name="CyanogenMod/android_frameworks_native" />
      <project path="frameworks/native" name="santos10-dev/android_frameworks_native" remote="github" revision="stable/cm-13.0-ZNH0E" />

      <remove-project name="CyanogenMod/android_hardware_intel_common_libmix" />
      <project path="hardware/intel/common/libmix" name="santos10-dev/android_hardware_intel_common_libmix" remote="github" revision="stable/cm-13.0-ZNH0E" />

      <remove-project name="CyanogenMod/android_hardware_intel_common_libva" />
      <project path="hardware/intel/common/libva" name="santos10-dev/android_hardware_intel_common_libva" remote="github" revision="stable/cm-13.0-ZNH0E" />

      <remove-project name="CyanogenMod/android_hardware_intel_common_libwsbm" />
      <project path="hardware/intel/common/libwsbm" name="santos10-dev/android_hardware_intel_common_libwsbm" remote="github" revision="stable/cm-13.0-ZNH0E" />

      <remove-project name="CyanogenMod/android_hardware_intel_common_omx-components" />
      <project path="hardware/intel/common/omx-components" name="santos10-dev/android_hardware_intel_common_omx-components" remote="github" revision="stable/cm-13.0-ZNH0E" />

      <remove-project name="CyanogenMod/android_hardware_intel_img_psb_headers" />
      <project path="hardware/intel/img/psb_headers" name="santos10-dev/android_hardware_intel_img_psb_headers" remote="github" revision="stable/cm-13.0-ZNH0E" />

      <remove-project name="CyanogenMod/android_hardware_intel_img_psb_video" />
      <project path="hardware/intel/img/psb_video" name="santos10-dev/android_hardware_intel_img_psb_video" remote="github" revision="stable/cm-13.0-ZNH0E" />

    <!-- Dependencies -->

      <project path="hardware/samsung" name="CyanogenMod/android_hardware_samsung" remote="github" revision="cm-13.0" />

      <project path="external/gcc-demangle" name="platform/external/gcc-demangle" remote="aosp" revision="lollipop-mr1-release" />
      <project path="external/stlport" name="CyanogenMod/android_external_stlport" remote="github" revision="cm-13.0" />

    <!-- Device projects -->

      <project path="device/samsung/santos10-common" name="santos10-dev/android_device_samsung_santos10-common" remote="github" revision="cm-13.0" />
      <project path="device/samsung/santos103g" name="santos10-dev/android_device_samsung_santos103g" remote="github" revision="cm-13.0" />
      <project path="device/samsung/santos10wifi" name="santos10-dev/android_device_samsung_santos10wifi" remote="github" revision="cm-13.0" />
      <project path="device/samsung/santos10lte" name="santos10-dev/android_device_samsung_santos10lte" remote="github" revision="cm-13.0" />

      <project path="kernel/samsung/santos10" name="santos10-dev/android_kernel_samsung_santos10" remote="github" revision="cm-13.0" />

      <project path="vendor/samsung/santos10-common" name="santos10-dev/proprietary_vendor_samsung_santos10-common" remote="github" revision="cm-13.0" />
      <project path="vendor/samsung/santos103g" name="santos10-dev/proprietary_vendor_samsung_santos103g" remote="github" revision="cm-13.0" />
      <project path="vendor/samsung/santos10wifi" name="santos10-dev/proprietary_vendor_samsung_santos10wifi" remote="github" revision="cm-13.0" />
      <project path="vendor/samsung/santos10lte" name="santos10-dev/proprietary_vendor_samsung_santos10lte" remote="github" revision="cm-13.0" />

    </manifest>