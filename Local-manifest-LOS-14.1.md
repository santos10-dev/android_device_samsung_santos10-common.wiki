<?xml version="1.0" encoding="UTF-8"?>
    <manifest>

    <!-- Modified projects -->

      <remove-project name="platform/external/libavc" />
      <project name="santos10-dev/android_external_libavc" path="external/libavc" remote="github" />

      <remove-project name="platform/external/libhevc" />
      <project name="santos10-dev/android_external_libhevc" path="external/libhevc" remote="github" />

      <remove-project name="LineageOS/android_frameworks_base" />
      <project name="santos10-dev/android_frameworks_base" path="frameworks/base" remote="github" />

      <remove-project name="LineageOS/android_frameworks_native" />
      <project name="santos10-dev/android_frameworks_native" path="frameworks/native" remote="github" />

      <remove-project name="LineageOS/android_hardware_intel_common_libmix" />
      <project name="santos10-dev/android_hardware_intel_common_libmix" path="hardware/intel/common/libmix" remote="github" />

      <remove-project name="LineageOS/android_hardware_intel_common_libva" />
      <project name="santos10-dev/android_hardware_intel_common_libva" path="hardware/intel/common/libva" remote="github" />

      <remove-project name="LineageOS/android_hardware_intel_common_libwsbm" />
      <project name="santos10-dev/android_hardware_intel_common_libwsbm" path="hardware/intel/common/libwsbm" remote="github" />

      <remove-project name="LineageOS/android_hardware_intel_common_omx-components" />
      <project name="santos10-dev/android_hardware_intel_common_omx-components" path="hardware/intel/common/omx-components" remote="github" />

      <remove-project name="LineageOS/android_hardware_intel_img_psb_headers" />
      <project name="santos10-dev/android_hardware_intel_img_psb_headers" path="hardware/intel/img/psb_headers" remote="github" />

      <remove-project name="LineageOS/android_hardware_intel_img_psb_video" />
      <project name="santos10-dev/android_hardware_intel_img_psb_video" path="hardware/intel/img/psb_video" remote="github" />

    <!-- Dependencies -->

      <project name="LineageOS/android_external_stlport" path="external/stlport" />
      <project name="LineageOS/android_hardware_samsung" path="hardware/samsung" />

    <!-- Device projects -->

      <project name="santos10-dev/android_device_samsung_santos10-common" path="device/samsung/santos10-common" remote="github" revision="cm-14.1" />
      <project name="santos10-dev/android_device_samsung_santos103g" path="device/samsung/santos103g" remote="github" revision="cm-14.1" />
      <project name="santos10-dev/android_device_samsung_santos10wifi" path="device/samsung/santos10wifi" remote="github" revision="cm-14.1" />
      <project name="santos10-dev/android_device_samsung_santos10lte" path="device/samsung/santos10lte" remote="github" revision="cm-14.1" />

      <project name="santos10-dev/android_kernel_samsung_santos10" path="kernel/samsung/santos10" remote="github" revision="cm-14.1" />

      <project name="santos10-dev/proprietary_vendor_samsung_santos10-common" path="vendor/samsung/santos10-common" remote="github" revision="cm-14.1" />
      <project name="santos10-dev/proprietary_vendor_samsung_santos103g" path="vendor/samsung/santos103g" remote="github" revision="cm-14.1" />
      <project name="santos10-dev/proprietary_vendor_samsung_santos10wifi" path="vendor/samsung/santos10wifi" remote="github" revision="cm-14.1" />
      <project name="santos10-dev/proprietary_vendor_samsung_santos10lte" path="vendor/samsung/santos10lte" remote="github" revision="cm-14.1" />

    </manifest>